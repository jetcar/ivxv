# Independent Review of Public IVXV Code

**Date:** 2026-11-27
**Snapshot reviewed:** branch `published`, commit `2785872f84dffb56bbecc41b096a7ee0f2876e64` (`KOV2025:`).
**Method:** static review of publicly available source code. Third-party audit reports were not used as evidence. Tests and builds were not run.

## Scope

This review examined selected paths in `IntegrityTool` and ballot processing in `BallotBox`: comparison of the original ballot set with logs, repeated ciphertexts, digest aggregation, and removal of recurrent and revoked votes before anonymization. This is a limited review, not a full IVXV audit, and it does not establish that the reviewed snapshot was used in an actual election environment.

## Findings

### 1. Repeated identical ciphertexts retain their multiplicity

**Status:** No defect confirmed for the reviewed scenario.

`IntegrityTool` stores accepted digests in a `TreeBag` and removes one occurrence at a time during comparison. Thus, if two identical ciphertexts appear on both sides, both occurrences must match; if one is missing, an unmatched entry remains and the comparison fails. Repetitions trigger a warning but are not, by themselves, treated as an error. In `BallotBox.anonymize()`, votes are appended to lists, which preserve repeated values.

- [`IntegrityTool.java`, multiset comparison](auditor/src/main/java/ee/ivxv/audit/tools/IntegrityTool.java)
- [`BallotBox.java`, ballot processing and anonymization](common/java/src/main/java/ee/ivxv/common/model/BallotBox.java)

### 2. SHA-256 digest sums are used for some post-processing comparisons

**Status:** Assurance limitation; no practical attack established.

Some comparisons after processing use sums of the numeric values of SHA-256 digests rather than comparing the exact multisets. Ordinary loss, addition, or alteration of a ballot changes the sum. However, equality of aggregate sums alone does not prove equality of the underlying sets: different sets can theoretically have the same sum. The reviewed code did not establish that such a scenario is practically achievable against the data in use.

- [`IntegrityTool.java`, comparisons of log and anonymized ballot-box sums](auditor/src/main/java/ee/ivxv/audit/tools/IntegrityTool.java)

### 3. The process exit code does not represent the cryptographic verification result

**Status:** Confirmed interface limitation for automation; the authors’ intent is not explicitly documented.

When a comparison fails, `IntegrityTool` prints a negative result but returns `true`; `Audit.main` exits with code 1 only when `AppRunner.run()` returns `false`. Therefore, a successful process exit means the tool completed normally, not that all checks passed. A script that checks only the exit code could treat a failed verification as successful. `DecryptTool` uses the same separation between execution status and verification result.

- [`IntegrityTool.java`, failed checks and return values](auditor/src/main/java/ee/ivxv/audit/tools/IntegrityTool.java)
- [`Audit.java`, mapping runner status to process exit code](auditor/src/main/java/ee/ivxv/audit/Audit.java)
- [`AppRunner.java`, returning the tool status](common/java/src/main/java/ee/ivxv/common/cli/AppRunner.java)

## Limitations

This review did not examine the deployed election configuration or infrastructure, operational keys, components unavailable in this snapshot, the exact versions of dependencies used in production, reproducible builds, or whether the published snapshot corresponds to deployed binaries. The absence of a confirmed vulnerability in the reviewed paths is not a conclusion that the entire system is secure.
