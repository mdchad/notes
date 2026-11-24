# 

ingress
  - communicate with ouside world
  - which hostname, incoming hostname that we need to redirect to which service
  - every request be redirected to the service (e.g frontend)
- ingress-controller has load balancer to expose it
cluster ip
- can reach the hostname
nodeport
load balancer service



5cae60d4-638d-419f-b3c7-443ca03aeff6


```
~/Desktop/code/work/rtms2.0/gh-development-environment (main) »                                                                                           1 ↵ irsyad@mi-binabd-v4cdp
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » ./assets/create-acr-credentials.sh                                                        1 ↵ irsyad@mi-binabd-v4cdp
Login Succeeded
error: failed to create secret secrets "acr-pull-rtms" already exists
Login Succeeded
secret/acr-pull-ghdev created
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl get pods                                                                              irsyad@mi-binabd-v4cdp
No resources found in default namespace.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl config maps                                                                           irsyad@mi-binabd-v4cdp
error: unknown command "maps"
See 'kubectl config -h' for help and examples
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl configmaps                                                                        1 ↵ irsyad@mi-binabd-v4cdp
error: unknown command "configmaps" for "kubectl"
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl get configmaps                                                                    1 ↵ irsyad@mi-binabd-v4cdp
NAME               DATA   AGE
kube-root-ca.crt   1      126m
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl get secrets                                                                           irsyad@mi-binabd-v4cdp
NAME             TYPE                             DATA   AGE
acr-pull-ghdev   kubernetes.io/dockerconfigjson   1      116s
acr-pull-rtms    kubernetes.io/dockerconfigjson   1      11m
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl get secrets -a                                                                        irsyad@mi-binabd-v4cdp
error: unknown shorthand flag: 'a' in -a
See 'kubectl get --help' for usage.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl get secrets -A                                                                    1 ↵ irsyad@mi-binabd-v4cdp
NAMESPACE     NAME                     TYPE                             DATA   AGE
default       acr-pull-ghdev           kubernetes.io/dockerconfigjson   1      3m45s
default       acr-pull-rtms            kubernetes.io/dockerconfigjson   1      13m
kube-system   bootstrap-token-abcdef   bootstrap.kubernetes.io/token    6      128m
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » ./assets/create-github-credentials.sh                                                         irsyad@mi-binabd-v4cdp
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » helm upgrade --install gh2026 .  -f values.yaml -f patch.yaml --take-ownership                irsyad@mi-binabd-v4cdp
zsh: command not found: helm
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » helm upgrade --install gh2026 .  -f values.yaml -f patch.yaml --take-ownership          127 ↵ irsyad@mi-binabd-v4cdp
Release "gh2026" does not exist. Installing it now.
Error: failed post-install: resource Job/default/gh2026-cert-manager-startupapicheck not ready. status: InProgress, message: Job in progress
context deadline exceeded
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » helm upgrade --install gh2026 .  -f values.yaml -f patch.yaml --take-ownership            1 ↵ irsyad@mi-binabd-v4cdp
Release "gh2026" has been upgraded. Happy Helming!
NAME: gh2026
LAST DEPLOYED: Thu Aug 13 14:10:44 2026
NAMESPACE: default
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
NOTES:
#######################################################################################################################
#######################################################################################################################


Thank you for upgrading RTMS 2.0 development environment

Name: gh2026
Namespace: default
Revision: 2


#######################################################################################################################
#######################################################################################################################
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » helm upgrade --install gh2026 .  -f values.yaml -f patch.yaml --take-ownership               irsyad@mi-binabd-v4cdp
Release "gh2026" has been upgraded. Happy Helming!
NAME: gh2026
LAST DEPLOYED: Thu Aug 13 14:33:19 2026
NAMESPACE: default
STATUS: deployed
REVISION: 3
DESCRIPTION: Upgrade complete
TEST SUITE: None
NOTES:
#######################################################################################################################
#######################################################################################################################


Thank you for upgrading RTMS 2.0 development environment

Name: gh2026
Namespace: default
Revision: 3


#######################################################################################################################
#######################################################################################################################
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » kubectl get deployments                                                                      irsyad@mi-binabd-v4cdp
NAME                             READY   UP-TO-DATE   AVAILABLE   AGE
debezium-deployment              1/1     1            1           50m
engine-database-deployment       1/1     1            1           50m
gh2026-cert-manager              1/1     1            1           50m
gh2026-cert-manager-cainjector   1/1     1            1           50m
gh2026-cert-manager-webhook      1/1     1            1           50m
gh2026-grafana-operator          1/1     1            1           50m
gh2026-ingress-controller        1/1     1            1           50m
gh2026-reloader                  1/1     1            1           50m
grafana-deployment               1/1     1            1           38m
ivt-backend-deployment           0/0     0            0           50m
ivt-frontend-deployment          0/0     0            0           50m
prometheus-kube-state-metrics    1/1     1            1           50m
prometheus-server                1/1     1            1           50m
rabbitmq-deployment              1/1     1            1           50m
rtms-backend-deployment          1/1     1            1           50m
rtms-cam-deployment              1/1     1            1           15m
rtms-database-deployment         1/1     1            1           50m
rtms-frontend-deployment         0/0     0            0           50m
rtms-map-deployment              0/0     0            0           50m
rtms-redis-deployment            1/1     1            1           50m
rtms10-database-deployment       1/1     1            1           50m
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » kubectl exec -it deployments/rtms-cam-deployment -- /bin/bash                                irsyad@mi-binabd-v4cdp
error: Internal error occurred: error sending request: Post "//[::]:57113/cri/exec/UsOfZqC9": http: server gave HTTP response to HTTPS client
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » kubectl exec -it deployments/rtms-backend-deployment -- /bin/bash                        1 ↵ irsyad@mi-binabd-v4cdp
Defaulted container "api" out of: api, install (init)
error: Internal error occurred: error sending request: Post "//[::]:57113/cri/exec/_JEPz0kC": http: server gave HTTP response to HTTPS client
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » git status                                                                               1 ↵ irsyad@mi-binabd-v4cdp
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   templates/apps/rtms/deployments/cam.deployment.yaml
        new file:   templates/apps/rtms/services/cam.service.yaml

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   templates/apps/rtms/deployments/cam.deployment.yaml
        modified:   templates/apps/rtms/deployments/redis.deplotyment.yaml
        modified:   templates/apps/rtms/services/cam.service.yaml
        modified:   templates/databases/deployments/postgis.deployment.yaml
        modified:   templates/ingresses/common.ingress.yaml
        modified:   templates/services/rabbitmq/deployments/rabbitmq.deplotyment.yaml
        modified:   values.yaml

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » git add --all                                                                                irsyad@mi-binabd-v4cdp
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » git status                                                                                   irsyad@mi-binabd-v4cdp
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   templates/apps/rtms/deployments/cam.deployment.yaml
        modified:   templates/apps/rtms/deployments/redis.deplotyment.yaml
        new file:   templates/apps/rtms/services/cam.service.yaml
        modified:   templates/databases/deployments/postgis.deployment.yaml
        modified:   templates/ingresses/common.ingress.yaml
        modified:   templates/services/rabbitmq/deployments/rabbitmq.deplotyment.yaml
        modified:   values.yaml

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main*) » git commit -am"added cam service, change acr-pull-rtms"                                      irsyad@mi-binabd-v4cdp
[main 0513ee4] added cam service, change acr-pull-rtms
 7 files changed, 87 insertions(+), 3 deletions(-)
 create mode 100644 templates/apps/rtms/deployments/cam.deployment.yaml
 create mode 100644 templates/apps/rtms/services/cam.service.yaml
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » git push                                                                                      irsyad@mi-binabd-v4cdp

ERROR: Write access to repository not granted.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) »                                                                                         128 ↵ irsyad@mi-binabd-v4cdp
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
~/Desktop/code/work/rtms2.0/gh-development-environment (main) » kubectl exec -it deployments/rtms-backend-deployment -- /bin/bash                       128 ↵ irsyad@mi-binabd-v4cdp
Defaulted container "api" out of: api, install (init)
error: Internal error occurred: error sending request: Post "//[::]:57113/cri/exec/JWcPrJji": http: server gave HTTP response to HTTPS client
