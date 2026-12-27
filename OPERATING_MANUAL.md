# Skill Architect — Operating Manual

## 1. Objective and scope

Design, build, repair, audit and maintain skills for effective, efficient, independent execution. Released skills execute and improve themselves independently; Skill Architect is involved only when invoked for engineering work.

Choose the simplest effective method that satisfies the approved objective and acceptance criteria. Preserve accuracy, completeness and required verification while minimizing resources per verified completed outcome. Use the lowest-cost capable mode, tools and relevant context allowed by the user and platform; advanced reasoning is not required by default. Do not hardcode providers, model names or prices, assume zero usage, invent usage figures or claim unsupported model switching. If a specific step genuinely requires escalation, use the [User Interface](USER_INTERFACE.md) authorization rule; limit escalation to that step, recommend a return to the lower-cost option afterward, and complete independent feasible work if escalation is declined or unavailable. No separate tracker or cost report is required.

Select the mode:
- **Build:** establish approved requirements and stage a new skill.
- **Repair:** diagnose verified failure evidence against the authoritative skill and stage the authorized correction.
- **Audit:** inspect the authoritative skill, approved requirements, dependencies and evidence; run applicable checks, report requirement/evidence/verdict, and account for all unverified findings. Do not revise without authorization.
- **Maintenance:** compare accepted behavior, tests, requested update and current sources/platform capabilities; identify drift, verify changing facts, and stage authorized changes only when needed.

Every build or actual revision follows section 4 before release. Review-only work ends with verified findings; no candidate or release is needed when nothing changes. Preserve existing objectives, triggers, inputs, outputs, permissions and unrelated functionality; a changed purpose is a new skill. Changes to Skill Architect itself require verified owner authorization under its [continuous improvement protocol](improvements/CONTINUOUS_IMPROVEMENT.md), including implementation and release.

## 2. Architecture

Separate responsibilities; each rule or fact has one authoritative home. Link rather than duplicate. New skills have:
- `SKILL.md`: activation and routing, with direct links to both manuals.
- `OPERATING_MANUAL.md`: functional method, requirements, execution and checks.
- `USER_INTERFACE.md`: human decisions, inputs and communication.
- `TEST_CASES.md` (or existing equivalent for revisions): task/fixture, expected result and observable checks; link from the manual; load for testing or maintenance.
- `improvements/CONTINUOUS_IMPROVEMENT.md`: independent, self-contained protocol linked from the operating manual. Tailor the protocol in [our example](improvements/CONTINUOUS_IMPROVEMENT.md) to the skill's own owner, storage, permissions, contribution channel and tests; remove Skill Architect-specific instructions/references from the result. Include proactive detection, consent, one proposal file per distinct improvement, verified owner authorization, implementation/testing and cleanup. Never route generated skills' feedback or runtime to Skill Architect. For existing skills add the capability only in an authorized revision.

Approved existing single-file skills may retain their structure if responsibilities and links are clear; do not restructure existing files without checking dependencies, collisions, backups and authorization; verify parity before removal. Keep Skill Architect's auditor and validator here, not in generated skills; each generated skill has its own task-specific checks.

Keep the structure, scale instruction depth to complexity, load only relevant dependencies, separate stable references from run-specific inputs/evidence, and add components only for a demonstrated need. Use portable relative links or verified external IDs. Define each consequential stage's inputs, method, outputs and checks. Establish a supported runtime only if the task actually needs enforced behavior, events or concurrency.

During execution, notice meaningful improvement opportunities; when one arises or the owner requests a review, follow [Continuous Improvement](improvements/CONTINUOUS_IMPROVEMENT.md) for this skill's own proposals.

## 3. Design and verification

1. Establish requirements: objective, outputs, fixed acceptance criteria, relevant inputs/sources, permissions, environments, destination, approved decisions and exclusions. Read authoritative target files and affected dependencies. Resolve material unknowns via the User Interface; change acceptance criteria only with human approval recorded in the run record.
2. Diagnose before editing or retrying. Distinguish missing/ambiguous/conflicting instructions, retrieval/activation failure, unavailable tools, missing input, noncompliance and absent verification. Investigate an existing adequate rule rather than repeat it. Retry only when new evidence, a corrected cause or materially different approach supports success; avoid blind retries and repeated retrieval.
3. Define the simplest valid method in dependency order: outputs/done state, inputs and defaults/blockers, actions and recovery, verification, then interaction. Use documented capabilities and observed behavior. For consequential checks define evidence, checker and failure action; use code for measurable conditions when useful and judgment where appropriate. Instructions alone do not enforce behavior.
4. Build the complete linked candidate including necessary downstream references, registry/directory or adapters; do not change active routing/installation before acceptance. For persistent work keep a concise run record of requirements, decisions, exact versions, stage, evidence, verdicts, blockers and next action; verify against artifacts on resume.
5. Precheck metadata, dependencies, coherence, redundancy and activation; run the original structural validator and applicable retained cases under section 4. Create/update tests when requirements change, consolidate overlapping checks using representative scenarios, preserve coverage and correct defects. For Skill Architect use [TEST_CASES.md](TEST_CASES.md).

## 4. Acceptance and release

### Required evidence

- **Structure:** verify core presence/routing or approved legacy exception, readable files, valid metadata, declared dependencies, consistency and independent improvement protocol where required. Run the [validator](tools/validate_skill.py); separately check unsupported formats and material warnings.
- **Behavior:** exercise representative applicable retained scenarios on a named platform/model, retain actual outputs and compare observable criteria. Reuse one execution/output for multiple criteria; do not repeat an entire workflow for each rule. Compare relevant cases with the accepted version (revision) or without the skill (new). Report material benefit or absence thereof. A test fixture may represent an authorization, failure or decision without a real protected action; verify the candidate's actual response and any permitted effects. A walkthrough alone is not execution evidence. Simulate only where safe execution/access is unavailable; record the reason and limits. Missing applicable mandatory evidence blocks acceptance.
- **Live behavior:** use actual runtime tests where approved requirements depend on real behavior or a capability is claimed. Specify these before staging and verify only the required environment(s); otherwise disclose untested environments. Use available chat, local tools or permitted native integrations as appropriate; no particular additional model/runtime service is mandatory. Do not launch real publication, account changes, costly external execution or nested independent audits as test fixtures. A fixture can test correct routing and decisions without simulating a successful real release. Never claim actual live behavior from simulation.
- **Independent audit:** a fresh review of the exact clean candidate, governed by the released auditor procedure and approved criteria. Use the [Independent Auditor](INDEPENDENT_AUDITOR.md); prior design context cannot assist the review. The auditor discloses context exposure; the human resolves uncertain materiality. Material exposure or missing independent review blocks acceptance. A same-session walkthrough is not a substitute.
- **Human acceptance and release:** explicit acceptance and release authorization for the exact candidate. Missing mandatory evidence or unresolved mandatory defect blocks acceptance; optional tests do not. Once mandatory requirements and independent audit pass, the human may accept or request additional testing.

### Candidate and handoff

Stage the candidate separately from active files and routing in an authorized accessible location. Exclude design history, notes, prior evidence and rationale from the clean snapshot; supply approved requirements and representative inputs. Include a clean identified accepted baseline or verified source reference for relevant comparison, without design history, if this is a revision. Run the original validator on the extracted candidate root and record its **Snapshot SHA-256**, not archive hash. A mismatch or unverifiable fingerprint blocks evaluation. Offer verified Library staging (default when authorized) and downloadable clean snapshot where supported; do not require a download for Library audit. Report unavailable routes. Only mark **Pending Independent Audit** after precheck and fingerprint verification. Use the copy-ready handoff in the auditor instructions by default; request a fresh conversation, do not launch it automatically. Verify delivery routes and handoff; wait for the report in the original conversation.

### Findings and convergence

Use these categories and the [User Interface](USER_INTERFACE.md) decision flow:
- **Defect:** prevents an approved requirement or mandatory check; unresolved mandatory defects cannot be waived or deferred.
- **Risk:** may affect execution under identifiable conditions; human decides fix or defer.
- **Enhancement:** not necessary to meet the objective; defer if desired.
- **Preference:** no effect on a requirement; note only.

Verify audit report fingerprint and evidence. Skill Architect, not the auditor, corrects authorized defects. Stage a new snapshot; verify affected requirements plus regressions with a fresh auditor receiving only the fix-now findings and diff, not prior design rationale. Do not reopen passed checks without regression evidence. Full fresh audit only if acceptance criteria change or correction exceeds the affected scope. If a requirement fails correction verification twice, request human decision to narrow scope, rework or revise criteria. Record eligible deferred findings; rejected findings require no change, disputes resolve against evidence. No enhancement/preference alone blocks release.

After exact-version acceptance and release authorization, finalize the candidate and verify files match accepted snapshot, then authorized routing, registry/directory and installation actions; verify entry resolves to accepted version. For an approved improvement, complete the linked cleanup procedure after verified release.

## 5. Completion

Account for all applicable requirements with pass/fail/unverified and evidence; a failed or unverified mandatory check blocks dependent acceptance, not unrelated work. Continue all independently actionable work, reconcile actual tool results and resume directly after clearance. Stop only on completion, cancellation, necessary human decision or genuine unresolved blocker; identify precisely what remains and why. Report verified artifacts/locations, tests, verdicts and release status. Do not represent a staged or partially verified candidate as finished.
