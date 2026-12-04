# Meeting Logs

> Generated from `docs/wiki/meetings/`. Do not edit this page on the Wiki.

## 2026-12-04 — Farmer demo PR and the combined demo video

- **Record type** — Direct message between Zahra and Jinwoo
- **GitHub** — PR #1017

### Discussion

- **Farmer demo.** Jinwoo opened PR #1017 with the I5 farmer demo video and its recording workflow, and asked Zahra to review and merge it.
- **Combined video.** The I5 demo was then recorded again as one video (consumer, farmer, and AI and operations) on the `iteration-5-demo` branch, so PR #1017 was closed without merging.

### Decisions

- The I5 demo is one combined video on the `iteration-5-demo` branch.

---

## 2026-12-03 — AI chat history, Beta dates and the demo video

- **Record type** — Asynchronous standup via KakaoTalk, plus a direct message between Zahra and Jinwoo

### Discussion

- **AI Collaboration Report.** Zahra reminded Minsun and Hyun to write their sections.
- **AI chat history.** Jinwoo asked whether Zahra was building the chat that links to the product page, and noted that the AI chat cannot read earlier messages in the conversation. He offered to take this. Zahra opened an issue for using the recent conversation in AI replies and reassigned the product page chat work to Jinwoo. Jinwoo will do it when he has time; it is not needed for the I5 submission.
- **Beta and final dates.** Beta runs 12/7–12/11. Nothing extra is submitted for Beta in I5. The poster (A0, uploaded to the eTL assignment box) is due 12/11, and the final submission is 12/13.
- **Demo video.** The remaining urgent item for Jinwoo was the demo video. He said he would send it the same day.

### Decisions

- The AI chat history fix targets Beta (12/7), not the I5 submission.

### Action Items

| Item | Owner |
| --- | --- |
| Send the demo video | Jinwoo |
| Use the recent conversation in AI chat replies, and the product page chat | Jinwoo |
| Personal sections of the AI Collaboration Report | Minsun, Hyun |

---

## 2026-12-02 — Alpha fix assignments, deadlines and page reviews

- **Record type** — Asynchronous standup via KakaoTalk, plus a direct message between Zahra and Jinwoo
- **GitHub** — PR #885, PR #938, PR #941, PR #947, PR #951

### Discussion

- **Deadlines to Beta.** Zahra posted the remaining I5 schedule: 12/2 personal sections of the AI Collaboration Report and the OneStore resubmission; 12/3 demo video and demo branch, Testing Documentation and demo segments; 12/4 I5 package submission; 12/5 Alpha and UAT fixes done, Beta participants recruited and the Sentry build approved; 12/6 Beta candidate build check; 12/7 Beta starts. Members should check their Linear issues and say the same day if anything is too much.
- **Assignments.**
  - Jinwoo: his AI report section, the demo branch, README and video, the farmer demo segment, the chat and news room restructure, the Alpha chat fixes (copying, AI typo, AI no reply, news banner color), the farmer photo fixes, farmer Beta recruitment, the Beta candidate check, and closing or finishing PR #831 (refund wording).
  - Minsun: her AI report section, Testing Documentation (UAT cycle 2 and Alpha results), the consumer demo segment, the Alpha order, deposit and navigation fixes, and consumer Beta recruitment.
  - Hyun: build both store apps from main, test a crash in each build and check it in Sentry, then resubmit to OneStore the same day (approval needed by 12/5). If there is time, a separate ANR test build that is not uploaded to OneStore.
- **News room restructure.** The news room moves out of the chat tab into a board, buyers answer with comments, and the chat tab keeps only 1:1 chats. The same complaint came up four times from the 11/4 evaluation to the Alpha. Jinwoo starts with a design proposal; if it cannot all ship before Beta, labels and navigation go first. Jinwoo's PR #951 moved farm news out of the chat tab and starts product inquiries from chats; Jinwoo agreed that Zahra could review and adjust it.
- **Zahra's status.** Done: the AI page pipeline (PR #885, merged and deployed 12/1), crash, freeze and server error reporting to PostHog, PostHog in the store apps, Sentry in the privacy policy, the Beta testing plan, the welcome screen and sign-in entry, the courier rule for tracking numbers, test account fixes, and the Alpha triage. In progress: back navigation and a home login button, welcome animation, E2E tests for the new product screen, helping merge Minsun's PR #814, fan badges, and the Beta telemetry plan.
- **Alpha fixes closed.** Jinwoo closed the "AI no reply" issue because it could not be reproduced, and closed the AI typo issue because it needs a larger change together with the chat work.
- **OneStore and Kakao.** Hyun resubmitted to OneStore. He reported that the Kakao Business review was rejected because the channel had no product, so he added a product listing and asked the team not to delete it.
- **Linear cleanup.** Zahra cleaned up issues that had stayed open in Linear for a long time.
- **TA comment from UAT cycle 2.** Zahra asked what the TA meant by "AI to the producer side". Jinwoo had already fixed it: the AI speaks for the farmer, so its chat bubbles should appear on the farmer's side, not always opposite the user.
- **Review follow-up (direct message).** Zahra merged PR #885 and opened issues for the formatting and product page UI/UX points from Jinwoo's review. She also added the welcome screen (shown on first visit) and a new farm page on main. Jinwoo liked them and left review comments on PR #947 (welcome screen), PR #941 (farm profile page) and PR #938 (home farm row), to be handled after urgent work. Zahra opened one fix issue for each review. Jinwoo asked about an emoji CI failure he could not see; it was the emoji E2E isolation issue, which Linear had closed by mistake.

### Decisions

- The news room becomes a board with comments, and the chat tab keeps only 1:1 chats. Labels and navigation ship first if the full change misses Beta.
- Beta starts 12/7.

### Action Items

| Item | Owner |
| --- | --- |
| Alpha chat and farmer fixes, news room restructure, demo branch and video | Jinwoo |
| Alpha order and deposit fixes, Testing Documentation, consumer demo segment | Minsun |
| Store builds, Sentry crash check, OneStore resubmission | Hyun |
| Fix the review comments on PR #938, #941 and #947 | Zahra |
| Personal sections of the AI Collaboration Report | Each member |

---

## 2026-11-30 — In-class Alpha testing and fix triage

- **Record type** — Asynchronous standup via KakaoTalk, around the in-class Alpha testing session
- **GitHub** — PR #885

### Discussion

- **Alpha preparation.** The course asked each PM to join the team's Slack testing channel before class and invite the team, the assigned testers and the TA. Zahra invited everyone in the afternoon. Jinwoo set up the consumer tester accounts (`uatc2a`–`uatc2d`) and the farmer accounts (`uatp2a`, `uatp2b`), including a news room post, an order waiting for deposit confirmation and an AI handoff question.
- **Tester guide.** Minsun prepared the consumer tester guide. Zahra added the farmer scenario and posted the final guide (v1.5) in the Slack channel. The last task originally needed a team member to step in during the test, so Zahra changed it. Unlike UAT, no team member intervenes during the Alpha (for example, by changing prices).
- **Optional farmer tasks.** Testers who finish the consumer tasks early can try the farmer tasks. There are only two farmer accounts, so the accounts are assigned: `uatc2a` uses farm A, `uatc2b` uses farm B, and `uatc2c` and `uatc2d` do only the consumer tasks. The shared tracking sheet did not need an update.
- **Alpha findings (Jinwoo's triage).**
  - P0 bugs: going back from order details closes the app when there is no page to go back to (likely the Android app); copying chat text copies the whole screen until a refresh; the AI chat misread a typo (달아요 ↔ 달라요), to be added to the bug set; a farmer login failed, to be checked first as an account assignment problem or a real bug; one AI chat got no reply, to be checked in the logs.
  - P1 UX: the news room, 1:1 chat and product chat are confusing (three testers, the biggest issue) — let consumers start a product question from the chat tab, open the news screen from "농가 소식 전체", and make the three kinds of chat clearly different; the "판매 품목" entry is hard to find; show a summary of the ordered product at the top of order details; make the buttons on the deposit guide screen ("입금 마쳤어요" and "예약 취소") clearly ranked; ask for confirmation before canceling a reservation; give the news room banner its own color.
- **AI page drafting (PR #885).** Zahra asked Jinwoo to review PR #885 and try the new product flow on a local setup, with a local database only: upload materials, check the extracted information and images, resolve the open questions, then publish. Jinwoo should try different materials (PDF, image, text, long image). Some known bugs remain and will be fixed later. Jinwoo's review notes: check the formatting, look at the product page UI/UX, and let a tapped photo open larger. Zahra will tell Jinwoo when the PR is finished.

### Decisions

- No team intervention during Alpha tests.
- Farmer accounts for optional farmer tasks are assigned (`uatc2a` → farm A, `uatc2b` → farm B).
- Alpha fixes are split into P0 bugs (reproduce, then fix) and P1 UX changes, with items raised by several testers first.

### Action Items

| Item | Owner |
| --- | --- |
| Split the Alpha fixes into tasks and assign them | Zahra |
| Work on the P1 UX items | Jinwoo |
| Review PR #885 and test the new product flow locally | Jinwoo |
| Finish PR #885 and tell Jinwoo | Zahra |

---

## 2026-11-29 — ANR telemetry and notification provider

- **Record type** — Asynchronous standup via KakaoTalk

### Discussion

- **ANR telemetry.** The course requires ANR, crash reports, feature usage and response time in telemetry, with an ANR rate under 1%. Zahra found that PostHog reports ANRs only for apps on Google Play, by importing them from Play Console, and its SDK has no ANR detection. Our apps are distributed on OneStore, so PostHog cannot measure ANR for them.
- **Plan.** Add Sentry to both apps, build them and resubmit to OneStore by Dec 2, aiming for approval before Beta starts on Dec 7. If the builds are not approved by Dec 5, the fallback is the PostHog freeze measure (the app blocked for 5 seconds or more), which ships as an over-the-air update and needs no new review. Hyun agreed: Sentry had been the plan for monitoring from the start, with PostHog for user analytics, and OneStore usually approves quickly.
- **New-order notifications.** Hyun set the rules: a KakaoTalk notification by default, and a text message when KakaoTalk fails or the farmer prefers texts. Hyun first chose Solapi as the sending service, because KakaoTalk notifications must go through a sending service and it also handles texts. Solapi needs a fixed IP address, which our Railway plan does not have, so Hyun switched to NAVER Cloud SENS. Hyun has applied. The sender number review takes up to 3 business days and the KakaoTalk business channel review takes 3–7 days.
- **Sentry progress.** Hyun invited the team to Sentry as admins and finished adding Sentry to the apps the same evening (in the merge queue). Hyun will resubmit to OneStore once Sentry is in the privacy policy.
- **Alpha preparation.** Zahra shared the Beta testing plan and asked Minsun and Jinwoo to finish their Linear tasks before the Alpha test the next day.

### Decisions

- Use Sentry in new store builds for ANR and native crash reports. Keep the PostHog freeze measure as the fallback if the builds are not approved by Dec 5.
- Send new-order notifications with KakaoTalk by default and text messages as the fallback, through NAVER Cloud SENS.

### Action Items

| Item | Owner |
| --- | --- |
| Add Sentry to both apps, build and resubmit to OneStore (by Dec 2) | Hyun |
| Add Sentry to the privacy policy before the new builds are released | Zahra |
| Follow the SENS sender number and KakaoTalk channel reviews | Hyun |

---

## 2026-11-28 — OneStore links and course submission

- **Record type** — Asynchronous standup via KakaoTalk

### Discussion

- **OneStore links.** Hyun shared the public OneStore pages for both apps: the consumer app "farmclub" and the farmer app "farmclub 농가". Testers can now install both apps from OneStore.
- **Course submission.** Jinwoo flagged a course deliverable due the next day. Zahra prepared the team's submission package and shared it in the chat.
- **Telemetry access.** Hyun made Zahra an admin of the PostHog project.

### Decisions

- None recorded.

---

## 2026-11-27 — New-order notifications and OneStore release

- **Record type** — Asynchronous standup via KakaoTalk

### Discussion

- **Farmer QA (Jinwoo).** When a consumer places an order, the farmer gets no notification, so they have no way to know a new order arrived.
- **Notification options.** Hyun listed the options: web push is hard on a plain web app; push works if the farmer installs the PWA or the store app; KakaoTalk notifications and text messages to the farmer's phone number also work. Jinwoo said a KakaoTalk notification alone would be enough. Hyun will start with KakaoTalk as the default.
- **OneStore builds.** The consumer app on OneStore is version code 12 (internal build). The farmer app was resubmitted as version code 9 (internal build). Both apps were approved in the evening, and Hyun published them on OneStore that night.
- **Beta farms.** One candidate farm could not be reached, so the Beta goes ahead with four farms.
- **AI page drafting.** Jinwoo has tried one AI-drafted product page so far.

### Decisions

- New-order notifications for farmers use KakaoTalk by default.
- The Beta runs with four farms.
- Both apps are published on OneStore.

### Action Items

| Item | Owner |
| --- | --- |
| Build new-order notifications for farmers (KakaoTalk first) | Hyun |
| Try the remaining AI-drafted product pages | Jinwoo |

---

## 2026-11-26 — Beta farms, consumer recruitment and OneStore status

- **Record type** — Asynchronous standup via KakaoTalk

### Discussion

- **Beta farms.** Jinwoo reached the candidate farms by phone. Four agreed to join, one declined because its harvest is already sold out, and one has not answered yet. The team discussed whether six farms selling similar citrus would be too many for testers to choose between and for one person to support. It settled on onboarding everyone who agrees, with Jinwoo collecting farmer questions and passing them to the right teammate.
- **Real sales.** Testers are not required to buy, but real purchases are welcome. Consumers pay the farm directly by bank transfer, and Farmclub does not take the money, so a farm loses nothing if no one buys. Jinwoo completed one real transaction with a tester the same evening. Telemetry counts only completed purchases for the purchase measures.
- **Consumer recruitment.** Minsun proposed recruiting at least 12 consumers with an interest in buying: 6 from her network and 2 from each other member. The two Alpha testers she knows will be encouraged to try a real purchase.
- **Farmer onboarding message.** Jinwoo shared the message he sends to farmers. It covers registering the farm, the in-app guide and the bank account, creating a product with "AI로 채우기", requesting a sale, AI reply settings with a preview, posting in the news room, and confirming deposits and shipping.
- **OneStore.** The consumer app was approved and can be distributed. The farmer app needs changes and will be resubmitted (Hyun).
- **Feedback.** A farmer tester again found the news room and the 1:1 chat confusing.
- **Farmer QA (Jinwoo).** Two new findings on the farmer app: the farm profile has no way to upload a photo, and product photos are shown in a fixed aspect ratio, so images that do not match it are cropped.
- **AI page drafting.** Zahra is reworking the AI drafting flow before merging it, and the flow will change a lot. Zahra asked Jinwoo how many product pages Jinwoo had tried so far, to try the rest the next day, and to review the new flow before the merge.
- **Tool access.** Zahra got access to the team's PostHog project, and Hyun invited the team to the Expo organization.
- **Other.** Jinwoo will review Minsun's fan features PR (challenges and farm warmth, #814) once it is ready. Hyun will hand an Android test phone to Minsun in class.

### Decisions

- Onboard all farms that agree, up to six. Four are confirmed so far.
- Real purchases are allowed but not required. Consumers pay the farm directly.
- Target at least 12 consumer testers.

### Action Items

| Item | Owner |
| --- | --- |
| Approve farm applications and relay farmer questions | Jinwoo |
| Recruit 6 consumer testers | Minsun |
| Recruit 2 consumer testers each | Zahra, Jinwoo, Hyun |
| Fix and resubmit the farmer app to OneStore | Hyun |
| Review the fan features PR (#814) when ready | Jinwoo |
| Hand the Android test phone to Minsun in class | Hyun |
| Try the remaining AI-drafted product pages and review the new drafting flow before merge | Jinwoo |
| Triage the farmer QA findings (farm profile photo upload, product photo cropping) into the pre-Beta fixes (DEV-416) | Jinwoo |

---

## 2026-11-25 — TA meeting: user analysis and Alpha/Beta preparation

- **Attendees** — Hyun Park, Minsun Kim, Jinwoo Jang, Zahra
- **Record type** — TA meeting (in person), with same-day KakaoTalk preparation and follow-up

### Agenda

- Iteration 5 schedule and current priorities.
- Working demo: changes since the previous version.
- Feature testing criteria and acceptance testing (UAT cycle 2) results.
- Page generation results and limits.
- Beta testing plan, telemetry, server operations, and LLM contingency.
- Documentation status and questions for the TA.

### Preparation

- Jinwoo shared new Farmclub emoticons for chat.
- Minsun shared the design for fandom features: challenges and a "you are this farm's Nth follower" message, so the presentation could reference them before merge.
- The demo reused last week's I3 vs I4 farmer and buyer flow videos, because the newest changes were not merged yet.
- Page generation: with the revised source-reference mapping and corrected essential-fact criteria (some previously counted misses were unreasonable), essential-fact coverage on 47 known sources, run twice, rose from 246/272 (90.4%) to 263/272 (96.7%). Nine content or scoring misses remain. Partially processed sources are reported separately as processing failures, not as content errors.
- The class announced Alpha tester sign-up for the Nov 30 in-class Alpha, due Nov 26 23:59. The Alpha assignment carries over to Beta (Dec 7–11).

### TA Feedback

- **App identity** — Describe the app in one or two sentences, and each core feature the same way. This matters especially for the poster.
- **Telemetry** — Define measures from that app definition, not from whatever events exist. Example: how long it takes a consumer to follow a farm or to buy from one.
- **Metrics** — Explain what each metric means and why it matters. A number alone is not enough.
- **Distribution** — Browser-based access as the fallback testing route is appropriate.
- **Page generation** — The proposed page-generation flow looks good.

### Decisions

- Write a one-sentence app definition and one-line feature definitions, and derive the Beta telemetry measures from them.
- Present every metric with its definition and the question it answers.
- Keep browser access as the Alpha/Beta fallback.

### Action Items

| Item | Owner |
| --- | --- |
| Draft the app and feature definitions for the poster | Zahra, with the team |
| Map telemetry measures to the definitions and check existing PostHog events | Zahra, Jinwoo |
| Finish the producer editing page | Jinwoo (done Nov 26) |
| Contact at least four farms on Nov 26 to list real products | Jinwoo |
| Sign up for an Alpha slot by Nov 26 23:59 | Everyone |

---

## 2026-11-24 — PR #795 and generated-page review

- **Record type** — Asynchronous review coordination via KakaoTalk
- **GitHub** — PR #795

### Discussion

- Jinwoo's PR #795 review raised page organization, repetition, the Korean quality rubric, and whether the selected essential facts were justified.
- Zahra asked for a focused review of a few generated pages, looking at natural Korean, structure, repetition, and the relevance of the included facts. A review package was shared.
- The current workflow extracted PDF text. Image extraction for visual polish was still in progress, so this review focused on text accuracy and naturalness.
- Jinwoo's first review of the representative pages (not a full gold or release approval):
  - Image-based source: the facts were kept well, but the source's distinctive writing style was lost, leaving only bare facts. Placing the origin details together looked deliberate and was welcome.
  - PDF source: generated sentences dropped the source's connectives and transitions and read as choppy, so the connecting language should be restored. The summarizing direction itself was good.
  - Small interpretation differences, such as how a fruit-count range was phrased, were acceptable as generated.

### Decisions

- Use a small sample to assess the generated pages against the agreed quality criteria.
- Continue image extraction as a follow-up to the text review.
- Restore source connectives and the producer's voice in the next text pipeline revision.

### Action Items

| Item | Owner |
| --- | --- |
| Review the sample for writing and content quality | Jinwoo |
| Continue image extraction work | Zahra |
| Restore sentence connectives and source tone in generated copy | Zahra |

---

## 2026-11-24 — OneStore resubmission and APK issues

- **Record type** — Asynchronous coordination via KakaoTalk

### Discussion

- Hyun reported that the OneStore submission was rejected and that he would fix the issues and resubmit.
- Jinwoo asked for the remaining test product listing to be taken down before the store review. Real farm products will be listed after the team contacts the participating farms.
- Hyun's open fix was already in a PR. Jinwoo reviewed and merged it the same evening.
- Jinwoo noted several unexpected malfunctions while building the Android APK.

### Decisions

- Remove test listings from public view before resubmitting to OneStore.

### Action Items

| Item | Owner |
| --- | --- |
| Fix the rejection issues and resubmit to OneStore | Hyun |
| Contact farms to list real products | Jinwoo |
| Follow up on APK build malfunctions | Hyun, Jinwoo |

---

## 2026-11-23 — UAT cycle 2 and Iteration 5 planning

- **Record type** — Asynchronous coordination via KakaoTalk

### Discussion

- Zahra shared the proposed Iteration 5 ownership split and priorities, including UAT, Alpha/Beta preparation, defect follow-up, and release-readiness work.
- Zahra shared UAT cycle 2 tester and facilitator materials and a record sheet. Jinwoo reported completing the test and raised an access issue with the facilitator materials.
- The team agreed that generated pages could be reviewed using a small sample, focusing on organization, repetition, natural Korean, and whether key facts fit the evaluation criteria. They also discussed building AI checks on the existing producer and consumer tasks.
- Jinwoo shared product feedback for follow-up, including producer order management, chat, and AI responses. He also reported that the OneStore test was complete.

### Decisions

- Use the existing producer and consumer task sets as the starting point for AI feature testing.
- Review a representative sample of generated pages instead of checking every item.

### Action Items

| Item | Owner |
| --- | --- |
| Review generated pages against the agreed quality criteria | Jinwoo |
| Align the UAT record sheet with the test materials | Zahra |

---

## 2026-11-22 — Iteration 5 kickoff check-in

- **Record type** — Asynchronous coordination via KakaoTalk

### Discussion

- Jinwoo confirmed that his work had been submitted and checked the timing of the next day's kickoff. The team coordinated around availability; no final time is recorded in the messages.

### Action Items

| Item | Owner |
| --- | --- |
| Confirm the kickoff time | Team |

---

## 2026-11-19 — Login and submission readiness

- **Record window** — 14:30–15:00
- **Contributor** — Jinwoo Jang
- **Record type** — Asynchronous status update via KakaoTalk

### Agenda

- Share login readiness and prepare the submission handoff.

### Discussion

- Jinwoo reported earlier that day that operator-issued ID/password login was ready for UAT. He asked the team to update the status of finished work before submission.

### Action Items

| Item | Owner |
| --- | --- |
| Update completed issues in Linear | Each team member |

---

## 2026-11-18 — TA feedback and follow-up

- **Record window** — 22:00–22:30
- **Contributor** — Jinwoo Jang
- **Record type** — Asynchronous follow-up via KakaoTalk

### Agenda

- Capture the TA's feedback for the next iteration.

### Discussion

- In the earlier TA meeting recap, Jinwoo shared two points. Prioritize overall app readiness if AI draft quality remains weak, and strengthen the experience of following and supporting a farm.

### Action Items

| Item | Owner |
| --- | --- |
| Review draft quality when deciding the feature's scope | Team |
| Consider farm fandom improvements in the next iteration | Team |

---

## 2026-11-17 — Iteration 4 submission standup

- **Time:** 18:30–19:00 KST (30 minutes)
- **Note taker:** Jinwoo Jang

### Agenda

- Prepare for the Iteration 4 submission around the TA meeting.

### Discussion

- Jinwoo asked team members to submit their individual AI Collaboration Report contributions and update their task progress in Linear before the deadline.

### Action Items

| Item | Owner |
| --- | --- |
| Submit individual AI collaboration contributions for the team report | Each team member |
| Update the status and progress of assigned issues in Linear | Each team member |

---

## 2026-11-16 — In-class UAT preparation

- **Record window** — 13:30–14:00
- **Contributors** — Jinwoo Jang, Minsun Kim
- **Record type** — Asynchronous preparation via KakaoTalk
- **In-class UAT participants** — Two classroom testers

### Agenda

- Share instructions and confirm facilitator roles before class.

### Discussion

- Jinwoo shared instructions for the consumer and producer tasks. Minsun was assigned to introduce the price change and the stock shortage during the consumer tasks. Jinwoo was assigned to observe the producer tasks and record outcomes.
- The classroom workbook contains the two testers' outcomes and satisfaction ratings. The TA's session moved to a separate follow-up.

### Action Items

| Item | Owner |
| --- | --- |
| Facilitate the price-change and low-stock scenarios | Minsun |
| Observe and record the producer scenarios | Jinwoo |

---

## 2026-11-15 — Progress check for the TA meeting and UAT

- **Contributors:** Jinwoo Jang, Minsun Kim, Zahra, Hyun Park
- **Record type:** Asynchronous coordination via KakaoTalk (about 1 hour)
- **Note taker:** Jinwoo Jang

### Agenda

- Share each member's Iteration 4 progress.
- Collect material for the TA meeting presentation on Wednesday, 18 November.
- Get ready for the in-class UAT on 16 and 18 November.

### Discussion

- Members shared progress for the TA meeting and the UAT.
- Jinwoo reported fixes based on feedback from the first farmers using the production producer app:
  - Merged: a default product photo when none is set ([#605](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/605)), save feedback in the sales-page editor ([#607](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/607)), less page lag across the apps ([#609](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/609)), smaller published product photos ([#611](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/611)), a link to the consumer page on the producer home ([#606](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/606)), and sold-out products that stay listed ([#608](https://github.com/snuhcs-course/swpp-2026-project-team-06/pull/608)).
  - In progress: Brix and size fields that accept input even while the sales page has unsaved edits.
- Minsun shared notes from a consumer walkthrough:
  - A Brix value such as "12 Brix" means little to most consumers. The product page could compare it with a familiar snack (for example, "about as sweet as a Mon Cher cream cake; recommended for people who love sweet fruit").
  - In chat, the difference between the news room and a 1:1 chat is not clear. Consumers need a short guide on which one to use, and the rooms where the AI customer-support feature answers should be clearly marked.
  - Pressing Enter does not send a chat message; only the arrow button does. Options: send on Enter, or show a placeholder hint ("Type a message and press the arrow") that disappears while typing.
  - Consumers should get an onboarding guide like the producer onboarding.
- Zahra asked how to use the AI evaluation sets. Jinwoo (PM) decided that she tunes on the existing development set and runs the holdout set once, at the end, on the final version.

### Decisions

- Jinwoo presents at the TA meeting on Wednesday, 18 November.
- Jinwoo (PM): tune the AI features on the development set and run the holdout only once, on the final version.

### Action Items

| Item | Owner |
| --- | --- |
| Prepare and give the TA meeting presentation (18 November) | Jinwoo |
| Finish the Brix and size input fix | Jinwoo |
| Tune the AI features on the development set; run the holdout once at the end | Zahra |

---

## 2026-11-12 — UAT and pilot test plan

- **Contributors:** Jinwoo Jang, Minsun Kim, Zahra, Hyun Park
- **Record type:** Asynchronous coordination via KakaoTalk (about 1 hour)
- **Note taker:** Jinwoo Jang

### Agenda

- Review the current status of Iteration 4 work.
- Decide how to run testing with real users, separate from the in-class UAT.
- Assign follow-up work after the Kakao Business approval.

### Discussion

- The team reviewed the current status of each member's I4 work.
- The in-class UAT (16 and 18 November) follows the UAT sheet: scripted scenarios with acceptance criteria, run with classmates.
- Sessions with real users differ from the class UAT. Real users (farmers and consumers) use the production app on their own phones in a short, observed session. The team agreed to call this a pilot test: it comes after UAT and before the beta in the next iteration.
- For the pilot test, the team will collect qualitative findings (observation notes, SUS and a short interview) and quantitative data from PostHog.
- The Kakao Business approval has been granted, so the features that depend on it can now be built.

- Jinwoo shared the UAT workbook and reported that he had submitted it.

### Decisions

- Run real-user testing as a pilot test, not as UAT.
- Use observation notes, SUS with a short interview, and PostHog data as the pilot test evidence.
- Hyun takes the work that the Kakao Business approval now makes possible.
- Jinwoo adds the postal code (address search) API.

### Action Items

| Item | Owner |
| --- | --- |
| Build the features enabled by the Kakao Business approval | Hyun |
| Add the postal code (address search) API | Jinwoo |
| Contact pilot test participants (farms and consumers) today or tomorrow | Minsun, Jinwoo |
| Finalize the baseline and evaluation criteria | Zahra |

---

## 2026-11-10 — Classroom UAT scope

- **Record window** — 10:00–10:30
- **Contributors** — Jinwoo Jang, Minsun Kim
- **Record type** — Asynchronous coordination via KakaoTalk

### Agenda

- Confirm the scope of classroom UAT.

### Discussion

- Jinwoo shared the draft UAT sheet on 9 November and raised a concern about the number of scenarios. Minsun reviewed the sheet and suggested no changes.

### Decisions

- Focus classroom UAT on reservation and payment. Evaluate the AI features separately.

### Action Items

| Item | Owner |
| --- | --- |
| Finalize the classroom UAT sheet around reservation and payment | Jinwoo |

---

## 2026-11-08 — Iteration 4 roles and testing priorities

- **Contributors:** Jinwoo Jang, Minsun Kim, Zahra, Hyun Park
- **Record type:** Asynchronous coordination via KakaoTalk
- **Note taker:** Jinwoo Jang

### Agenda

- Confirm responsibilities for Iteration 4.
- Discuss the workload and priorities for the two AI features.
- Set a target for testing the actual transaction flow.

### Discussion

- Jinwoo proposed the following responsibilities:
  - Jinwoo: PM and producer testing.
  - Minsun: consumer testing.
  - Zahra: evaluation and improvement of AI chat and draft filling.
  - Hyun: bug and UX fixes when available.
- Jinwoo offered to take over draft filling if handling both AI features becomes too much work. Zahra agreed to try the assigned scope first and report any workload concerns.
- Jinwoo clarified that AI chat improvement should come first, followed by draft filling if capacity allows.
- Jinwoo proposed completing an actual product registration and at least one real transaction during I4. Minsun acknowledged the proposal.
- Team members were invited to raise concerns or suggested changes in chat, with a meeting to be arranged if further discussion is needed.

### Decisions

- Use the proposed role allocation as the initial I4 plan.
- Prioritize AI chat improvement before draft filling.
- Review Zahra’s workload after initial progress; transfer draft filling to Jinwoo if needed.
- Target actual product registration and at least one real transaction during I4.

### Action Items

| Item | Owner |
| --- | --- |
| Coordinate I4 and prepare producer testing and the transaction test | Jinwoo |
| Prepare consumer testing | Minsun |
| Start with AI chat evaluation and improvement; report capacity for draft filling | Zahra |
| Support bug and UX fixes when available | Hyun |

---

## 2026-11-06 — Asynchronous iteration closeout

- **Contributors**: Minsun Kim, Jinwoo Jang, Zahra
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1536–1557 (header is row 1), messages dated 2026-11-06; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Collect the remaining demo, AI report and HE evidence.
- Reconcile the final I3 package.

### Discussion

- **Progress reported:** Minsun replaced the planned spoken closeout with group-chat coordination and took responsibility for assembling the deliverables. She requested AI support/product-registration demos and asked the members who observed the class session to document those observations; she would incorporate the official evaluator sheet. Jinwoo shared PR #470 for his AI report and draft explanation. Zahra shared demo PR #466 and reported her AI contribution merged. At 21:32 Minsun reported resolving conflicts, merging and checking the supplied material. These are dated contributor statements, separate from the later repository verification.
- **Next:** finish the remaining consumer work, add Minsun's AI evidence, reconcile the reports and schedule, and complete the final package/second-person review.
- **Blockers:** consumer repair work and final consolidation were still in progress in the closing development update. No I3 submission receipt or completed second-person review appears in the supplied export.

### Decisions

- Use asynchronous messages for the closeout and keep one packaging owner.
- Combine official peer feedback with clearly attributed direct observations.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Integrate Minsun's curated AI collaboration evidence | Minsun Kim | [#311](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/311) |
| Finalize documents, HE and schedule candidates | Minsun Kim / feature owners | [#312](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/312) |
| Arrange second-person review and retain the eTL receipt | Minsun Kim / teammate reviewer | [#313](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/313) |


---

## 2026-11-05 — CI policy and closeout coordination

- **Contributors**: Hyun Park, Jinwoo Jang
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1530–1535 (header is row 1), messages dated 2026-11-05; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Share CI/review workflow changes and prepare final I3 evidence.

### Discussion

- **Progress reported:** Hyun announced merge-queue use, required checks, per-issue task-record files and the location of the 4 November HE results. He reported reducing PR CI duration from about 21 to 7 minutes; that is a team status report, not a fresh benchmark in these minutes. Hyun asked the team to test through the Vercel default domains to avoid contaminating official-site analytics. Jinwoo confirmed the next-day I3 deadline and planned to finish his AI report early.
- **Next:** use the revised workflow, complete the contributor evidence and review the final documents.
- **Blockers:** the merge queue was newly enabled and the team was asked to report operational problems. Reported HE repairs still require their own evidence rather than a blanket readiness claim.

### Decisions

- Use Merge when ready and the required CI checks.
- Keep issue-specific records under each folder's tasks directory.
- Use the designated Vercel test domains for browser checks.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Complete contributor AI collaboration evidence | Contributors | [#311](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/311) |
| Verify the final document/package dependencies | Minsun Kim / feature owners | [#312](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/312) |


---

## 2026-11-04 — Peer HE and evidence-driven improvement

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1514–1529 (header is row 1), messages dated 2026-11-04; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Prepare the TA demonstration and collect class-evaluation feedback.
- Use evidence to justify follow-up changes.

### Discussion

- **Progress reported:** Minsun shared the TA meeting materials and requested demonstrations of AI customer support and AI product registration; Jinwoo proposed showing the flows live. Hyun reported addressing feedback. Jinwoo relayed TA feedback that usability changes need supporting interviews/A/B evidence where appropriate, and AI changes need comparable before/after measurements across several dimensions.
- **Next:** consolidate the actual evaluator sheets, separate observations from proposed fixes, and measure the effects of changes under comparable conditions.
- **Blockers:** screenshots/files mentioned in chat are not available as complete evaluation evidence within this CSV. The peer sheet and committed evaluation records provide the detailed findings.

### Decisions

- Do not justify an improvement only by saying it appears preferable.
- Use measured failure recovery and comparable metrics for AI changes, retaining the limitations of the method.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Consolidate peer findings and remediation decisions | Minsun Kim / feature owners | [#305](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/305) |
| Summarize methods, findings and limits in Testing Documentation | Minsun Kim | [#310](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/310) |


---

## 2026-11-03 — HE readiness review and human–agent responsibilities

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park, Zahra
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1480–1513 (header is row 1), messages dated 2026-11-03; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Review evaluator access, sample data and devices before the HE deadline.
- Respond to feedback on evaluation evidence and human responsibility.

### Discussion

- **Progress reported:** the team selected a 22:00 remote review and agreed to submit web evaluator links with prepared producer data; Hyun also shared an internal Android release. Hyun reported manually trying consumer/producer login, browsing, orders and chat, while noting remaining wording/state/keyboard problems. Jinwoo shared the HE package and deterministic draft-scoring method, including its semantic/fluency limitations. Minsun announced the revised HE package and intention to submit at 23:59:36; the CSV does not contain an independently verified eTL receipt.
- **Next:** repair the remaining reported issues, strengthen per-role evaluation plans, and make the human/agent split explicit in the repository and reports.
- **Blockers:** setup problems and some UI defects remained under repair. Positive walkthrough feedback is not a pass for every matrix case or live payment.

### Decisions

- Keep a human accountable for scope, design, understanding the diff, review and release decisions; agents may investigate, draft, implement and report tests.
- Apply stronger human review to high-risk data/authentication/migration/AI changes.
- Distinguish deterministic scoring, semantic review, actual provider calls and demonstrations when reporting AI quality.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Publish the responsibility/risk-review policy | Zahra / team | Repository review-policy workstream |
| Reconcile per-role user-story evaluation plans | Minsun Kim / feature owners | I3 evaluation workstreams |
| Repair and verify remaining HE readiness issues | Feature owners | HE follow-up register |


---

## 2026-11-02 — Class heuristic-evaluation preparation

- **Contributors**: Jinwoo Jang, Minsun Kim, Zahra
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1474–1479 (header is row 1), messages dated 2026-11-02; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Prepare the class HE environment and pre-submission review.

### Discussion

- **Progress reported:** Jinwoo relayed the class announcement for HE on 4 November and the 3 November 23:59 environment-submission deadline. Required preparation included installable APKs or an acceptable deployed URL, test accounts/data, two laptops, device readiness and server connectivity. Minsun proposed a remote preparation meeting; Jinwoo and Zahra indicated evening availability.
- **Next:** prepare the environment before the meeting and use the meeting for readiness review.
- **Blockers:** preparation and meeting time were not yet confirmed complete in these messages. A forwarded requirement is not a completed environment check.

### Decisions

- Prepare a reproducible evaluator environment rather than relying on personal accounts or an unprepared live demonstration.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Prepare test data/accounts and access instructions | Feature owners | HE environment workstream |
| Confirm the readiness-review meeting and submission plan | Minsun Kim | [#309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309) |


---

## 2026-10-31 — Ownership corrections and repair sequencing

- **Contributors**: Jinwoo Jang, Minsun Kim
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1456–1473 (header is row 1), messages dated 2026-10-31; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Clarify whether to repair reported defects immediately.
- Correct the task-owner assignments.

### Discussion

- **Progress reported:** Jinwoo asked whether to wait for a complete test round or repair incoming findings; Minsun supported making feasible repairs as findings arrived. Jinwoo identified consumer tasks assigned to him and a swap between AI support and product drafting. Minsun reported correcting the first assignment set; Jinwoo corrected the remaining producer/AI split and Minsun acknowledged it.
- **Next:** check the complete owner list against role boundaries before further publication and keep verification tied to each repair.
- **Blockers:** incorrect ownership initially obscured responsibility. These were corrected assignments in the team's coordination record, not evidence that every dependent task was already complete.

### Decisions

- Consumer work stays with Hyun/Minsun; product/source drafting with Jinwoo; AI support and manager work with Zahra, subject to the actual Linear owner record.
- Recheck assignments after any bulk task update.
- Continue feasible repairs as feedback arrives.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Verify the full owner list after reassignment | Minsun Kim / feature owners | [#300](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/300) |
| Implement prioritized repairs and rerun affected checks | Feature owners | I3 remediation workstreams |


---

## 2026-10-30 — Administrator access recovery update

- **Contributors**: Hyun Park
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1455 (header is row 1), messages dated 2026-10-30; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Restore administrator access after expiry.

### Discussion

- **Progress reported:** Hyun attributed the access problem to a seven-day expiry and reported redeploying a renewed administrator credential.
- **Next:** the affected user should confirm access through the normal login flow.
- **Blockers:** no follow-up access confirmation appears in this day's single message. This is an asynchronous update, not a recorded standup meeting.

### Decisions

- Record the reported recovery while keeping a successful user login separate from the deployment statement.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Confirm normal administrator login works | Affected feature owner / Hyun Park | Administrator access workstream |


---

## 2026-10-29 — Scope publication and test-access follow-up

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1446–1454 (header is row 1), messages dated 2026-10-29; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Publish the I3 sequence and clarify evaluation dates.
- Resolve administrator access needed for ongoing work.

### Discussion

- **Progress reported:** Minsun consolidated feedback and announced that the I3 tasks were uploaded to Linear. The announced sequence covered scope/setup, functional and AI evaluation, independent HE, prioritized repairs, and final documentation/demo/submission. The team recognized that the class HE session was scheduled for 4 November. Jinwoo reported merging consumer/producer support access through the Farmclub chat channel and raised an administrator-access expiry error.
- **Next:** check the access problem and prepare for the class evaluation date.
- **Blockers:** administrator access needed investigation; no fix is inferred from the initial acknowledgement.

### Decisions

- Use Linear as the task register for the announced sequence.
- Account for the 4 November class HE session in the preparation plan.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Investigate administrator access expiry | Hyun Park | Administrator access workstream |
| Track owner/dependency/date changes in Linear | Minsun Kim | [#309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309) |


---

## 2026-10-28 — Iteration 3 kickoff and evaluation planning

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park, Zahra
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1414–1445 (header is row 1), messages dated 2026-10-28; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Agree the I3 planning and evaluation direction.
- Collect feedback before publishing the Linear task plan.

### Discussion

- **Progress reported:** the team confirmed an 18:30 remote kickoff. Minsun shared an I3 kickoff document and the iteration brief: define success criteria, test key journeys systematically, and use numerical evidence where appropriate, especially for AI components. Minsun invited edits/feedback after the meeting; Jinwoo later reported no major changes to propose.
- **Next:** consolidate the feedback and publish the task list and owner assignments in Linear.
- **Blockers:** this CSV is a coordination record, not the full spoken meeting transcript. The linked planning document describes proposed journeys and criteria; this entry does not claim all proposals were experimentally achieved.

### Decisions

- Use explicit success criteria and recorded evidence for I3 evaluation.
- Make planning feedback visible before publishing the task register.
- Keep demonstrations separate from evidence of functional or AI quality.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Consolidate the task plan and publish it in Linear | Minsun Kim | [#300](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/300) |
| Prepare measurable journey criteria and reproducible setup | Feature owners / Minsun Kim | I3 test matrix and environment workstreams |


---

## 2026-10-27 — Kickoff date confirmation

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1407–1413 (header is row 1), messages dated 2026-10-27; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Resolve the kickoff date after the scheduling change.

### Discussion

- **Progress reported:** Minsun clarified that the meeting would be the following day, Wednesday, and Hyun acknowledged the correction.
- **Next:** settle the time and connection details on 28 October.
- **Blockers:** no development blocker was reported in these scheduling messages. No substantive meeting or feature completion is inferred.

### Decisions

- Use the corrected Wednesday date for the kickoff.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Circulate the confirmed kickoff time and agenda | Minsun Kim | [#300](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/300) |


---

## 2026-10-26 — Iteration 3 kickoff scheduling

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park, Zahra
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1394–1406 (header is row 1), messages dated 2026-10-26; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Find a time for the I3 kickoff.

### Discussion

- **Progress reported:** the team discussed an evening kickoff and initially considered the next evening. A later availability correction led to a proposal for Wednesday after class.
- **Next:** confirm the revised time and circulate the planning material.
- **Blockers:** conflicting availability. This entry records scheduling only; the export does not establish that a kickoff took place on this date.

### Decisions

- Reconfirm the meeting time after the availability change; do not treat an earlier proposed slot as a completed meeting.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Confirm the revised kickoff time | Minsun Kim / team | [#300](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/300) |


---

## 2026-10-23 — Iteration 2 submission and carryover handoff

- **Contributors**: Minsun Kim, Jinwoo Jang, Hyun Park, Zahra
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1365–1393 (header is row 1), messages dated 2026-10-23; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Collect each contributor's testing and AI collaboration evidence.
- Confirm the I2 package and carry unfinished documentation evidence into I3.

### Discussion

- **Progress reported:** Jinwoo reported updating testing, Makefile commands and his AI report; Zahra reported merging her AI report/prompt log and opening a testing-document PR. Hyun reported backend-build recovery with some features still disabled, and placed demo video assets in GitHub Releases.
- **Next:** check the final document formats and actual effort entries in Linear before packaging. Minsun announced the final submission in the group at 23:48:54; this is a contemporaneous team report, not an independently inspected eTL receipt.
- **Blockers:** documentation was still arriving after the first requested cutoff. The exported chat does not establish the enabled state of every deployed feature.

### Decisions

- Keep large videos in Releases and reference them from the repository.
- Include late AI collaboration material in the I3 report rather than silently changing the already prepared I2 summary.
- Ask contributors to announce completion so the submission owner can reconcile the final snapshot.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Retain late AI collaboration evidence for I3 | Contributors / Minsun Kim | [#311](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/311) |
| Carry disabled or unverified functionality into the I3 scope review | Minsun Kim / feature owners | [#300](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/300) |


---

## 2026-10-22 — Security response and iteration handoff

- **Contributors**: Hyun Park, Jinwoo Jang, Minsun Kim
- **Record type**: Retrospective summary of development coordination in the supplied Kakao export; attendance and duration are not inferred.
- **Source**: CSV rows 1334–1364 (header is row 1), messages dated 2026-10-22; times retain the export's display. Personal conversation, credentials and private meeting links are excluded.
- **Related work**: [Daily log and schedule, #309](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/309)

### Agenda

- Contain an infrastructure-related credential risk and restore a controlled development environment.
- Prepare the I2 closeout meeting and I3 kickoff.

### Discussion

- **Progress reported:** Hyun temporarily paused services and reported rotating service credentials; Jinwoo helped obtain a replacement through the responsible person. The team noted that Railway builds were still blocked. Hyun reported adding administrator-page continuous deployment; Jinwoo reported merging producer onboarding.
- **Next:** finish the I2 submission review, add commonly used commands to the root Makefile, and schedule the I3 kickoff for a later day.
- **Blockers:** backend builds were unavailable at the time of the announcement. The export shows the closeout meeting starting after a delay, but does not contain a complete spoken transcript.

### Decisions

- Use the root Makefile as the common entry point for frequent development commands.
- Handle I2 finalization first; arrange I3 planning separately.

### Action Items

| Item | Owner | Issue |
| -- | -- | -- |
| Check that credential replacement and backend build recovery are complete | Hyun Park / relevant service owner | Infrastructure follow-up |
| Maintain common setup/test commands in the Makefile | Team | Makefile workstream |
| Arrange the next iteration kickoff | Minsun Kim | [#300](https://github.com/snuhcs-course/swpp-2026-project-team-06/issues/300) |


---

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

