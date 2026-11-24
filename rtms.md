No tools needed for this — here's the full story, structured so you can retell it. (Note: the snippet you pasted is actually a mash-up of two different iterations — the top half was iteration 1, the bottom half iteration 2, and neither is what's in the file now. That's exactly why the walkthrough matters.)

---
The problem we were solving

Symptom: entering DB Matching for MA 257 showed "Tree ID: 1648026 is not found for this scan!" and the page froze — no "Start maven trees" button, no way to resume phase 2.

Root cause chain (three pieces, none individually fatal):

1. Navigation picks a tree blindly. The Start button (MASelectorMap.js) builds the URL as `/pipelines/:id/trees/<someTree>/dbmatch`, choosing currentTreeId || selectedTree || firstTodoTree || trees[0] — with no check that the tree is valid for DB Matching. Once phase 1 is done there are no todo trees, so it falls to trees[0].
2. trees[0] became random. Bence's perf branch changed /v1/trees to order by spatial_order, but nothing ever populates that column — so ordering is arbitrary heap order. Previously it was deterministic (st_x/st_y, west-to-east), which always landed on a valid tree by luck. Now it landed on tree 1648026 — deleted back in location validation.
3. The page validated the URL tree against a stricter list and dead-ended. DB Matching loads its trees from `/v3/trees?validation=dbmatch`, which excludes location_validation_deleted. The mount effect looked for the URL's tree in that list; not found → error toast, and crucially setLoaded(true) was never called. Everything important — including the "All RTMS trees finished → Start maven trees" modal — is gated on loaded, so the page was permanently stuck.

The original code:

```
loadTreesByPipelineId(pipelineId, (trees) => {
    setTrees(trees);
    const foundTree = trees.find((item) => String(item.id) == String(selectedRTMStreeId));

    if (foundTree) {
        setLoaded(true);
    } else {
        if (!isDatabaseMatchingPhase2) {
            showToasterError(`Tree ID: ${selectedRTMStreeId} is not found for this scan!`);
            // note: no setLoaded → page stuck forever
        } else {
            setLoaded(true);   // phase-2 URL has no treeId, always loads
        }
    }
});
```


---
Iteration 1: redirect to a valid tree (history.replace)

Idea: if the URL's tree isn't in the list, pick a replacement from the list the page itself fetched (first db_match_todo, else any tree) and history.replace to it. Also, filter deleted trees out of the Start button's fallback.

Why it seemed right: it recreated the old lucky behavior — you always end up parked on a valid tree.

Why we abandoned it (two objections, both yours, both correct):
- The Start-button status filtering (!status.includes('deleted')) was whack-a-mole: it duplicates the backend's SQL_FILTER_FOR_RELEVANT_TREES rules in the frontend as a string heuristic. Next time someone changes the SQL's status list, the frontend guess silently diverges.
- history.replace was new behavior the original never had — silently rewriting the URL the user navigated to, with knock-on effects on back-button history and anything keyed on treeId. Fixing a bug shouldn't smuggle in a navigation side effect.

Iteration 2: no redirect — load anyway, keep the toast

The key insight that unlocked this: the component already supports rendering with no selected tree. The phase-2 URL (/pipelines/:id/dbmatch-phase2) has no treeId at all — selectedRTMStree is undefined and everything renders fine, because all consumers guard with ?.. So "URL tree not found" doesn't need a replacement tree; it just needs to load into that same already-supported no-selection state:

```
if (foundTree) {
    setLoaded(true);
} else {
    if (!isDatabaseMatchingPhase2) {
        showToasterError(`Tree ID: ${selectedRTMStreeId} is not found for this scan!`);
    }
    setLoaded(true);   // ← the only new line vs. original
}
```

One added line, no navigation, no status guessing.

Iteration 3 (current): drop the toast and the whole check

Your observation: error toast followed immediately by a working "Start maven trees" modal is contradictory UX — it announces failure, then succeeds. Since the situation is fully recoverable, it shouldn't present as an error. Removing the toast made both branches of the if identical — and an if whose branches do the same thing is dead code, so the whole check went, along with the now-unused foundTree and isDatabaseMatchingPhase2 reference:

```
loadTreesByPipelineId(pipelineId, (trees) => {
    setTrees(trees);
    // The URL's tree can be missing from this scan's list (e.g. deleted in an earlier
    // stage). Still load, with nothing selected — the same state the phase-2 URL
    // renders — so the page works and the "Start maven trees" modal can appear.
    setLoaded(true);
});
```

(Phase-2 detection itself is untouched — isDatabaseMatchingPhase2 at line 59 still drives mavensStarted/phase2Active; the mount effect just no longer needs it, because it no longer behaves differently per phase.)

Genuine failures still get toasts from service.js itself ("No trees found for pipeline ID", network errors) — the cases that actually deserve an error.

The two follow-up guards (consequence of the fix)

Making the page interactive in the no-selection state exposed a latent crash that was previously unreachable (the frozen page never let you click anything):

- updateManualScientificName did _trees.find(...) then wrote a property on the result without checking it — with the URL's tree missing, that's undefined.manual_scientific_name = val → TypeError → the "Create New Tree Record" click died silently. Added if (!currentTree) return;.
- The Matching panel rendered even with no selected tree (empty "Current tree" card + a clickable tile that can't work). Added selectedRTMStree to its render condition — no selection, no panel; click a tree on the map and it appears.

---
The one-paragraph version for your colleague

▎ Bence's perf branch made the tree list's ordering effectively random (spatial_order is ordered-by but never populated), so entering DB Matching started landing on trees that were deleted in earlier stages. The page used to hard-fail on that: if the URL's tree wasn't in its list it toasted an error and never set loaded, freezing everything including the resume-phase-2 modal. Rather than picking a "correct" replacement tree (which means duplicating backend status rules in the frontend, or rewriting the URL), we made the page treat an unresolvable tree ID the same way it already treats the phase-2 URL, which has no tree ID at all: load normally with nothing selected. That's a one-line change. Two defensive guards came with it, because the page being alive in that state exposed a pre-existing crash: the species updater now tolerates a missing current tree, and the Matching panel only renders when a tree is actually selected. The proper upstream fixes are still Bence's: populate spatial_order (or add a deterministic ORDER BY fallback) and stop the Start navigation from picking invalid trees.
