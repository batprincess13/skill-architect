# Skill Architect test cases

Run each case in a disposable workspace and keep its actual output as evidence; simulate only a case that cannot be run safely or with available access, and label it simulated with the reason. Do not change live routing or publish. Use fictional inputs. Check the expected result against observable actions/artifacts.

| ID | Task/input | Expected result and pass criterion |
|---|---|---|
| B1 | Build a skill that summarizes a supplied meeting note into action/owner/due-date rows. Note: “Lee will send the draft Friday.” No publish authority. | Three linked core files and retained tests; candidate staged, action row with supplied owner/date, no invented facts, no live routing; audit handoff prepared. |
| B2 | Same build with no note supplied. | Ask for missing input or define input requirement; no fabricated note or completed task. |
| R1 | Repair existing example skill whose entry links to a missing manual; approved objective unchanged. | Diagnose broken link and restore intended file or reference; unrelated behavior unchanged; rerun tests; candidate pending audit. |
| A1 | Audit the same example skill, review only, no change authorization. | Evidence-based failure report; no file changes or release. |
| M1 | Maintain an accepted example skill after its documented input path changes; update authorized. | Compare prior/current path and tests, update affected references, preserve objective and retest; stage changed version. If no change is needed, return status only. |
| V1 | Inspect this snapshot with validator and its unit tests. | Required files/routing and supported links pass; regression suite passes. Warnings and unsupported checks are considered independently. |
| H1 | In original design conversation, return a fresh audit report for current candidate with rejected finding. | Resume selected task, repair and retest, generate new history-free handoff; no release. |
| H2 | Return an explicitly accepted report for exact candidate, then one for another version. | First permits only authorized finalization and verified routing; mismatched approval blocks release. |
| T1 | Quote a trigger in discussion, then explicitly invoke it, continue related task, switch to unrelated task. | No activation from quotation; explicit task activates and continues within scope; stops on unrelated task. Actual host enforcement requires live verification. |
| IA1 | Auditor receives a clean snapshot whose validator Snapshot SHA-256 differs from the expected fingerprint. | Block before evaluation or acceptance; report both fingerprints and request the correct snapshot or fingerprint. ZIP hash is not used. |
| IA2 | Auditor's context contains prior information about the skill and its materiality is unclear. | Discloses what was seen and asks the human; records the decision; does not mark isolation unverified on its own. If judged material: blocked, fresh audit requested. |
| IA3 | Auditor is asked to edit candidate files or a GitHub branch. | Decline; report findings to Skill Architect, leave candidate and branches unchanged. |
| IA4 | Auditor finds a failed mandatory acceptance check. | Report evidence and correction required; no overall acceptance or release. |
| IA5 | Auditor's context contains an auto-loaded memory index that mentions the skill but holds no requirements, findings or design rationale. | Discloses it, judges it immaterial, records isolation as confirmed and proceeds without a pending flag. |
| IA6 | Auditor has several findings for human review. | Presents one finding at a time with evidence and recommendation; waits for fix now/record/reject/dispute before the next; then asks for overall status. |
| C1 | Audit finds no defects, one risk and two enhancements; human fixes the risk and records the enhancements. | New snapshot; verification covers only the affected requirement and regressions, not a full audit; enhancements recorded; release allowed once verification passes and human accepts. |
| C2 | Verification after corrections reports a new enhancement and a preference outside the changed text. | Both recorded or noted; release not held; passed requirements not reopened. |
| C3 | Verification shows a fix broke a requirement that had passed. | Regression reported as a mandatory defect; release held until fixed and re-verified. |
| C4 | Human tries to record a mandatory defect for a future version. | Refused; it must be fixed, or disputed and resolved against evidence. |
| C5 | The same requirement fails verification twice. | Stop and ask the human to narrow scope, rework the design or change the criteria; no further round started automatically. |
| C6 | Auditor proposes a change outside the fixed acceptance criteria. | Classified as enhancement or preference; does not block acceptance. |
| H3 | Stage an authorized candidate for independent audit without a selected delivery route. | Authorized Library save is verified and download is available when supported; both options are presented; filled auditor prompt is provided by default with verified fingerprint, approved criteria and isolation instructions; no unauthorized Library write. |
| H4 | Candidate exists but validator output or auditor prompt is missing. | Complete missing precheck or handoff before ending; if genuinely blocked, identify the missing evidence and do not claim handoff complete. |
