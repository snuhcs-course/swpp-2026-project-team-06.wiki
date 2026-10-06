# Meeting Logs

> Generated from `docs/wiki/meetings/`. Do not edit this page on the Wiki.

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

