# e290-escalation-strength-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000245 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:17:14Z |
| Merkle root | `64a2c3c527ca38c90994a6e5b3f2a2668baae673540a1303d5fc788a4730896f` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **ESCALATION_STRENGTH_SUPPORTED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e290-escalation-strength-2026-11-25/`.

## Contents

- `E290_FINAL_REPORT.md`
- `E290_LIMITATIONS.md`
- `E290_MANIFEST.json`
- `E290_NEXT_PLAN.md`
- `E290_PREREGISTRATION.json`
- `E290_PREREGISTRATION_FREEZE.json`
- `E290_RESULTS.json`
- `E290_REVIEWER_INVITATION.md`
- `E290_REVIEWER_REGISTRY.json`
- `E290_ROWS.json`
- `E290_RUN_REPORT.json`
- `E290_SALT_REVEALED.json`
- `E290_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e290_offline.py`
