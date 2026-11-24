# Encoding, Hash, Encryption


They all look similar with some gibberish words. Take data and turn into some incomprehensible words.

| | Reversible? | Needs a key? | Purpose |
| --------| -------- | -------- | -------- |
| Encoding | Yes, by anyone | No   | Change Format   |
| Encryption | Yes, but only with key | Yes   | Secrecy | 
| Hash | No, never | No (HMAC adds a secret)  | Fingerprint / integrity   |

- Encoding is bascially like how base64 is. **JWT** is also encoded not encypted
- TLS/HTTPS uses encyption so that bad actors cannot sniff when data is in transit. Commonly used with AES or RSA
- Hash used for fingerprint, cannot be reversed. so you cannot recover the data that has been feed to HMAC. HMAC-SHA256 is a hash with secret. SHA256 is just a normal hash. It is also **fixed size**. How it will used is always to compare between two hashes to verify

Use Cases

- Encoding
  - JWT
  - Base64 like image
- Encryption
  - Data in transit
  - Data at rest
- Hash
  - Passwords
  - Webhook signature
