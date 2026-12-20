# WAL PC Stable Update Signing

- Algorithm: Ed25519
- Key ID: `wal-pc-ed25519-20261214-b53a4a0a5f67`
- Public key: `pc/keys/ed25519-public.pem`
- Encrypted private-key recovery backup: `pc/keys/ed25519-private.pem.enc`
- Private-key backup format: encrypted PKCS#8 PEM (AES-256-CBC, OpenSSL PBKDF2)
- Actions secret: `ED25519_SIGNING_PASSWORD`

The private key is stored only as a password-encrypted PEM. The plaintext private key and password must never be committed, logged, uploaded as an artifact, or embedded in the launcher.

The public-key fingerprint is SHA-256 over the DER SubjectPublicKeyInfo:

`b53a4a0a5f67c75b5a48165d6eabb27ab54cd114e541c93fc1c6ec33dee820a7`

Stable Windows x64 manifest path:

`pc/stable/win-x64/manifest.json`

Detached signature is distributed as base64 text at `pc/stable/win-x64/manifest.sig.b64`; the decoded 64-byte Ed25519 signature is over the exact manifest file bytes, without JSON reserialization.

## PC build manifest compatibility

`BUILD-MANIFEST.json` keeps `sourceBranch: "work"` as a legacy compatibility value so the installed 1.0.5 updater can accept the next signed package. The actual Git ref is recorded separately in `sourceRef` (for example, `refs/heads/main`) and the full `sourceCommit` remains mandatory. The publisher validates all three fields; 1.0.6+ clients validate the actual ref as well. Do not interpret the legacy `sourceBranch` field as the actual build branch.
