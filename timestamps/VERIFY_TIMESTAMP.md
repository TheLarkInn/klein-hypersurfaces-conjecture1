# Independent RFC 3161 Cryptographic Priority Timestamps

The deterministic archive (`klein_conjecture1_bundle.tar`, containing `MANIFEST_SHA256.txt`, `PAPER.md`, `PAPER.pdf`, `tex/paper_klein_conjecture1.tex`, and all four Lean 4.36.0 modules `lean/HodgeTurn116..119*.lean`) has SHA-256 digest:

```text
e7fcb044c9fec5a463a9e63834014924e8e98400f9f4fcea275ebcd4b3c58ba2
```

Only this 32-byte SHA-256 digest was transmitted to two independent public RFC 3161 Time-Stamping Authorities (cost: `$0.00`):

| Authority | Status | Signed UTC Timestamp | Proof File |
|---|---|---|---|
| **FreeTSA** (`https://freetsa.org/tsr`) | `Granted` (`Verification: OK`) | `2026-12-27 00:45:03.211 GMT` | `timestamps/freetsa.tsr` |
| **DigiCert Public TSA** (`http://timestamp.digicert.com`) | `Granted` | `2026-12-27 00:45:04 GMT` | `timestamps/digicert.tsr` |

## How Anyone Can Independently Verify

```bash
# 1. Verify the FreeTSA RFC 3161 signature cryptographically
openssl ts -verify \
  -in timestamps/freetsa.tsr \
  -queryfile timestamps/bundle.tsq \
  -CAfile timestamps/freetsa_cacert.pem \
  -untrusted timestamps/freetsa_tsa.crt

# 2. Inspect both signed timestamps & confirm the embedded SHA-256 digest matches
openssl ts -reply -in timestamps/freetsa.tsr -text
openssl ts -reply -in timestamps/digicert.tsr -text

# 3. Verify every individual file hash matches MANIFEST_SHA256.txt
sha256sum -c timestamps/MANIFEST_SHA256.txt
```
