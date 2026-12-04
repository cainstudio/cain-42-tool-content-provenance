# CAIN-42 service — content-provenance

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Content Provenance -- signed AI-generated-content disclosure manifests.

**Status:** prototype service · **tests:** 1 test files, `============================== 13 passed in 1.37s ==============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| GET | `/metrics` |
| POST | `/v1/manifests` |
| POST | `/v1/manifests/verify` |
| POST | `/v1/manifests/revoke` |
| GET | `/v1/public_key` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 13 passed in 1.37s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `e232-content-transfer-2026-11-24` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `ksr5-witness-provenance-audit-2026-12-01` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `prm-provenance-market-2026-11-28` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `sib-provenance-vote-2026-11-28` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
