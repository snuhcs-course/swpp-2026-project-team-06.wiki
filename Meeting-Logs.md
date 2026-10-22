# Meeting Logs

> Generated from `docs/wiki/meetings/`. Do not edit this page on the Wiki.

## 2026-10-21 — Controlled rollout, test-data visibility, and review limits

- **Contributors**: Minsun Kim, Jinwoo Jang, Zahra, Hyun Park
- **Related work**: [Test-farm retirement, issue #190](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/190); farm-photo upload; operator tools; spec/code review

### Agenda

- Verify one connected producer/consumer journey before wider outreach.
- Remove artificial test listings from public discovery safely.
- Diagnose incomplete automated spec/code review.

### Discussion

- Producer outreach was underway. Minsun asked to verify a small initial set before contacting the remaining farms. Jinwoo reported farm approvals and paused wider outreach pending that check.
- Public discovery still showed artificial test farms. Sales pause alone did not hide them. Zahra pointed to the existing retirement/hide command, which preserves records while removing public visibility; deletion was deferred.
- Jinwoo reported a farm-profile photo-upload defect under repair. Hyun planned further operator-page functionality. Neither update was recorded as completed solely from that intention.
- Zahra explained that approved spec/code reviews were often ending INCOMPLETE because their inputs exceeded the configured limit. The team distinguished this optional AI review from mandatory CI.
- Minsun clarified that the limit was 60 KiB of UTF-8 input, not a character count. It was a local operating choice without a separate measurement justifying that exact value. Alternatives were to reduce irrelevant context or revise the limit.

### Decisions

- Validate a controlled producer/consumer sample before extending recruitment.
- Use the supported hide/retire path for test farms; do not treat sales pause as removal from discovery.
- Keep INCOMPLETE visible as an incomplete review, not a PASS.
- Preserve the safety purpose of bounded review inputs while assessing the appropriate context-selection and size policy.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Verify the initial connected journey before further invitations | Minsun Kim, Jinwoo Jang | External test follow-up |
| Hide artificial test farms using supported operational tooling | Hyun Park, Zahra | [#190](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/190) |
| Complete and verify the farm-photo upload correction | Jinwoo Jang | Farm media workstream |
| Continue operator-tool implementation | Hyun Park | Operator workstream |
| Compare context reduction with a revised review-size limit | Minsun Kim, Hyun Park, Zahra | Spec/code review follow-up |

---

## 2026-10-20 — External-test readiness and TA demo preparation

- **Contributors**: Minsun Kim, Hyun Park, Jinwoo Jang, Zahra
- **Related work**: [SWPP-118 / PR #189](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/189); producer recruitment; TA Meeting 2

### Agenda

- Confirm which payment path is available for participant testing.
- Prepare producer tasks and subsequent consumer checks.
- Finalize demo materials for the TA session.

### Discussion

- Minsun's daily plan flagged overdue issues and the external test's dependence on a usable payment flow. Because an earlier reminder still referenced PG approval, she requested explicit confirmation of the replacement bank-transfer behavior.
- Zahra confirmed the deployed operator/payment check recorded under SWPP-118: order → farm-account/deadline instructions → deposit confirmation → reservation complete. Producer confirmation and operator-assisted confirmation were distinguished; refund handling involved farm transfer and settlement marking.
- Minsun prepared producer instructions: enter real product information/photos/prices/quantity, save or request approval, report the exact step of any error, then inspect resulting orders and communication records after consumer testing.
- Jinwoo planned producer outreach. This planning update did not establish completed participant sessions or a successful real payment.
- Minsun coordinated integrated, producer, and consumer demo material. Existing producer footage was considered reusable; Hyun reported the consumer/demo slide update late in the day.

### Decisions

- Use the current bank-transfer flow in guidance; do not keep PG-dependent wording as the current implementation.
- Check the producer-to-consumer sequence and record exact failures.
- Prepare the TA presentation with the role-based recordings and their current limitations.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Distribute producer instructions and confirm product availability | Jinwoo Jang | Producer testing |
| Coordinate consumer testing after products are ready | Minsun Kim | External test |
| Preserve the deployed operator/payment evidence | Zahra | [#189](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/189) |
| Complete the consumer/demo slide update and review the TA deck | Hyun Park, Minsun Kim | TA Meeting 2 |

---

## 2026-10-19 — Integrated findings, operator access, and midterm demo

- **Contributors**: Minsun Kim, Hyun Park, Jinwoo Jang, Zahra
- **Related work**: PM integration; [#168](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/168), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/113), DEV-85, DEV-87, DEV-90

### Agenda

- Finalize the midterm narrative and role-based demo.
- Verify new-producer and operator paths in deployment.
- Reconcile reported completion with unresolved integration failures.

### Discussion

- Consumer testing still excluded an unverified Android package; TWA packaging was being considered. Physical-device availability remained a constraint.
- Minsun prepared the midterm presentation. Jinwoo requested less text and clearer separation of the two AI features. Zahra confirmed AI customer support was deployed and added its technical explanation.
- A new operator approval page became usable in the afternoon. Minsun verified farm approval and one operator history record, then found approved-producer New product entry and Kakao re-login failures.
- The PM record was updated to 9 PASS, 6 FAIL, and 3 BLOCKED. Public product-edit propagation, manager refund/recovery, and physical-device journeys remained blocked. These were the recorded results at that time.
- Later, Hyun reported fixes for product entry and capacity-approval tooling and requested deployed verification. This report did not itself clear the earlier test cases.
- The team identified a mismatch between the documented source-analysis deployment state and implementation. Jinwoo confirmed implementation availability and took responsibility for enabling/checking it; source functionality and quality validation remained separate.
- The agreed logo was integrated. Minsun fixed the presentation UI scope for the submission, coordinated overall/role recordings, and submitted the midterm deck before midnight.

### Decisions

- Present implemented AI drafting and AI customer support separately and describe order consistency as a distinct technical issue.
- Include operator approval in the connected demo.
- Record defects and retests explicitly rather than overwrite earlier failures with a general completion message.
- Use stable role-based demo links while recordings are finalized.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Retest new-product entry and approved-producer re-login after fixes | Hyun Park, Minsun Kim | F-07 / F-08; PM tracker |
| Verify deployed capacity approval and source-analysis availability | Hyun Park, Jinwoo Jang | DEV-87 / DEV-90 |
| Complete consumer/producer/operator recordings and final narrative | Minsun Kim, Hyun Park, Jinwoo Jang, Zahra | Midterm demo |
| Preserve blockers and arrange real-device follow-up | Minsun Kim, Hyun Park | DEV-41 / PM integration |

---

## 2026-10-18 — Deployment alignment and producer-confirmed bank transfers

- **Contributors**: Hyun Park, Minsun Kim, Zahra, Jinwoo Jang
- **Related work**: [#131](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/131), [#141](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/141), DEV-67, DEV-70, DEV-71

### Agenda

- Connect deployment to verified main-branch changes.
- Resolve deposit-confirmation ownership.
- Align test URLs, result reporting, and observation tools.

### Discussion

- GitHub Actions was selected for Railway deployment because direct organization integration was unavailable. Zahra identified two necessary protections: deploy only after successful CI and restrict deployment to main. Hyun subsequently reported the deployment controls and Vercel automation completed.
- Zahra clarified whether the platform or producer confirms deposits. Hyun confirmed that the buyer transfers to the farm, and the producer checks the bank record and confirms the matching order in the app. Hyun continued implementation; Zahra offered review support.
- Manager/AI checks were reported passing in their stated environments. Mutating checks were local to protect shared seeds; deployed records were still empty while the frontend used Mock storage. These observations did not establish full deployed E2E readiness.
- Minsun requested continuous test-sheet updates and confirmed the new consumer/producer domains for participant instructions.
- Session replay was accepted for usability observation. The team also identified in-app policy notices as required implementation work.
- Owners were reminded to enter actual effort; newly added work was distinguished from the initial plan. Approval-gated AI spec/code review was introduced as an additional check, not a mandatory merge gate.

### Decisions

- Confirm deposits in the producer app; platform support APIs remain a separate operational path.
- Use farmclub.kr and farm.farmclub.kr in external-test instructions.
- Keep local, deployed, and Mock results distinct.
- Continue integrating before presenting the full journey as ready.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Complete bank-transfer implementation and coordinate review | Hyun Park, Zahra | [#141](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/141) |
| Maintain main-only, CI-success deployment controls | Hyun Park | DEV-67 / DEV-70 |
| Update results, participant guidance, and actual effort records | Minsun Kim, all owners | Iteration 2 schedule / internal tracker |
| Complete the agreed analytics/privacy behavior and in-app notices | Hyun Park | DEV-71 and policy implementation |

---

## 2026-10-17 — Internal pilot, payment scope, and integration priorities

- **Contributors**: Minsun Kim, Hyun Park, Jinwoo Jang, Zahra
- **Related work**: Internal Test 1; payment scope; [DEV-68 / #141](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/141)

### Agenda

- Decide whether the first planned external user test is ready.
- Reduce dependencies blocking the connected service.
- Resolve the payment and iteration scope.

### Discussion

- Hyun reported checkout, Kakao login, and sandbox work ready for PR submission, while the deployment still used the earlier Mock flow. Android packaging and physical-device checks were not complete.
- Minsun changed the first test to an internal pilot. Pending merges, producer/backend integration, and incomplete deployment verification made full external E2E conclusions premature.
- The revised sequence was internal checks on 17 October, integration/fixes and deployed verification on 18–19 October, and an external test on 20 October only if the core journey became ready.
- The team reviewed direct transfer to the farm as an alternative to payment-provider dependencies. Discussion separated the essential order/deposit workflow from additional business expansion.
- Manual producer confirmation after comparing the received transfer with an order was proposed. Attribution of the confirming actor still required clarification and was resolved the following day.
- The team agreed to prioritize a working service and useful user feedback within available development capacity.

### Decisions

- Replace the first external session with an internal pilot and record real status, environment, evidence, and next steps.
- Keep the 20 October external-test scope conditional on integrated/deployed readiness.
- Proceed without listing or transaction fees in the current project scope; concentrate on core implementation and testing.
- Use direct farm payment as the implementation direction; finalize deposit-confirmation responsibility before completing the workflow.
- Broaden recruitment beyond the original consumer age focus where needed without claiming the customer hypothesis has been revalidated.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Run component checks and enter actual outcomes | Hyun Park, Jinwoo Jang, Zahra | Internal Test 1 |
| Verify integrated journeys and decide external-test scope | Minsun Kim | PM integration |
| Implement the agreed direct-transfer ordering workflow after actor confirmation | Hyun Park | [#141](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/141) |
| Prioritize integration, fixes, and deployment checks on 18–19 October | Team | Iteration 2 |

---

## 2026-10-16 — Test readiness, review bottlenecks, and refund behavior

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park, Zahra
- **Related work**: [#96](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/96), [#99](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/99), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/113), [#114](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/114), [#116](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/116)

### Agenda

- Establish what can actually be tested the following day.
- Address review delays and integration dependencies.
- Confirm partial-refund state behavior.

### Discussion

- Minsun requested an evidence-based update by 23:00: current issue/PR state, remaining blockers or assistance, and when a working build could be verified. “Implemented” and “installed/deployed and verified” needed separate labels.
- Jinwoo reported producer frontend completion with backend integration still required; the AI sales-page interface also needed further verification. Review delay was preventing subsequent work.
- The team discussed temporarily relying on each author to inspect their own changes, with additional coordination for overlapping areas. Minsun accepted an interim approach pending a fuller process review; it was not presented as a permanent replacement for the repository policy.
- Zahra reported manager approval/access, AI grounding/handoff, exception/refund history, and weight/Brix fixes merged with CI passing. Deployment behavior was still unverified. DEV-39 had test-setup and migration-numbering issues; DEV-44's checklist had not yet been executed.
- Partial refunds keep Order.status and fulfillment unchanged. Payment/refund history carries the partial-refund state; refundable balance includes product, delivery, and remote-area fees.

### Decisions

- Determine external-test readiness from a working build and actual verification, with proceed/reduce/postpone options.
- Prioritize backend integration and internal testing. Carry social-media work to a later iteration.
- Coordinate migration 0008 before merging overlapping work; keep DEV-39 outside the next external-test scope until verified.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Consolidate component readiness and decide the test format | Minsun Kim | Internal test preparation |
| Complete producer/backend integration and resolve review dependencies | Jinwoo Jang, Hyun Park | [#98](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/98), [#113](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/113) |
| Resolve feedback-test setup and migration ordering | Zahra, Jinwoo Jang | DEV-39 / [#119](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/119) |
| Execute and record manager/AI checks | Zahra | DEV-44 |

---

## 2026-10-15 — UI review follow-up

- **Contributors**: Jinwoo Jang, Hyun Park
- **Related work**: [UI 1.6 PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/98)

### Agenda

- Resolve the review dependency holding up the shared UI work.

### Discussion

- Jinwoo requested a review timeframe for PR #98 so subsequent implementation could proceed.
- A completed review or merge was not confirmed in this day's development update.

### Decisions

- Keep the review dependency visible rather than represent the UI change as merged or available for dependent work.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Confirm the review turnaround and unblock subsequent work | Hyun Park | [#98](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/98) |
| Resume dependent implementation after the review outcome | Jinwoo Jang | Producer/shared UI workstream |

---

## 2026-10-14 — Brand direction and shared design references

- **Contributors**: Jinwoo Jang, Zahra, Hyun Park
- **Related work**: Farmclub logo, illustrations, and Figma reference

### Agenda

- Review the proposed logo and illustration direction.
- Keep the design rationale available to the team.

### Discussion

- Jinwoo shared logo and illustration proposals and requested suggestions.
- Zahra responded positively to the visual direction.
- Hyun asked which references informed the design and requested that the references be collected in Figma.
- Jinwoo described a combination of familiar Korean service references and agreed to organize them with the design.

### Decisions

- Continue refining the proposed brand direction with a shared reference set.
- Treat this as design exploration; no completed code integration or final approval was established in this review.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Organize the logo, illustrations, and references in Figma | Jinwoo Jang | Brand/design workstream |
| Review consistency with the current consumer and producer UI | Team | Brand/design workstream |

---

## 2026-10-13 — Iteration 2 coordination and shared UI implementation

- **Contributors**: Minsun Kim, Hyun Park, Jinwoo Jang, Zahra
- **Related work**: Iteration 2 project; [UI 1.6 implementation, PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/98)

### Agenda

- Confirm the revised schedule and daily coordination.
- Align consumer and producer interface work.
- Coordinate changes to shared files.

### Discussion

- Hyun and Zahra acknowledged the revised schedule. Minsun shared the Iteration 2 Linear project and introduced daily reminders covering deadlines, ownership, and dependencies.
- The immediate implementation priorities were consumer discovery/order/communication, producer core flows, manager APIs, and AI behavior. Reminder dates remained planning commitments rather than completed work.
- Jinwoo proposed a consistent consumer/producer design in the current Figma page. The changes were initially design-only; Hyun agreed that Jinwoo could implement the consumer changes as well.
- Jinwoo opened the UI PR and Hyun agreed to review it. Zahra noted that DEV-31 touched the same files and requested notification after merge.

### Decisions

- Use Linear as the authoritative task list; daily reminders summarize it.
- Implement the agreed consumer and producer changes from the current Figma version.
- Sequence overlapping work around the UI merge and notify the affected backend owner.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Maintain daily priorities and collect schedule feedback | Minsun Kim | Iteration 2 coordination |
| Complete and submit the shared frontend implementation | Jinwoo Jang | [#98](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/98) |
| Review the UI change and communicate its merge | Hyun Park | [#98](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/98) |
| Reconcile the overlapping AI/backend files after the merge | Zahra | DEV-31 / [#99](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/99) |

---

## 2026-10-12 — Iteration 2 planning and effort calibration

- **Contributors**: Minsun Kim, Hyun Park, Jinwoo Jang
- **Related work**: Iteration 2 schedule and task allocation

### Agenda

- Review the Iteration 2 task draft, ownership, estimates, and execution order.
- Establish a shared interface reference for implementation.

### Discussion

- Minsun circulated the initial schedule and requested owner review by 18:00, particularly for missing tasks, assignments, and estimated effort.
- Hyun questioned whether the original 32–44 hours per person reflected realistic expectations. The team distinguished an expected estimate from a deliberately conservative allowance.
- Jinwoo reduced his own estimates and adjusted task order. Minsun revised the initial allocations and requested a second review from the remaining owners.
- The current Figma workspace was shared as the common interface reference.

### Decisions

- Owners should calibrate their own estimates rather than treat the initial draft as a fixed commitment.
- Update task sequence where implementation dependencies require it.
- Keep one shared current design reference to reduce divergent frontend work.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Review and correct assigned tasks and expected effort | All component owners | Iteration 2 schedule |
| Consolidate the revised estimates and order | Minsun Kim | Iteration 2 planning |
| Use the shared current design when implementing frontend changes | Hyun Park, Jinwoo Jang | Frontend workstream |

---

## 2026-10-04 — User study analysis & target decision

- **Attendees**: Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-17 (I1-P13)

### Agenda

- Analyze user study results → revise surveys, decide whether to proceed
- Decide producer and consumer targets
- Online marketing plan
- Remaining spec work

### Discussion

**Producer findings**

- Little experience with pre-orders
- Producers rarely take photos
- → Follow-up phone interviews on these two points after the holiday (Tuesday)

**Consumer findings**

- Priorities: taste/sweetness, freshness/quality, and price come first
- Little experience buying directly from farms
- The main barrier to pre-ordering is not knowing the quality in advance
- Shorter waiting periods are better → needs further validation
- Room to split roles between producer communication and AI guidance
- Among features, growing/harvest content was the most attractive
- Little interest in specific varieties; quality matters more than the growing story

**Consumer target**

- Priority order: **taste/sweetness >> freshness = quality > price**
- Target fruit: fruit where taste/sweetness is the main value
- Age group
  - 20s–30s: little direct-trade experience, may not know where to buy, dislike searching for information themselves
  - 40s–50s: purchasing power and decision-making authority, likely to engage more with farmers (heavy users); 20s–30s act as indirect users (e.g., ordering for parents)
- Gender: leaning toward women

**Premium vs. value**

- Mapped price level (low / normal / high) against quality level; the survey points to **high quality at a normal price** as the main need
- Two possible user funnels
  1. **High price, high quality** — rare, high-preference varieties sold in small volumes (not mandarins). Smaller user base and sales make it easier to control early on, and it supports producers of diverse varieties. Can expand to funnel 2 later
  2. **Normal price, high quality** — widely eaten fruit (mandarins). Affects more users, but mandarins are hard to position as premium
- Selling above common online retail prices was rejected: consumers will not buy

**Mandarin direction**

- Handle all varieties (variety-agnostic) and focus on high-quality produce
- Quality definition
  - Sugar content (Brix) as the key criterion — farms can measure it destructively at harvest; few farms have non-destructive meters
  - Otherwise follow general grading standards (appearance, size)
  - Mixing off-standard produce could create price competitiveness, but options cannot be added mid-growth; decide during production or run it as an event → needs an additional survey

**Online marketing**

- Goal before the next iteration: test interest, validate decided hypotheses, and resolve open ones
- Typical channels (search ads, shopping ads, display ads) are more expensive than expected, and food ads are mostly video → proceed in stages
  1. Find evidence in the user study that it is worth proceeding
  2. Define exactly which hypotheses online marketing must test
  3. Then run marketing
- Alternative: run our own Instagram/YouTube accounts that reach the 40s–50s target

### Decisions

- Revise surveys based on the findings and run follow-up producer interviews
- Consumer target: fruit valued for taste/sweetness, high quality at a normal price; do not price above common retail
- Product direction: mandarins, all varieties, quality defined primarily by sugar content
- Online marketing proceeds in stages; owned social channels considered as an alternative to paid ads
- Open: whether evidence is sufficient for targets and spec/BM, whether MOQ is achievable, and whether hypotheses are validated

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Follow-up phone interviews with producers | Jinwoo Jang | SWPP-12 |
| Additional consumer survey (off-standard produce, pricing) | Minsun Kim | SWPP-13 |
| Decide social channels to operate (instead of paid ad tests) | TBD | SWPP-77 |
| Finalize specs: prototype overview, IA, functional requirements, service policies, prototype specs, tech stack | Hyun Park | SWPP-18–SWPP-23 (I1-P14–P19) |

---

## 2026-10-02 — User study check-in & AI development strategy

- **Attendees**: Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-71

### Agenda

- User study: progress, direction, schedule, and blockers
- AI development strategy (I1-P4)
- Linear ↔ GitHub integration issue
- Business model candidates
- PM reminder routine

### Discussion

**User study progress**

- Producers (Jinwoo Jang): contacted 14; 4 joined the beta, 2 said they would try after reviewing
- Consumers (Minsun Kim): distributed to acquaintances from 10/01, target 50 responses; the number looks achievable
- Pretotype (Zahra): not recorded

**How each member currently develops with AI**

| Member | Tools | Workflow | Pain points |
| -- | -- | -- | -- |
| Zahra | Claude Code, Codex (when tokens run out) | Plan mode back-and-forth → spec file kept updated by the agent, `handoff.md`, a tree of markdown docs handled by a separate agent | Agent changes parts it should not touch |
| Jinwoo Jang | Codex | Writes as many READMEs as possible, placed in the target directories; plan mode; image generation AI and component-level work for frontend | Sometimes skips planning and vibe-codes directly |
| Minsun Kim | Codex (school account for coursework, personal account for parallel tasks) | Simple specs | None reported |
| Hyun Park | Claude Code | Plan/act in Claude Code, cross-checked by a separate GPT agent that reviews and suggests; reviews via `git diff`; follows an in-tool flow | Agent loses context; long dead ends → solved by proposing the direction directly |

**Open questions on AI development**

- Context markdown: each member controls their own, or one shared file?
- How much freedom each member has in development
- Review process
- Flow for resolving problems

**Proposed workflow (Spec-Anchored)**

1. Create a Linear issue (used as the work order) → notify related members
2. Create a branch
3. Generate an AI `tasks.md` (spec file) and push it; the spec lives in the folder being worked on, and diffs are fed back to the AI
4. Open a draft PR from branch to `main` → notify related members
5. CI runs (GitHub Actions)
6. Draft PR → ready for review, request reviewers
7. Address review comments
8. Merge (`main` → branch, then branch → `main`) → GitHub Actions deploy (CI/CD)

- Shared rules as files in the repo (PR context, review, file structure) under `.agents/skill`
- Branch strategy still open: `main` + feature branches only, or add a `dev` branch with a dev server (branch → `dev` → test on dev server → `main` → retest)

### Decisions

- Every member writes up their AI development approach
- Linear ↔ GitHub integration still unresolved (resolved on 10/06)
- Each member adds business model candidates to the shared list
- PM reminder routine: remind the day before and 5 minutes before each meeting; morning daily status briefing (today's tasks and deadlines). The PM is building an AI service to automate the briefing

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Write up each member's AI development approach | All | SWPP-54 |
| Decide open questions on AI development | All | SWPP-55 |
| Finalize the task workflow | Hyun Park | SWPP-56 |
| Write shared AI rule files | Hyun Park | #11 |
| Decide branch strategy | Hyun Park | SWPP-58 |
| Set up CI/CD pipeline | Hyun Park | #10 |
| Collect business model candidates | All | SWPP-60 |
| Run PM reminder routine | Hyun Park | SWPP-61 |
| Build daily briefing AI | Hyun Park | SWPP-62 |
| Continue user studies | Jinwoo Jang, Minsun Kim | SWPP-12, SWPP-13 |

---

## 2026-09-30 — Linear integration & user study roles

- **Attendees**: Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-70

### Agenda

- Linear ↔ GitHub integration issue
- User study roles and responsibilities

### Decisions

- Linear ↔ GitHub: integration appears possible once the organization that owns the repository approves it; approval requested
  - Follow-up (10/06): connected directly to the course repository after approval. Only development issues (DEV team) are synced to GitHub
- User study roles: producer survey (Jinwoo Jang), consumer survey (Minsun Kim), pretotype marketing (Zahra)

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Run producer survey | Jinwoo Jang | SWPP-12 (I1-P8) |
| Run consumer survey | Minsun Kim | SWPP-13 (I1-P9) |
| Build and launch pretotype page | Zahra | SWPP-11, SWPP-14 (I1-P7, P10) |

---

## 2026-09-28 — Iteration 1 kick-off: specs & schedule

- **Attendees**: Hyun Park (PM), Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-7 (I1-P3)

### Agenda

- Onboarding to Linear and GitHub
- Repository policy
- Iteration 1 schedule review
- User study channels and roles
- Schedule for spec discussion and review meetings

### Discussion

- Everyone joins the Linear workspace
- GitHub repository access: only Zahra was registered; Jinwoo, Minsun, and Hyun to be invited via the TA
- Schedule: the PM section of the schedule was expanded in more detail
- Proposal: every member also acts as the planner for the part of the code they build (writing a short planning spec before implementing)
- Planned a morning session (10:00, about 1.5 hours): presentation of the user survey result analysis and explanation of the AI adoption strategy

### Decisions

- All code goes into the GitHub repository as a **monorepo**
- Iteration 1 goal: validate core hypotheses and decide Go/Pivot → finalize specs → build and deploy a prototype demo
- User study roles: producer survey (Jinwoo Jang), consumer survey (Minsun Kim), pretotype marketing (Zahra)
- **Spec discussion meeting**: Sunday, October 4, 15:00–18:00. Members who can attend discuss the specs; decisions are shared with and confirmed by absent members afterward
- **Review meeting**: tentatively Sunday, October 12, 15:00. Any schedule change is shared quickly and adjusted flexibly
- **Pretotype**: build separate pages for consumers (buyers) and producers
  - Marketing is also run separately for each side; Hyun Park gives feedback
  - Sign-ups are collected with Google Forms
  - A personal data collection consent notice must appear at the top of each form (required by law)
  - Upload drafts to GitHub

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Request GitHub access for Jinwoo, Minsun, and Hyun from the TA | Hyun Park | SWPP-53 |
| Write separate consumer and producer pretotype pages with the consent notice, upload drafts to GitHub | Zahra | SWPP-11 (I1-P7) |
| Prepare producer survey | Jinwoo Jang | SWPP-5 (I1-P1) |
| Prepare consumer survey | Minsun Kim | SWPP-6 (I1-P2) |
| Share decisions from the 10/04 spec meeting with absent members | Hyun Park | SWPP-22 (I1-P18) |
| Create repository | Hyun Park | #12 |
| Update schedule sheet | Hyun Park | SWPP-10 (I1-P6) |

---

## 2026-09-24 — Schedule & refined proposal

- **Attendees**: Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-69

### Agenda

- Share the project schedule (Google Sheet)
- Review the refined proposal

### Discussion

- Key points from TA feedback
  - It is unclear why AI matching is essential to solving the problem
  - The plan for how the LLM contributes to matching needs to be more concrete
  - Overall, it is not yet clear what exactly we are trying to build
- Response: first define the problem and the evaluation criteria ourselves, then explain the role of AI against those criteria

### Decisions

- Shared the schedule sheet and the refined proposal document
- Meeting notes are recorded with Granola (the latter part of this meeting was recorded from a phone)

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Move meeting notes to GitHub | Hyun Park | SWPP-63 |

---

## 2026-09-15 — Idea selection

- **Attendees**: Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-68

### Agenda

- Choose one refined idea: farmland / healthcare / curated shop
- Flesh out the chosen idea

### Decisions

- Selected **AI-based demand-first agricultural matching**
- Started detailing the idea

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Finalize team name and mission/vision (now that the idea is chosen) | All | SWPP-64 |

---

## 2026-09-13 — Idea pitch & team setup

- **Attendees**: Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Linear**: SWPP-67

### Agenda

- Pitch ideas and narrow down the direction
- Team name, goal, member introductions, and working principles
- Share a common team calendar

### Discussion

- Idea discovery lenses: problem-driven, tech-driven, user-driven, trend/change-driven, asset-driven, BM-driven
- Team name: "On My Mind" proposed as a placeholder (also floated: "Money on My Mind"). Names usually carry the team's mission, so the final name will be chosen after the idea is decided
- Goal framing: build a service that leaves with real demand from the field
  - Mission (why we exist) is broader and survives a pivot; Vision (where we are going) is concrete and easy to check
  - Draft — **Mission:** *Ideas into markets.* / **Vision:** *Build something people pay for.*
- Working principle examples: don't procrastinate, report problems immediately, focus on what needs to be done

### Decisions

- Shortlisted three ideas: AI for farmland/agriculture, a service that turns taste and recommendations into product sales, and healthcare
- Team name and mission/vision to be finalized after the idea is chosen
- Shared events are managed in the common team calendar
- Members introduced themselves

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Finalize team name and mission/vision | All | SWPP-64 |
| Write down team working principles | All | SWPP-65 |

---

