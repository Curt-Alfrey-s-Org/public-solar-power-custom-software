# SSL materials (local only)

TLS certificates for optional tools reverse proxy are generated on the host and
must never be committed.

Generate locally (example). RSA is not post-quantum, and `rsa:2048` is below the CNSA 1.0 floor. This command uses ECDSA P-384 with SHA-384, the CNSA 1.0 bridge, because current browsers and Home Assistant do not accept an ML-DSA server certificate. When `openssl genpkey -algorithm ML-DSA-87` succeeds and the peer can verify ML-DSA, use that key instead of P-384.

```bash
openssl req -x509 -nodes -newkey ec -pkeyopt ec_paramgen_curve:P-384 \
  -sha384 -keyout tools.key -out tools.crt -days 825 \
  -subj "/CN=victron-tools.local"
chmod 600 tools.key
```

Ignored by git: `ssl/*.key`, `ssl/*.crt` (see `.gitignore`).
If a key was ever committed, rotate it and follow `SECURITY_REMOVE_SECRETS.md`.
