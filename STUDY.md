# e471-gmc-browser-verify-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The certificate you can check in your own browser.

| | |
|---|---|
| OMEGA seal | OMEGA-000000826 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T21:41:16Z |
| Merkle root | `c982ca6f70c059b1a4fc6c3da0e88c2d5c417603c1813f543256741b0b3fc7c2` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** |
| Files | 17 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e471-gmc-browser-verify-2026-11-29/`.

## Contents

- `GMA_CERTIFICATE.json`
- `GMA_SCOPE.json`
- `GMA_SEAL_SNAPSHOT.json`
- `GMC_MANIFEST.json`
- `GMC_OMEGA_SEAL.json`
- `GMC_PUBKEY.pem`
- `GMC_README.md`
- `GMC_REPORT.json`
- `GMC_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `browser_test.mjs`
- `gma-verify-core.js`
- `gma-verify-core.mjs`
- `verify-gma.html`
- `verify_gmc_offline.py`
