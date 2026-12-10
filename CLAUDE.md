# PMC Management (formerly PMC Question Bank) — Project Context

The portal's visible name is **PMC Management — Pakistan Math Contest, a project of SundarSTEM** (renamed Dec 2026 from "Question Bank by SundarSTEM", since it now runs the whole contest, not just question authoring). Shown in the page title, sidebar brand and sign-in screen. The "Question Bank" tab keeps its name (it is still the question bank). Repo name, URLs, Firebase project id `pmc-qb` and `pmcqb-*` localStorage keys are unchanged on purpose.

Read this before making changes. It's written for Claude Code (or any AI assistant) picking up this project fresh, with no memory of the conversation that built it.

## What this project is

Sundar STEM School (Lahore, Pakistan) runs the **Pakistan Math Contest (PMC)** — a national-level talent-identification exam across four age bands:

| Contest | Age | Curriculum anchor |
|---|---|---|
| PMC-4 | 10 | Beast Academy Book 3 |
| PMC-5 | 11 | Beast Academy Book 4 |
| PMC-6 / PMC-7 | 12 / 13 | Beast Academy Book 5 |

This repo is a **web portal where teachers (question setters) collaboratively draft, tag, peer-review, and finalize PMC exam questions** before they're screenshotted and uploaded to Quilgo (an AI-proctored test delivery tool) for the live exam. After each test cycle, admins enter performance data (p-value, discrimination index) to flag weak or ambiguous questions for revision.

The portal's design follows an official school SOP ("Preparation, Review, Administration, and Publication of PMC Examination Papers") — see `SETUP.md` and the companion teacher guide (not in this repo; ask the project owner, Saffi, for `PMC_Question_Setter_Guide.md` if it's needed — it has the full pedagogical rationale: difficulty-ladder design, CPA/ZPD/Bloom's taxonomy guidance, the Beast Academy → PMC curriculum map, tagging taxonomy, and p-value/discrimination formulas).

## Architecture

- **Hosting**: static site on **GitHub Pages**, this repo (`saffiullahmalik/pmc_qb`), served from `main` branch, root folder. Live at `https://saffiullahmalik.github.io/pmc_qb/`.
- **Everything is one file**: `index.html` — vanilla JS (no build step, no framework, no bundler). Firebase SDK is loaded via ES module imports directly from `gstatic.com` CDN (`firebase-app.js`, `firebase-auth.js`, `firebase-firestore.js`, v10.13.0, pinned).
- **Backend**: Firebase project `pmc-qb` (Spark/free plan).
  - **Auth**: email + password (`signInWithEmailAndPassword`). There is no self sign-up — accounts are created only by an admin, from **Admin → Manage teachers**, which sets email/password/name and writes the `teachers/{email}` doc in one step. Account creation uses a throwaway secondary Firebase App instance (`initializeApp(config, "Secondary-"+timestamp)`) purely so `createUserWithEmailAndPassword` doesn't hijack the admin's own signed-in session — this is the standard client-only workaround for admin-provisioned users on a backend-less (Spark plan) project. A "Forgot password" flow (`sendPasswordResetEmail`) lets teachers reset their own password after that. Note: this was Google sign-in (`signInWithPopup`) until Sept 2026, when it was deliberately replaced with this admin-provisioned email/password model — if you see Google sign-in code again, something got reverted.
  - **Database**: Firestore, in production mode, access controlled entirely by `firestore.rules` (also in this repo — must be manually pasted into the Firebase console's Rules tab and Published; there's a GitHub Action, see below, that can do this automatically instead).

## Access control model (important — don't weaken this without discussion)

A signed-in user can read/write question data **only if** a document exists at `teachers/{their email, lowercase}` in Firestore, with one of these roles: `teacher` | `qb_lead` | `admin` | `external_reviewer` | `uploader` | `automation` | `student_reviewer` | `invigilator` | `contest_manager` | `response_reviewer`. Admins manage that collection — and the underlying login itself — from the app's own **Admin → Manage teachers** section (create/remove teachers, promote/demote), or by hand in the Firebase console as a fallback — there is no self-service approval flow either way, by design (an admin decides who gets in).

- `qb_lead` ("QB Lead" — was called "Head Teacher" until this rename) additionally unlocks setting a question's status to `finalized` — a plain `teacher` cannot finalize, and once finalized, further edits also require `qb_lead`/`admin` (enforced by `isQBLeadOrAdmin()` in `firestore.rules`, not just hidden client-side).
- `role: "admin"` additionally unlocks:
  - Entering post-test statistics (p-value / discrimination index)
  - Deleting questions
  - Deleting/updating others' comments
  - Managing workload `assignments` (the Assignment tab)
- `role: "external_reviewer"` (added Oct 2026) is a read-and-comment-only role for an outside reviewer who spot-checks questions — including **locked** ones — and leaves feedback for an admin to act on. They see the *same* Bank tab every teacher does -- full filters, search, and every question regardless of status (`renderBank()` branches on `isExternalReviewerUser` only to hide the "+ New Question" button, the "Only mine" filter, and each card's Edit/Locked button, not to replace the view) -- so they pick a question to review themselves, the same way a teacher picks one to read, rather than through a separate restricted screen. Every other nav tab is hidden for them client-side (an earlier version of this role had its own single "pick a random question" screen instead; that was replaced after feedback that reviewers need the normal filtered browsing experience, not a narrower one). In `renderDrawerBody()`, the Status section and Edit/Delete buttons are replaced with just a "Download as image…" button for this role, but the preview, peer-review section, and comment thread all render normally. Enforcement is server-side too, via a new `isContentTeacher()` function in `firestore.rules` (role in `["teacher","qb_lead","admin"]`) required for creating/editing questions and contests — `isTeacher()` (any of the four roles, including this one) still gates reads and comment-creation, since reading everything and commenting on anything (even locked) is exactly what this role is for. They're excluded from `pickReviewer()`'s balanced peer-review rotation and from the team comparison/leaderboard charts (`teacherComparisonData()`) — they don't author content or carry a quota. A comment from this role gets an "External Reviewer" badge in the thread (`reviewerBadge()` in `renderDrawerBody()`), and an admin viewing a **locked** question with such a comment sees an explicit callout prompting them to unlock it to act on the feedback.
- `role: "uploader"` (added Oct 2026) can only ever see the Upload tab — every other nav tab (including Bank) is hidden for them client-side, and `checkTeacherStatus()` forces `currentTab = "quilgo"` on sign-in since Bank, the app's normal default landing tab, isn't reachable for this role at all. Within Upload they can do everything the tab already offered any teacher — browse by category/day/slot, download a question's image, mark it uploaded/undo — no new UI was needed for that, since those actions were never `isAdminUser`-gated to begin with. Only "Mark this contest's upload complete" stays admin-only. Server-side, a new `isUploadOnlyChange()` in `firestore.rules`' `contests` match block allows any approved teacher (this role included) to update *just* `uploadStatus`/`quilgoComplete` on a contest, while creating a contest or changing any other field still requires `isContentTeacher()`. Excluded from `pickReviewer()` (allowlisted by role, not denylisted — see below) and from the team comparison/leaderboard charts, same reasoning as `external_reviewer`.
  - **Answer key for the Upload tab (Oct 2026)**: a real gap, not a polish item — since Bank (and the drawer, and the Print view's own Answer Key) are all hidden from this role, an uploader had NO way to see a question's correct answer anywhere in the app, despite needing it to set the right option in Quilgo itself when configuring the exam there. `renderQuilgoBody()` now shows the correct option letter directly on each row ("Correct answer: **B**") and in a collapsed "Answer key" grid at the top of the paper (all Q#→letter at a glance, same `.answer-key-grid` CSS the Print view's own Answer Key uses) — safe to show here since this screen is only ever seen by approved staff, never students; the exam-safety rule (`revealAnswer` defaulting `false`) is specifically about what gets baked into a *downloaded image*, which this doesn't touch. A separate "Mark answer set" button (next to "Mark uploaded", only shown once a question IS marked uploaded) writes `uploadStatus.{qid}.answerMarked`/`answerMarkedBy`/`answerMarkedByName`/`answerMarkedAt` — tracking that the uploader has done the SECOND distinct step (setting the answer in Quilgo), not just the first (putting the image up).
  - **Download filenames (Oct 2026)**: `downloadQuestionImage()`'s filename used to be derived from the question's own title (meaningless for knowing where a file goes once it's sitting in a Downloads folder among dozens of others). `paperFilenameBase(contest, qNum)` builds `"<contest name> Day<N> Slot<N> Q<NN>"` (sanitized) instead, threaded through as an optional `filenameBase` on `openDownloadOptionsPopup()`/`downloadQuestionImage()` — only the Upload tab's download button passes it; the drawer's own "Download as image" button (not tied to any one paper) is untouched and keeps the old title-based name.
  - **Upload progress dashboard (Oct 2026, real request)**: a new "Upload progress" section at the top of the Upload tab, above the category/day/slot picker — three stat tiles (total questions across every contest / uploaded / left to upload) plus a per-PMC-category table with an uploaded/left/total/percent-complete progress bar per row. `uploadProgressStats()` computes this by summing, across every `contests` doc, the same resolved question count and `contestPendingCount(c)` the per-paper "Pending upload (N)" header already uses — so this dashboard can never disagree with what a single paper's own screen shows, the same correctness guarantee the Contests tab's "Question usage" counter was built with. Deliberately GLOBAL, not scoped to "my assigned papers" — the Upload tab itself has no per-person assignment restriction built in (who uploads which paper is coordinated outside the portal, e.g. by WhatsApp), so a global progress view is what's actually meaningful here. Gated behind `dataReady.contests` (shows `loadingState()` until the subscription's first snapshot lands), same pattern as the Contests tab counter. `animateProgressBars()` is called at the very end of `renderQuilgo()` (after `renderQuilgoBody()`, not before) so it picks up these new bars alongside anything else on the page that might need it.
    Immediately widened to paper-level granularity (same day, real follow-up request: "need every category with day and slot progress") — a collapsed `<details class="records-details">` ("Progress by paper — every category, day & slot (N)") right below the per-category table, listing EVERY `contests` doc that has `contestLevel`/`day`/`slot` set (the same `withMeta` filter `renderQuilgo()`'s own cascading picker already uses, so the "Unspecified" bucket is excluded here too — those papers have no day/slot to show meaningfully), sorted by category then day then slot. Each row shows the same uploaded/left/total/percent-complete columns as the category table, plus an **"Open"** button (`data-goto-paper="<level>|<day>|<slot>"`) that jumps straight to that exact paper by setting `quilgoLevel`/`quilgoDay`/`quilgoSlot` and re-rendering — a faster path than manually re-selecting all three dropdowns one at a time for someone scanning the progress list and wanting to jump straight to whichever paper still has the most left.
  - **Real bug, fixed Oct 2026 ("it was decided he will see only upload tab why he is able to create question")**: the ONLY thing keeping an uploader confined to the Upload tab was that every other nav button is `hidden` — `switchTab()`/`renderTab()` never actually checked the role themselves, and `renderBank()` only ever checked `isExternalReviewerUser` to hide "+ New Question", never `isUploaderUser` (unlike the external-reviewer branch, which got that check from day one). So if `currentTab` ever became `"bank"` by any means OTHER than clicking the (hidden) nav button — a session that was already open on Bank when an admin demoted someone to uploader and never refreshed, or any future code path that calls `switchTab()` directly — an uploader landed on the real, fully unrestricted question editor. The actual Firestore WRITE was never at risk (`isContentTeacher()` in `firestore.rules` already excludes `"uploader"`, so a save would still be rejected server-side), but reaching the editor UI at all — then hitting a confusing permission error on save, or just being able to see it exists — is exactly the gap reported. Fixed with `enforceTabForRole()`, called at the top of `renderTab()` on EVERY render (not just at sign-in): forces `currentTab` back to `"quilgo"` for an uploader, `"reviewstudents"` for a dedicated `student_reviewer`, or `"bank"` for an external reviewer, whenever it's drifted to anything else — a defense-in-depth backstop underneath the existing nav-button hiding, not a replacement for it. `renderBank()` also now checks `isUploaderUser` alongside `isExternalReviewerUser` to hide "+ New Question", as a second independent layer in case `renderBank()` is ever reached some other way.
  - **A SECOND, more severe real bug in the same area, found and fixed immediately after the one above ("i have open iqra mustaq uploader account all options are visible there")**: `checkTeacherStatus()`'s three "restrict to exactly one tab" blocks (external reviewer -> Bank only, uploader -> Upload only, dedicated student_reviewer -> Review Students only) used to run unconditionally, one after another, each doing `tab.hidden = isThisRole` for its OWN list of tabs -- including when `isThisRole` was `false`. Since tabs like `"postproc"`/`"reviewstudents"` appear in more than one of these lists, whichever block ran LAST would set `hidden = false` on every tab in ITS list whenever the signed-in user didn't actually hold THAT role -- silently un-hiding an EARLIER block's correct restriction. Confirmed by direct report + screenshot: an uploader (role verified correct in Manage Teachers, fresh incognito session, confirmed byte-identical against the live-served `index.html` via direct `curl` -- this was never a stale-deploy or stale-data issue) saw every tab except Admin and Review Students, because the student-reviewer-only block runs last and its own tab list doesn't include `"reviewstudents"` -- so it unhid everything else right after the uploader block had correctly hidden it, while `"reviewstudents"` alone survived (untouched by that last block) as the one tab that stayed correctly hidden. The exact same bug would equally have exposed every tab to an **external reviewer** -- it was never account-specific. Root-caused by stepping through exactly which lines COULD vs. could NOT throw between the three blocks (nothing between them can throw, so a partial-execution theory was ruled out directly) and finding that all three blocks DO run to completion every time, with the last one simply overwriting the others' decisions for any shared tab. Fixed by wrapping each of the three blocks in `if(isThisRole){ ... }` -- since these three roles are mutually exclusive (one `role` string per teacher doc), at most one of these three blocks ever executes per sign-in, so none of them can be undone by either of the other two. The tabs each block hides are now set to `true` unconditionally inside its own `if`, rather than to the role flag's value, since the block only runs at all when that flag is already true. Verified with a plain Node simulation across all five role shapes (teacher/admin/uploader/external_reviewer/student_reviewer) confirming each produces exactly its intended visible-tab set, including the previously-broken ordering case.
- `role: "automation"` (added Oct 2026) is for non-human service accounts — e.g. `backupFirestoreToDrive.gs`'s dedicated login — that need to read (and, if ever useful, write) exactly like a `teacher` but shouldn't clutter anything that lists "who's actually producing." No client-side UI hides any nav tab for this role (it behaves exactly like a plain `teacher` if anyone ever does sign in with it through the website, which it isn't meant to) — the whole point is server-side-equivalent authority (`isContentTeacher()` in `firestore.rules` includes it alongside `teacher`/`qb_lead`/`admin`) with client-side exclusion from `teacherComparisonData()`/`teamAverageToday()` (now an allowlist, see the data-model section below) and the Assignment tab's Kanban board (filtered out before building columns — nobody should be able to drag a chapter onto a service account). It still appears normally in Admin → Manage teachers.
- `role: "student_reviewer"` (added Oct 2026) is for someone who reviews student exam submissions for integrity **only** — no authoring access. Full details, including how this interacts with the separate `isStudentReviewer` boolean, are in the next bullet.
- Reviewing students (integrity review of exam submissions, NOT peer review of questions) has **two separate on-ramps**, for two different people:
  - `isStudentReviewer: true` (added Oct 2026, part of the post-processing pipeline) is a boolean on any teacher doc, independent of whatever `role` they already have, so one person can be e.g. `role:"teacher"` AND a student reviewer at the same time ("one person, two jobs" — deliberately not a `roles[]` rework, see the data-model section's `teachers/{email}` entry for why). Toggled via a checkbox in Admin → Manage teachers. Keeps every tab their real role already gave them, PLUS "Review Students".
  - `role: "student_reviewer"` (added Oct 2026) is a 7th, dedicated role value for someone who reviews students **only** — no authoring duties, no Bank access at all. Picked from the same role dropdown as any other role (Admin → Manage teachers → Create account, or the existing account's role selector). `isContentTeacher()` in `firestore.rules` does NOT include this role, so they can never create/edit questions or contests server-side, not just client-side.
  - Both land on the exact same client global, `isStudentReviewerUser` (`true` if EITHER condition holds) and the exact same `isStudentReviewer()` function in `firestore.rules` (`true` if EITHER condition holds) — server-side, its holder can update ONLY the review-outcome fields (`integrityFlags`/`meritStatus`/`reviewStatus`) on an `examSubmissions` doc, regardless of which on-ramp granted it.
  - A separate client global, `isStudentReviewerOnlyUser` (`true` only for `role==="student_reviewer"`, never for the boolean-flag case), is what actually restricts the nav — same "one tab, no exceptions" treatment `isUploaderUser` already gets for Upload: every OTHER tab hidden, `currentTab` forced to `"reviewstudents"` on sign-in, and the gamify bar (authoring-focused — streak, daily target, team comparison) hidden too, since none of it applies to someone who never authors a question. A plain teacher who ticked the `isStudentReviewer` checkbox is NOT affected by any of this — `isStudentReviewerOnlyUser` stays `false` for them, so they keep full teacher access plus the one extra tab.
  - Excluded, by the same role-string check in both places, from: `pickReviewer()`'s peer-review rotation and `teacherComparisonData()`'s leaderboard (both already allowlist `role in ["teacher","qb_lead"]`/admin-with-activity, so `student_reviewer` is excluded by omission, no code change needed there) and the Assignment tab's Kanban board (`allTeachers.filter(t=>t.role!=="automation" && t.role!=="student_reviewer")` — explicit exclusion needed here since that filter is a denylist, not an allowlist).
  - `.pill.role-student_reviewer` (red) in the CSS token set, `ROLE_LABEL.student_reviewer = "Student Reviewer"`, and an option in both the "Create account" role select and the per-row role-change select in Admin → Manage teachers — all driven off the one `ROLE_LABEL` map, so adding the entry there was the only change those two selects needed.

All of this is enforced in `firestore.rules`, not in client-side JS — the client UI hides admin controls from non-admins, but the real enforcement is server-side. Emails are lowercased on both sides (client lookup and rules) specifically because Firestore document IDs are case-sensitive and admins type them by hand — this was a real bug caught during setup and fixed.

Note: **"Remove" in Manage Teachers only deletes the `teachers/{email}` doc** (revokes app access) — it does not delete the underlying Firebase Auth login, since that requires the Admin SDK (a backend), which this Spark-plan/no-backend project deliberately doesn't have. A removed person's login still technically exists and they can still sign in, but they'll land on the "access pending" screen with no data access, same as before this feature existed. Full account deletion, if ever needed, is a manual step in Firebase console → Authentication → Users.

## Data model (Firestore)

```
questions/{questionId}
  titleEn, promptEn, promptUr,
  options: [{id, text, image}]   -- image is a compressed data-URL string or null
  correctOptionId,                -- id of the option in `options` that's correct
  graphicImage (data-URL or null), graphicImageWidth (px, teacher-adjustable), graphicNote (free text),
  commonEquation (free text, raw LaTeX with no $ delimiters -- auto-wrapped
  -- in $$...$$ at render time), shown once below both English and Urdu,
  -- the same "shared, not per-language" slot the figure already occupies.
  -- Rendered in the editor's live preview, the drawer/download's shared
  -- questionPreviewHtml(), and the Contests print view, all three now via
  -- the shared commonEquationHtml() helper (see below).
  fontSizeEn/fontSizeUr (px, default 15/14 -- Ur default lowered from 17 Oct
  -- 2026, Nastaliq script reads visually larger than Latin at the same
  -- px size; sliders now range 9-36px/9-40px, widened from 11-28/12-32),
  -- lineHeightEn/lineHeightUr (default 1.5/1.5, sliders now 1.0-3.0,
  -- widened from 1.1-2.2) -- set via the editor's live-preview +/-
  -- controls (previewEnSize/previewUrSize/previewEnLineHeight/
  -- previewUrLineHeight in openForm()) -- each +/- pair now sits next to
  -- a numeric <select> dropdown (Oct 2026, real request) spanning the
  -- same range in the same step (rangeOptions(min,max,step,current,labelFn),
  -- a small shared helper) for jumping straight to an exact value instead
  -- of clicking +/- repeatedly. Since renderLivePreview() only rebuilds
  -- the #live-preview pane and never this control bar, each +/- handler
  -- also pushes its new value into the matching <select>'s `.value`
  -- directly so the dropdown never drifts out of sync with the stepper;
  -- the dropdown's own "change" listener is the reverse path. Line-height
  -- option labels are the step's own fixed-decimal string ("2.0", not the
  -- bare number "2" number-to-string coercion would produce) so the list
  -- reads as one consistent decimal column, not "2, 2.1, 2.2, ...".
  -- Fixed Oct 2026: these were only ever applied inside the editor's own
  -- live preview and never actually saved, so the chosen size/line-height
  -- never showed up in View, the downloaded image, or the print view --
  -- now persisted here and read with the same defaults by all three.
  fontFamilyEn/fontFamilyUr (CSS font stack string, default FONT_LIBRARY.en[0]/
  -- .ur[0] = Public Sans/Noto Nastaliq), textAlignEn/textAlignUr (left|center|
  -- right, default "left"/"right") -- Oct 2026, same pattern as fontSize/
  -- lineHeight above: a whole-box setting (not an inline wrapSelection()
  -- token like bold/italic/underline/color, since switching typeface
  -- mid-sentence doesn't make sense the way bold does), picked via a
  -- <select> + L/C/R buttons next to the existing live-preview steppers,
  -- read with the same ||default fallback at all three render sites.
  -- FONT_LIBRARY (top-level const) is the curated list each <select> offers;
  -- adding a font means adding one entry there (plus a Google Fonts @import
  -- for a non-web-safe face) -- nothing else needs to change.
  solutionEn (free text, feeds the print engine's Solution Manual -- REQUIRED,
  -- enforced client-side in openForm()'s save validation as of Sept 2026),
  solutionImage (data-URL or null, Oct 2026) -- optional image attached to
  -- the solution (e.g. a worked diagram), compressed client-side the same
  -- way graphicImage/option images are (fileToCompressedDataUrl()) and
  -- counted in the editor's total-image-size budget check alongside them.
  -- Deliberately separate from graphicImage (the question's own figure):
  -- this one only ever renders next to solutionEn -- the editor's live
  -- preview, the drawer's Solution section, openReviewForm()'s post-
  -- reveal step, and the Contests print view's Solution Manual -- and,
  -- like solutionEn's own text, only inside questionPreviewHtml()'s
  -- includeAnswer block, so it's never baked into the exam-facing "Final
  -- preview"/downloaded image unless a caller explicitly asks for the
  -- answer included (same exam-safety reasoning as the revealAnswer note
  -- below). No fixed width/position controls like the question figure
  -- has -- just upload/preview/remove, rendered at a fixed display width.
  level[] (subset of PMC-4/5/6/7), qType (aptitude|iq_puzzle|math_puzzle),
  difficulty (medium|hard|very_hard), unit (chapter code, e.g. "B3-C1"), subtopic,
  skills: [skillName, ...],   -- "skill tested" -- the transferable problem-
  -- solving technique (e.g. "Pattern Recognition", "Pigeonhole Principle"),
  -- distinct from unit/subtopic (content topic). Available list = a
  -- hardcoded DEFAULT_SKILLS seed (researched against how AMC 8/MATHCOUNTS
  -- categorize problems for this age band) unioned with every skill
  -- already used across questions (allSkills() in index.html) -- any
  -- teacher can add a new one from the editor, no admin step, no separate
  -- Firestore collection. Editor UI (Oct 2026): switched from a flat wall
  -- of click-to-toggle chips over every skill in the system to a
  -- dropdown-to-add pattern -- the chip row now shows only what's already
  -- selected on this question (each removable via its own ×), and the
  -- <select> only lists skills not yet selected (populateSkillSelect() in
  -- openForm(), called after every add/remove) -- the flat wall stopped
  -- being readable once the skill list grew past the DEFAULT_SKILLS seed.
  -- The free-text "type a new skill" input is unchanged.
  usedIn: [contest name, ...],   -- NOTE: `uploadedToQuilgo` (bool) is deprecated/removed
  -- from the UI — Quilgo upload status now lives on contests/{id}.uploadStatus
  -- instead (see below), since "uploaded" only makes sense per contest paper.
  -- Old docs may still carry a stray uploadedToQuilgo field; it's just ignored.
  usageHistory: [{contestId, contestName, sessionId, sessionName, pmcType,
    day, slot, overlapMode, usedAt}, ...]   -- Oct 2026, written by the
  -- automatic session builder's commitSessionBuild() (see the
  -- contestSessions entry below) ALONGSIDE usedIn, never replacing it --
  -- every existing usedIn-reading call site (the "Used in: X" pills on
  -- cards/drawer, the manual contest picker's hide-already-used/already-
  -- used-in warning, contest delete/rename cleanup) is untouched.
  -- usageHistory is the richer, structured answer to "how many times, and
  -- where" -- usageHistoryTitle(q, contestName) in index.html looks up
  -- the matching entry and renders it as that pill's hover tooltip
  -- (day/slot/session/overlap-mode/date), so the existing pills got
  -- richer without a UI redesign. A manually-created contest (no session)
  -- never writes usageHistory, only usedIn -- exactly as before.
  likes: [teacherEmail, ...],   -- a lightweight ♥ toggle, separate from the
  -- 5-star rating below; arrayUnion/arrayRemove, allowed even on a locked
  -- question (see isMetadataOnlyChange() in firestore.rules).
  peerReview: { reviewerEmail, reviewerName, assignedAt, submittedAt,
    reviewerOptionId, reviewerNote, reviewTimeMinutes, outcome,
    issueFlag, issueNote } | null,
    -- added Oct 2026. Auto-assigned (pickReviewer() -- random among
    -- whoever has the fewest reviews EVER ASSIGNED to them lifetime, any
    -- outcome, i.e. balanced load, not round-robin) the moment status is
    -- set to "in_review" and no peerReview exists yet. Fixed Oct 2026
    -- after a real report of one teacher ending up with noticeably more
    -- reviews than everyone else: this used to count only
    -- outcome==="pending" as load, which balances CURRENT QUEUE DEPTH,
    -- not lifetime total -- a reviewer who cleared their queue quickly
    -- cycled straight back to load 0 and kept getting picked again, so a
    -- fast responder racked up far more TOTAL reviews over time than a
    -- slow one (whose growing pending backlog perversely protected them
    -- from further assignment). Now counts every review ever assigned
    -- regardless of current outcome, computed fresh from live `questions`
    -- state on every call (not a persisted counter), so taking a review
    -- away from someone (admin's "Take back" in Pending reviews) lowers
    -- their load back down immediately. Candidates are allowlisted by role (teacher or
    -- qb_lead only -- never admin/external_reviewer/uploader, and any
    -- future role is excluded by default instead of needing to be added to
    -- a denylist), AND must already have an assigned chapter quota
    -- somewhere (assignments.quotas) -- by request, someone with no
    -- assignment at all isn't part of this rotation.
    -- Fairness CAP (Oct 2026, on top of the balancing fix above): nobody
    -- should be asked to review more than the team's average authoring
    -- load, per explicit request -- reviewCapFor() in index.html divides
    -- the total quota every eligible candidate collectively carries
    -- (teacherQuotaTargets(), the same sum teacherComparisonData() uses)
    -- by how many candidates there are (e.g. 4 teachers x 180 quota each =
    -- 720 total / 4 = a 180 cap for each). pickReviewer() filters to
    -- candidates still under that cap before picking least-loaded among
    -- THEM; if literally everyone eligible is already at/past it (small
    -- team, or genuinely overloaded), it falls back to the full candidate
    -- pool rather than leaving a question unassignable forever. Recomputed
    -- live from assignments.quotas on every call -- no migration step if
    -- quotas change. The cap only ever stops FUTURE assignment from
    -- building up further; it never strips already-assigned reviews from
    -- anyone by itself -- see "Review workload" in the data-model section
    -- below for the admin tool that corrects an EXISTING backlog. outcome is "pending" until the reviewer
    -- submits (openReviewForm()), then "agree" or "disagree" depending on
    -- which REVIEW_FLAGS entry they pick (see below) -- also auto-posts an
    -- explanatory comment when the outcome is "disagree". allowedStatusOptions() removes "finalized"
    -- from the status dropdown entirely -- not just a soft warning --
    -- until outcome is "agree", for every role including admin. Editing a
    -- "disagree" question resets peerReview to "pending" for the *same*
    -- reviewer (continuity) rather than picking someone new. No rules
    -- change needed for any of this -- the existing question-update rule
    -- already lets any teacher write to a non-finalized question
    -- regardless of authorship, which is exactly what a reviewer updating
    -- someone else's question needs.
    -- isReReview: true (Oct 2026) marks ONLY this specific reset -- never
    -- a brand-new assignment -- root-caused after a real report of a
    -- reviewer's "Done" count dropping overnight (180 -> 178, no data
    -- actually lost): myReviewStats() counts questions whose CURRENT
    -- peerReview.submittedAt is set, and this reset deliberately nulls
    -- that back out so the SAME reviewer looks at the author's fix again
    -- -- correct, but with nothing visible explaining why a "completed"
    -- review reappeared as "to do" and the completed count fell.
    -- openMyReviewsPanel()'s "To review" list and openReviewForm()'s
    -- header both now show an explicit "Re-review" badge/callout when
    -- this flag is set, with copy that says plainly nothing was lost --
    -- it's just waiting on a second look. Carried through unchanged when
    -- the reviewer resubmits (the submit handler spreads
    -- {...q.peerReview, ...} rather than calling freshPeerReview() again),
    -- so it survives as a harmless marker on the completed record too.
    -- Review flow (Oct 2026 rewrite): openReviewForm() is now two steps,
    -- not one blind submit. Step 1 is unchanged in spirit (pick your own
    -- answer blind, optional working/solution text, optional time) but now
    -- also shows the question's full context up top -- level/type/
    -- difficulty/skills tags plus author name, createdAt/updatedAt, and
    -- chapter/subtopic -- so the reviewer knows what the question is
    -- actually for before solving it (previously only the bare prompt
    -- showed, via questionPreviewHtml(q,{includeOptions:false})). "Your
    -- working/solution" and "Time taken" are explicitly labeled optional
    -- and were never actually required client-side either, so this is a
    -- labeling fix, not a validation change. Clicking "Continue" reveals
    -- step 2: the marked answer + author's solutionEn side by side with
    -- what the reviewer answered, THEN a REVIEW_FLAGS radio pick (top-level
    -- const in index.html) -- "✅ OK — reviewed, ready to lock" (outcome
    -- "agree") or one of four specific issue flags ("Ambiguous wording",
    -- "Wrong answer marked", "Multiple solutions possible", "Other issue"
    -- -- all outcome "disagree") plus an optional note. The outcome is now
    -- the reviewer's own informed call made AFTER seeing the solution, not
    -- an auto-computed match between reviewerOptionId and correctOptionId
    -- (a reviewer can still get their own blind answer "wrong" yet
    -- correctly judge the question itself is fine, or vice versa).
    -- issueFlag stores which REVIEW_FLAGS.v was picked (null until
    -- submitted); issueNote is the reviewer's free-text note. The
    -- auto-posted comment on a "disagree" now reads "Review — <short
    -- label>: <note>" instead of the old hardcoded "I solved this as X but
    -- the marked answer is Y" text -- REVIEW_FLAGS.short is the no-emoji
    -- label used there and in the drawer's peer-review summary card.
    -- outcome stays binary agree/disagree under the hood specifically so
    -- every existing lock-gating/progress-counting call site (countByStatus,
    -- allowedStatusOptions, the status-track's lock button, teacherComparisonData,
    -- the donut on the Bank tab rail) needed zero changes.
    -- Admin -> Admin & Analytics -> "Pending reviews" (added Oct 2026)
    -- lists every question with peerReview.outcome==="pending" across the
    -- whole bank in one table (not one-at-a-time from inside each
    -- question), with a per-row dropdown (eligibleReviewerCandidates()) to
    -- reassign to a specific person, or a "Take back" button that sets
    -- peerReview to null entirely -- the question sits unassigned (status
    -- stays "in_review") until an admin reassigns it from here, or anyone
    -- re-clicks the drawer's "In Review" status button, which re-triggers
    -- pickReviewer() the same way it does for a question that's never had
    -- a reviewer at all.
  status (draft|in_review|finalized|uploaded),
  authorName, authorEmail, createdAt, updatedAt,
  editHistory: [{ts, by, note}, ...]

  -- legacy fields optionsEn[4]/correctIndex may still exist on questions
  -- created before the options rewrite; getQuestionOptions()/getCorrectOptionId()
  -- in index.html synthesize {id:"legacy-"+i, text, image:null} from them on
  -- read so old data keeps working without a migration script.

  questions/{id}/comments/{commentId}
    authorName, authorEmail, text, createdAt

  questions/{id}/ratings/{sanitizedRaterEmail}
    stars (1-5), ambiguous (bool), authorName, authorEmail, updatedAt

  questions/{id}/stats/post_test   (single doc)
    attempts, correct, topN, topCorrect, botN, botCorrect,
    pValue, discrimination, qualityLabel, qualityKey, enteredBy, updatedAt

contests/{contestId}
  name, headerText, durationMinutes, totalMarks,
  contestLevel (one of LEVELS), day (number), slot (number)
    -- added Sept 2026 so a contest represents one paper in the
    -- category × day × slot grid (e.g. PMC-4, Day 2, Slot 1), and the
    -- Upload tab (nav label "Upload" -- internally still named quilgo/Quilgo
    -- throughout the code and this doc, e.g. renderQuilgo(), data-tab="quilgo";
    -- only the user-visible text was de-branded in Oct 2026, not the
    -- identifiers) can find one paper via three cascading selects instead
    -- of a flat name search. Contests from before this change won't have
    -- these -- they surface under the "Unspecified" bucket, fixed via the
    -- Contests tab's Edit action (openContestForm(existing), which only
    -- edits these details, not questionIds -- re-picking questions on an
    -- existing paper is deliberately not supported, since a paper may
    -- already be partway through upload).
  questionIds: [id, ...]   -- order here is the paper's printed order (drag-and-drop set in the UI)
    -- The create-contest question picker (openContestForm's !isEdit branch)
    -- got a real filter/sort toolbar in Oct 2026 -- search text, chapter,
    -- difficulty, skill, author selects, a sort dropdown (chapter/difficulty/
    -- newest/author), and a "Hide already-used" checkbox (on by default) --
    -- plus "Select all filtered"/"Clear selection" buttons, because picking
    -- from thousands of locked questions by scrolling a single unfiltered
    -- list with 90-char-truncated prompts was unworkable at this project's
    -- real scale. Each row now shows the FULL question text (no truncation)
    -- plus unit/difficulty/author/skills tags, so a question can be
    -- evaluated without opening it. Filter state (pickerFilters) and the
    -- SORTERS map are scoped inside openContestForm(), reset fresh every
    -- time the modal opens. The chapter filter's options are rebuilt only
    -- on a category change (populateUnitFilterOptions()), not on every
    -- keystroke, since chapters are category-dependent and rebuilding the
    -- <select> on every filter change would blow away the chosen chapter.
    -- Picker eligibility (Oct 2026, explicitly discussed and confirmed with
    -- the project owner before changing -- see the "Access control model"
    -- warning above): openContestForm's `eligible` filter now also admits
    -- a "reviewed" question (status "in_review" AND peerReview.outcome
    -- "agree") alongside finalized/uploaded -- not just locked ones.
    -- Deliberately does NOT touch the Lock step itself: locking (QB Lead/
    -- Admin sign-off, isQBLeadOrAdmin() in firestore.rules) still works
    -- exactly as before, still the only way to stop a question's content
    -- from being edited further. This only widens which questions can be
    -- PICKED for a paper -- a peer-reviewed-and-agreed question no longer
    -- has to sit waiting on a separate lock click before it's contest-
    -- eligible. Each picker row now shows a status pill (via
    -- questionStatusInfo()) so an admin can tell "Locked" from "Reviewed
    -- OK" at a glance while choosing. Known tradeoff, not a bug: a
    -- "Reviewed OK" question added to a contest this way is NOT locked --
    -- its author (or anyone with isContentTeacher()) can still edit it
    -- afterward, unlike a genuinely locked one, since nothing about adding
    -- a question to a contest changes its `status`. If a paper needs to be
    -- frozen from further changes, lock each question first -- picking a
    -- "Reviewed OK" one doesn't do that automatically.
  uploadStatus: { [questionId]: {uploadedBy, uploadedByName, uploadedAt,
    answerMarked, answerMarkedBy, answerMarkedByName, answerMarkedAt} }
    -- Upload tracking lives HERE, not on the question doc, because
    -- "uploaded" only makes sense in the context of a specific contest paper.
    -- The Upload tab reads/writes this map keyed by question id.
    -- answerMarked* (Oct 2026) -- separate from uploadedBy/At -- tracks
    -- whether the uploader has ALSO set the correct option in Quilgo
    -- itself (a second, distinct step from putting the image up), via a
    -- "Mark answer set" button that only appears once a question is
    -- already marked uploaded. Written with dotted-path updateDoc()
    -- fields (e.g. `uploadStatus.${qid}.answerMarked`) under the SAME
    -- top-level `uploadStatus` key the existing isUploadOnlyChange() rule
    -- already allows any approved teacher to touch -- no rules change
    -- needed, affectedKeys() only sees the top-level key, not which
    -- nested fields within it changed. "Undo" clears the whole
    -- uploadStatus.{qid} entry (uploaded status AND answer-marked status
    -- together, deliberately not split into two separate undos) -- it
    -- means "start over on this question."
  createdBy, createdByName, createdAt
  sessionId (null for a manually-created paper) -- links back to the
  -- contestSessions doc that generated it, if any (see below). The paper
  -- itself is otherwise a completely ordinary `contests` doc -- same
  -- shape openContestForm()'s manual save already writes -- so Print,
  -- Upload, Edit (reorder/rename/retime), and Delete all work on a
  -- session-built paper exactly as they do on a hand-built one, no
  -- special-casing anywhere downstream of creation.

contestSessions/{sessionId}    -- Oct 2026, the automatic session builder
  (Contests tab -> "⚡ Build session automatically"). Owns a whole round --
  N days x M slots of `contests` papers -- built in one pass by randomly
  filling every paper from LOCKED-eligible questions (same eligibility
  rule openContestForm()'s manual picker already uses: finalized,
  uploaded, or in_review+peerReview.outcome==="agree") according to a
  fixed chapter/difficulty blueprint, instead of picking every paper by
  hand. Exists because building a full round by hand doesn't scale -- a
  real round is 4 PMC categories x 3 days x 2 slots x 30 questions = 720
  questions picked one at a time -- and there was no tracking of which
  questions had already been used where, or any way to know "we don't
  have enough locked questions yet to finish this round."
  name, pmcType (one of LEVELS), days, slotsPerDay, questionsPerPaper (default 30),
  overlapMode: "non_overlapping" | "overlapping",
  -- overlapMode is scoped to THIS session's own set of papers only --
  -- "non_overlapping" (the normal case) means no question repeats across
  -- any of this session's papers; "overlapping" allows it. Reusing a
  -- question from a DIFFERENT, earlier session/contest is always allowed
  -- either way -- that's not what overlapMode controls -- it's just
  -- recorded in the question's usageHistory (below) so there's a full
  -- record of where it's been used, overlapping round or not.
  chapterTotals: { [chapterCode]: number } | null,   -- admin-editable
  -- override (Oct 2026) of how many questions each chapter contributes
  -- ACROSS THE WHOLE SESSION -- null (the default) means every chapter
  -- gets the same even share (defaultPerChapterTotal() in index.html).
  -- Set from the "Build a session" form's per-category chapter-totals
  -- table -- each row's "Total" input, live-recomputing that row's own
  -- Medium/Hard/Very-Hard need via difficultyQuotas() as it changes. The
  -- sum of every chapter's total must exactly equal questionsPerPaper x
  -- (days x slotsPerDay) -- "Build now" is disabled per-category with an
  -- explicit "add/remove N question(s)" message until it balances, so
  -- reducing one chapter (e.g. dropping a topic) always has to be made up
  -- elsewhere rather than silently shrinking the paper. The mismatch
  -- check runs even when chapterTotals was never touched (a real gap
  -- fixed Oct 2026): excluding a chapter (below) can make the plain even
  -- split not divide evenly (e.g. 180 / 11 chapters), which needs the
  -- same visible warning a manual edit gets, not silent under-building.
  excludedChapters: [chapterCode, ...],   -- admin-ticked (Oct 2026) list
  -- of chapters to leave OUT of this session entirely -- every chapter is
  -- included by default (empty array); unticking one in the "Build a
  -- session" form's chapter table (a checkbox per row, now shown
  -- alongside every OTHER chapter at that PMC level, not just ones with a
  -- nonzero total) drops it from sessionChapters() everywhere -- the
  -- blueprint, the eligible-count preview, and the dry-run summary all
  -- agree on the same effective chapter list. Added after a real report
  -- of a PMC level's chapter list containing several duplicate custom
  -- entries (same curriculumExtra "chapter" `code`, e.g. several "IQ —
  -- Spatial reasoning" rows) with no way to exclude the extras from a
  -- build -- this is the workaround; the underlying duplicate curriculum
  -- entries are still worth cleaning up via Admin -> Curriculum, since
  -- rows sharing one `code` are the same logical chapter here (toggling
  -- one toggles all of them together, by design -- unit tagging on
  -- questions is keyed by code, not by which duplicate doc they came
  -- from).
  status: "pending" | "complete",   -- "complete" once every blueprint
  -- cell across every paper has a question placed; "pending" means at
  -- least one cell is still short (see shortfalls).
  shortfalls: [{day, slot, unit, difficulty}],   -- every still-empty cell
  -- as of the last build/rebuild -- shown in the session's results view
  -- and on its row in the Sessions list ("Pending — N slots short") so an
  -- admin can see exactly what's missing without re-deriving it.
  placements: { "<day>_<slot>": { "<chapterCode>": {medium, hard, very_hard} } },
  -- the AUTHORITATIVE record of what's filled -- each value is a
  -- questionId or null. contests.questionIds is always DERIVED from this
  -- (chapter order, then difficulty order within chapter), never written
  -- independently, which is what makes rebuilding safe: computeSessionBuild()
  -- skips any cell that already has a non-null questionId here, so
  -- clicking "Fill remaining slots" after more questions get locked only
  -- touches the still-empty cells, never disturbs what's already placed.
  contestIds: { "<day>_<slot>": contestId },
  createdAt, createdBy, lastBuiltAt, lastBuiltBy
  -- Selection logic (index.html): buildBlueprint(numPapers,
  -- questionsPerPaper, chapters, chapterTotals) returns fixedBlueprint6x12()
  -- -- the project owner's own hand-specified table, verified by direct
  -- simulation to sum to exactly 10 medium + 10 hard + 10 very_hard per
  -- paper and 5+5+5 per chapter -- ONLY when the shape is literally 6
  -- papers x 30 questions x 12 chapters AND chapterTotals is null/uniform
  -- (a customized chapter total has no literal table to represent it, so
  -- it falls through to the general algorithm even at the standard
  -- shape). Any other days/slotsPerDay/questionsPerPaper combination, or
  -- any customized chapterTotals, uses buildGeneralBlueprint() instead --
  -- a cyclic/rotating construction (chapter ci's k-th "medium" slot goes
  -- to paper (ci*m+k) % numPapers, same pattern independently per
  -- difficulty tier, m = that chapter's OWN total via difficultyQuotas())
  -- that's well-balanced in aggregate but NOT a hand-proven exact balance
  -- the way the literal table is -- confirmed by simulation: a 4-paper/
  -- 20-question/10-chapter test case lands within 1 question of the ideal
  -- per-paper split (21/21/19/19 against a target of 20), not perfectly
  -- even; and a chapter total large enough to exceed numPapers (e.g. 21
  -- across only 6 papers) correctly lets some paper get 2 questions of
  -- the same difficulty from that chapter rather than losing the excess
  -- -- the chapter's OWN total is always honored exactly, confirmed by
  -- simulation. TIER_OFFSETS (medium:0, hard:1, very_hard:2) staggers
  -- each difficulty tier's cyclic placement by a small distinct amount --
  -- fixed Oct 2026 after a real, confirmed-by-simulation bug: without
  -- this offset, a chapter's medium/hard/very_hard slots all used the
  -- IDENTICAL (ci*m+k)%numPapers formula (m is the same value for all
  -- three tiers whenever a chapter's total splits evenly), so all three
  -- tiers skipped the EXACT SAME paper for that chapter -- it was
  -- completely ABSENT from that paper, not just missing one difficulty.
  -- Confirmed by simulation: every one of 12 chapters was fully absent
  -- from exactly one of 6 papers before this fix; zero fully-absent
  -- cells after, across several shapes including with chapters excluded,
  -- with per-chapter totals and overall balance unchanged. Matches the
  -- literal hand-specified table's own guarantee -- every chapter
  -- appears in every paper, just not always at all three difficulties.
  -- "Build a session" supports ticking several PMC categories
  -- (LEVELS checkboxes) at once -- one full session per ticked category,
  -- each with its own tab, built in sequence inside a single "Build now"
  -- click; each category's state is independent. computeSessionBuild()
  -- does the actual cell-by-cell random pick (Math.random() among that
  -- cell's eligible, not-yet-used pool) and returns a plan;
  -- commitSessionBuild() is the only part that writes to Firestore (one
  -- writeBatch per category) -- kept separate so the form can call
  -- computeSessionBuild() as a pure, non-writing dry run for its preview.
  -- commitSessionBuild() resolves its own Firestore doc reference (and
  -- reads back its .id) BEFORE either write loop runs -- fixed Oct 2026
  -- after a real "invalid argument" error on every first build: writing
  -- the not-yet-assigned `session.id` directly into contests.sessionId
  -- and the usageHistory entry's sessionId meant both were literally
  -- `undefined` on a brand-new session, which Firestore's arrayUnion()/
  -- set() reject outright.
  -- UX rewrite (Oct 2026, after real feedback the form was "too
  -- confusing" -- it led with "needs 180 questions" and a 12-row need-
  -- vs-have table the admin had to do math on themselves to answer the
  -- one question that actually matters: "with what I have right now, how
  -- many of my papers can I actually finish?"). sessionDryRunSummary()
  -- answers that directly and HONESTLY -- it runs computeSessionBuild()
  -- itself (a real dry run, not an estimate) against an empty draft and
  -- reports what actually happened: "Enough to complete N of M papers
  -- right now" (or "all M" / "not even 1"), plus which chapters are
  -- short, in one sentence. This replaced sessionEligiblePreview()'s
  -- raw table AND the old sessionCanBuildOnePaper() "paper 1 only" proxy
  -- check as the PRIMARY thing shown -- sessionEligiblePreview() still
  -- exists and still feeds the detailed chapter x difficulty table, but
  -- that table (and the editable chapterTotals inputs) now live inside a
  -- collapsed "Advanced: customize chapter distribution" <details>,
  -- closed by default, since most builds never touch it and showing it
  -- open by default was exactly what competed with the one-sentence
  -- answer for attention. The overlap-mode <select> (two jargon-y named
  -- options) became a single plain checkbox, unticked by default ("leave
  -- unticked -- the normal, safer choice"). The "Fill remaining slots"
  -- action (Sessions list row, session results view) was renamed "Add
  -- more now" everywhere it appears, and the Sessions list's status pill
  -- changed from "Pending -- N slots short" (cell-level, not obviously
  -- meaningful) to "N/M papers complete" -- the same vocabulary the
  -- dry-run headline uses, so a pending session's state reads the same
  -- way whether you're looking at the list or the detail view.
  -- "Add more now" live diagnostic (Oct 2026, openSessionResultsView()):
  -- real report of clicking "Add more now" after locking more questions
  -- and getting "0 question(s) added", with no way to tell from the UI
  -- whether that's because the newly-locked questions genuinely don't
  -- match any still-short cell (wrong chapter/difficulty/PMC-level tag --
  -- an easy mistake, not a bug) or because a matching pool DOES exist and
  -- the rebuild is somehow still not picking it up (an actual bug).
  -- sessionLiveShortfallCounts(session) answers this directly: for every
  -- (chapter, difficulty) the session still lists as short, it counts how
  -- many CURRENTLY eligible, not-yet-used-in-this-session questions exist
  -- for that exact combination right now (same eligibility/overlap-
  -- exclusion logic computeSessionBuild() itself uses). Each "Short: ..."
  -- line in the results view now appends "— N eligible available" per
  -- item; 0 means lock a question matching that EXACT chapter+difficulty+
  -- PMC level to fill it; a count >0 immediately after a rebuild that
  -- still lists the cell as short would mean something is genuinely wrong
  -- in the fill logic and needs further debugging, not just "lock more
  -- questions and wait."
  -- Chapter breakdown table (Oct 2026, same results view, a collapsed
  -- "Chapter breakdown -- needed vs. locked right now" <details>, via
  -- sessionChapterBreakdown()): a real, non-bug gap the above diagnostic
  -- alone doesn't explain -- a real report of "we have exactly 720
  -- questions total, every one should have a position, but some don't."
  -- The fixed blueprint needs an EXACT count PER (chapter, difficulty)
  -- cell (5 Medium + 5 Hard + 5 Very Hard per chapter for the standard
  -- round) -- NOT just a matching grand total. 720 questions overall can
  -- still leave some chapters short (not enough locked for that cell --
  -- the live-shortfall-counts diagnostic above shows this) WHILE other
  -- chapters are over-supplied (more locked for that cell than the fixed
  -- quota will ever use THIS session -- shows here as "+N extra"), even
  -- though the two imbalances cancel out in the grand total. An "extra"
  -- question isn't lost or broken -- it simply has no slot in THIS
  -- session's fixed quota; cross-session reuse is always allowed, so it
  -- remains fully available for a later round. Table columns are
  -- Medium/Hard/Very Hard per chapter, each cell showing `have / need`
  -- plus an inline "(N short)"/"(+N extra)" note, red/gold/accent colored
  -- by whether that cell is under, over, or exactly matched.
  -- Two real bugs fixed in openSessionForm()/renderCategoryPanel() (Oct
  -- 2026), both the same root cause as a focus-loss bug already fixed
  -- elsewhere (see the Bank tab note below): renderCategoryPanel() does a
  -- full `panel.innerHTML = ...` rebuild on EVERY interaction inside it
  -- (a chapter checkbox toggle, a chapter-total edit), which destroys and
  -- recreates every child DOM node, including a <details> element's
  -- open-state and whatever input had focus -- browsers don't preserve
  -- either across an innerHTML replacement. (1) The "Advanced: pick
  -- chapters & customize totals" <details> was closing itself after every
  -- single click inside it, since a plain <details> with no `open`
  -- attribute always starts closed on a freshly-created node -- fixed
  -- with a per-category `uiStateByCategory`/`uiState(pmcType)` object
  -- (`{advancedOpen, shortOnOpen}`) that the template reads an `open`
  -- attribute from and a `toggle` listener keeps in sync with the admin's
  -- own clicks. The previously-plain "Short on: <long chapter list>"
  -- hint (which "covered a lot of space" per real feedback) got the same
  -- treatment, moved behind its own closed-by-default <details
  -- id="sf-shorton-details"> ("Short on N chapters — click to see
  -- which"), tracked via `uiState(pmcType).shortOnOpen`. (2) The
  -- per-chapter total `<input data-sf-chtotal>` fields lost focus after
  -- every digit typed, for the identical reason the Bank search box did.
  -- Fixed the same way: capture `document.activeElement`'s
  -- `data-sf-chtotal` code + `selectionStart`/`selectionEnd` BEFORE the
  -- `panel.innerHTML` reassignment, then `.focus()` the matching new node
  -- (found via `CSS.escape()`'d attribute selector, since these inputs
  -- share no unique `id`) after. One real wrinkle found via headless-
  -- Chrome testing: these are `type="number"` inputs, and Chrome throws
  -- `InvalidStateError` if `setSelectionRange()` is ever actually called
  -- on one (`selectionStart`/`selectionEnd` return `null` instead of
  -- throwing, which is what keeps the call guarded-off in practice, but
  -- the `setSelectionRange()` call itself is still wrapped in a
  -- try/catch as a second layer -- an uncaught throw there would abort
  -- `renderCategoryPanel()` before it reaches the listener-wiring calls
  -- just below, leaving the freshly-rendered checkboxes/inputs with NO
  -- event listeners at all).

assignments/{assignmentId}    -- the "Assignment" tab (workload distribution)
  name, contestLevel, units: [{unit, targetCount}], teacherEmails: [...],
  quotas: { [teacherEmail]: { [unit]: number } }, dueDate (YYYY-MM-DD or null),
  createdBy, createdByName, createdAt
  -- admins can edit/delete assignments from the Assignment tab's "Manage
  -- assignments" table, not just create new ones. As of Sept 2026,
  -- openAssignmentForm() presents these as a single drag-and-drop Kanban
  -- board spanning all four contest levels at once (one column per teacher
  -- plus an "Unassigned" pool per level, tab-switchable) -- the STORED shape
  -- is unchanged (still one doc per level), only how the admin builds it
  -- changed. A chapter card lives in exactly one column at a time, so
  -- assigning the same chapter to two teachers is structurally impossible.

teachers/{email, lowercase}
  role: "teacher" | "qb_lead" | "admin" | "external_reviewer" | "uploader" | "automation"
  -- "automation" (Oct 2026) is for non-human service accounts -- e.g. the
  -- backupFirestoreToDrive.gs account -- with the exact same read/write
  -- authority as "teacher" (isContentTeacher() in firestore.rules treats
  -- them identically) but excluded from anything that aggregates "who's
  -- actually producing": teacherComparisonData()/teamAverageToday() (now
  -- an allowlist -- role is teacher/qb_lead unconditionally, or admin only
  -- with actual activity/a quota -- so automation and any future
  -- non-producing role are excluded by default, not via a denylist entry
  -- that has to be remembered each time) and the Assignment tab's Kanban
  -- board (allTeachers.filter(t=>t.role!=="automation") before mapping
  -- columns -- nobody should be able to drag a chapter onto a service
  -- account). Still shows up normally in Admin -> Manage teachers (an
  -- admin needs to see/manage the account) and still passes isTeacher()
  -- for reads everywhere, same as any other role.

curriculumExtra/{entryId}    -- admin-added books/chapters PLUS (Oct 2026)
  teacher-added subtopics, merged into allCurriculum() at read time with
  the hardcoded CURRICULUM constant.
  type: "book"     -- {bookId, bookName, levels[], age, chapters:[]}
  type: "chapter"  -- {bookId, code, title, subtopics[]}
  type: "subtopic" -- {bookId, chapterCode, subtopic} -- appends one
    subtopic string to an existing chapter's `.subtopics` array (hardcoded
    or custom) without ever touching the chapter's own doc/data. The only
    type any content-teacher (not just admin) can create or update --
    firestore.rules checks `request.resource.data.type == "subtopic"` --
    so subtopics can grow collaboratively while books/chapters, and
    deletes of anything, stay admin-only.
  type: "chapter_edit" -- {bookId, code, title, subtopics[]} -- added Oct
    2026 so EVERY chapter is editable, not just admin-added ones: this is
    what makes a hardcoded Beast Academy chapter's title/topics editable
    even though it has no curriculumExtra doc of its own to update.
    allCurriculum()'s merge applies this as a full REPLACE of the matched
    chapter's title+subtopics (by `code`, found anywhere in the already-
    merged tree -- hardcoded or custom), run BEFORE the "subtopic" append
    pass so a teacher's "+ New subtopic" addition always survives on top
    of an override regardless of which happened first chronologically (an
    override is a static snapshot; if it ran last it could silently hide a
    newer append on every re-render). `code`/`bookId` are never editable
    (same reasoning as "chapter" below); `title`/`subtopics` are freely
    rewritten, including removing or renaming an originally-hardcoded
    topic, not just adding new ones.
  createdAt, createdBy
  -- Admin & Analytics -> Curriculum has an "Edit any chapter" picker (Book
  -- + Chapter selects, builds a synthetic entry from the CURRENT merged
  -- chapterByCode() so the form always shows what's actually displayed
  -- right now) alongside the "Added entries" table's per-row Edit/Remove.
  -- openCurriculumEditForm() in index.html handles both a real doc (has
  -- .id -- updateDoc, works for "chapter" and "chapter_edit" alike, the
  -- Added-entries table normalizes a clicked "chapter_edit" row's `type`
  -- to "chapter" first since the form/save logic treats them identically)
  -- and a synthetic one with no .id (first-ever edit of a pure hardcoded
  -- chapter -- addDoc's a new "chapter_edit" instead). Saving a chapter
  -- edit also deletes any standalone "subtopic" docs for that chapterCode
  -- (folds them into the one saved list) so there's a single source of
  -- truth for the chapter's topics afterward, not two that could drift.
  -- `code` is deliberately NEVER editable anywhere in this form (shown
  -- disabled, with an explanatory hint) since existing questions
  -- reference it directly via `unit`; renaming it out from under them
  -- would silently orphan those questions' chapter tag the same way
  -- deleting the entry does. No firestore.rules change was needed for any
  -- of this -- `isAdmin()` already permits create/update/delete on this
  -- collection regardless of `type`.

settings/sop    -- single doc, added Oct 2026 (SOP tab's admin-only Edit)
  sections: [{heading, body}, ...] -- body is raw text, not an array of
  -- paragraphs like the hardcoded SOP_TEXT it supersedes once saved: a
  -- blank line starts a new paragraph, a run of lines each starting with
  -- "- " becomes one bullet list (renderSOPBody() in index.html), and
  -- renderRichText()'s existing inline tokens (**bold**, *italic*,
  -- __underline__) still work inside the text. No raw HTML is ever
  -- accepted -- every line is escapeHtml()'d before token substitution,
  -- same safety approach as question text.
  fontSize (px, default 13.5), lineHeight (default 1.65) -- one global
  -- setting for the whole tab, not per-section.
  updatedAt, updatedByName
  -- Until this doc is ever written, renderSOP() falls back to the
  -- hardcoded SOP_TEXT constant (converted to the same {heading, body}
  -- shape) at the same default formatting, so the tab works correctly on
  -- a brand-new install with zero setup -- same pattern as settings/limits
  -- below. The hardcoded SOP_TEXT itself is never edited by this feature,
  -- only superseded once an admin saves their first edit.

settings/limits    -- single doc, added Oct 2026 (Admin -> Daily limits form)
  dailyCreationTarget (default 15), dailyCreationLimit (default 20),
  dailyReviewLimit (default 20), reviewBacklogBlockThreshold (default 50)
  -- one global number each, not per-teacher. Read by every teacher
  -- (dailyLimits global in index.html, kept live via onSnapshot and
  -- defaulted to these same numbers before the doc is ever written, so a
  -- brand-new install behaves sensibly with no setup step); only an admin
  -- can write it. Enforced client-side only (countTodayCreated()/
  -- countTodaySubmittedReviews() in index.html) -- same "business rule,
  -- not a security boundary" treatment as the required-solution check.
  -- reviewBacklogBlockThreshold (Oct 2026, same field/form, new input):
  -- "review first, write second" -- canMakeNewQuestions(email) in
  -- index.html blocks a teacher from STARTING a new question (the
  -- "+ New Question"/"Start" entry points only -- editing an existing
  -- draft is never blocked) once pendingReviewsFor(email).length exceeds
  -- this. Same client-side-only treatment as the other limits above.

teachers/{email} also gains questionMakingPaused: boolean (Oct 2026,
  additive, same "updateDoc merge preserves role" pattern as
  isStudentReviewer) -- an admin's manual override that blocks a specific
  teacher's new-question creation regardless of their review backlog size
  (e.g. "focus on review this week"), toggled via a "Paused" checkbox
  column in Admin -> Manage teachers -> Teacher accounts
  (renderTeachersTable()). canMakeNewQuestions(email) checks this FIRST
  (reading the live `allTeachers` array, not a one-time sign-in snapshot,
  so a pause an admin sets mid-session takes effect on the teacher's very
  next click -- no sign-out required), then falls through to the backlog
  threshold above. openNewQuestionGuarded() (wraps both the "+ New
  Question" button and the rail's "Start" button) is the one place that
  calls canMakeNewQuestions() and shows its `reason` via toast() if
  blocked, instead of opening openForm(null).

Difficulty balance (Oct 2026, no new doc -- derived from assignments.quotas):
  each assigned chapter's target splits ~evenly across medium/hard/very_hard
  (difficultyQuotas(target) in index.html; a remainder not divisible by 3
  goes to medium then hard first). openForm()'s save validation blocks
  saving a question past a difficulty's share for a chapter that's actually
  assigned to the author (myAssignedChapters().find(...) in the
  step-submit handler) -- same client-side-only "business rule" treatment
  as the daily limits above, not a security boundary. The editor also
  shows this live (updateDifficultyBalanceHint(), triggered on chapter/
  level/difficulty change) before the teacher ever tries to save.

A quota entry in `assignments/{id}.quotas[email][unit]` is, as of Oct
  2026 (real request: "let the admin set difficulty level desired...any
  number what admin wants"), either a bare NUMBER (the original shape --
  auto-split ~evenly via `difficultyQuotas()`) or an OBJECT
  `{target, medium, hard, very_hard}` an admin sets explicitly (e.g.
  10/3/2 instead of a forced even ~5/5/5), per (teacher, chapter), from
  "Set exact targets" in the Assignment tab's per-teacher drill-down
  (`openTeacherWorkloadDetail()`). `resolveQuotaEntry(raw)` in index.html
  is the ONE place that reads either shape back out to
  `{target, quotas:{medium,hard,very_hard}, custom}` -- every caller that
  needs a chapter's target or split (progress cards, the Kanban board's
  save filters, `teacherQuotaTargets()`, `teacherDifficultySummary()`,
  `updateDifficultyBalanceHint()`'s live editor hint, the step-submit
  save guard) goes through this instead of reading `assignments.quotas`
  directly -- a real bug confirmed and fixed at the same time this
  shipped: the Kanban board's own save handler used to filter/sum quota
  values with raw `n>0`/`n+n` comparisons, which silently evaluate to
  false/NaN for an object -- meaning opening that board and clicking Save
  (even just to touch an unrelated chapter) would have quietly DELETED
  every custom-split chapter's entry entirely. `saveQuotaEntry(assignmentId,
  email, unit, newValue)` writes a single entry back as a full nested
  replacement of the `quotas` FIELD (same shape `openAssignmentForm()`'s
  own save already writes), never a dotted-path STRING update -- a
  dotted path like `"quotas.${email}.${unit}"` would be wrong here, since
  Firestore treats dots in a field-path string as nested-path separators,
  and every real email address contains literal dots.

**Real bug fixed Oct 2026, and the round-scoping redesign that came with
  it ("assigned new assignment...for round 2 but it says assignment
  already done")**: `countByStatus()`/`myDifficultyCountForChapter()`
  used to count a teacher's ENTIRE LIFETIME output for a given
  (level, unit) pair. The same chapter legitimately gets assigned to the
  same teacher more than once over time -- every PMC round reuses the
  same curriculum -- so a brand-new "Round 2" assignment for an
  already-completed chapter looked "already done" on its very first
  render, before the teacher had made a single new question for it.
  Fixed with `assignmentWindowFor(email, level, unit, assignment)`:
  purely from existing `createdAt` timestamps on both `assignments` and
  `questions` -- no new field, nothing retroactive -- it derives which
  window of questions belongs to THIS specific assignment: from its own
  `createdAt` up to (but not including) the `createdAt` of the NEXT
  assignment that re-assigns this exact (teacher, level, chapter)
  combination, if one exists yet; open-ended if this is the latest/only
  round for that chapter so far. An older, already-completed
  assignment's own window naturally stops the instant a newer round's
  assignment doc is created, so its historical progress is never
  retroactively affected by work made for the new round -- and a
  brand-new assignment starts counting from zero, since nothing made
  before it existed falls inside its window. `countByStatus()` and
  `myDifficultyCountForChapter()` both now take an optional trailing
  `assignment` argument and apply this window when it's passed; every
  call site that reads assignment progress now passes the specific
  assignment doc the chapter entry came from (`myAssignedChapters()` was
  extended to carry `{..., assignment: a}` on each entry precisely so
  every downstream reader has it on hand) -- the rail's "Your
  assignments" widget, the editor's live balance hint and off-task
  warning, the step-submit save guard, `renderWorkload()`'s own-and-admin
  views, `renderLevelRoster()`, and `openTeacherWorkloadDetail()`.
  Verified with a plain Node simulation: Round 1's progress stays exactly
  what it was after Round 2's assignment doc is created, Round 2 starts
  at 0, and a question made AFTER Round 2 exists counts only toward
  Round 2, never retroactively toward Round 1.

  This redesign needed a real, user-facing way to actually CREATE a
  separate "Round 2" assignment doc in the first place -- a genuine gap
  found while building the fix: `openAssignmentForm()`'s existing
  "+ New Assignment" entry point never started a blank board at all; it
  always pre-loaded whichever assignment doc already existed per level
  (`existingByLevel`) and EDITED it in place on save (same doc id, same
  original `createdAt`) -- so re-assigning the same chapter through that
  button could never have created the separate doc the window-based fix
  needs to anchor to. The Assignment tab now has two buttons: **"✎ Edit
  current assignments"** (the original behavior, unchanged, still the
  right choice for correcting an in-progress round's targets) and
  **"+ Start new round"** (`openAssignmentForm(null, {freshRound:true})`)
  -- when `freshRound` is true, `existingByLevel` is deliberately left
  empty for every level, so the board starts genuinely blank and Save
  always creates BRAND NEW assignment docs (fresh id, fresh `createdAt`)
  even for a chapter that's already assigned elsewhere. Old assignment
  docs are never touched by this path. The modal shows an explicit
  callout explaining this when opened in fresh-round mode, since
  starting from a blank board (instead of seeing what's already
  assigned) is a deliberate, real behavior change from the familiar
  "+ New Assignment" flow, not an oversight.

Admin-side difficulty-split visibility (Oct 2026, Assignment tab, a real
  request: "so we can see how many out of assigned questions are made in
  different difficulty level [in case teachers] mistakenly made uneven
  difficulty level"). The editor's own live balance hint above only ever
  showed ONE teacher their OWN split, one chapter at a time, while they're
  actively saving -- nothing let an admin review it after the fact, across
  every teacher/chapter at once. Three additions, all pure read-only
  computations over already-subscribed `questions`/`assignments` data (no
  new Firestore field, no write path):
  - `difficultyBreakdownForChapter(email, level, unit)` -- how many
    Medium/Hard/Very-Hard questions this teacher has authored for this
    chapter, counting EVERY status including drafts (the point is to
    catch an imbalance as early as possible, not just among locked ones).
  - `difficultySplitHtml(made, quota)` -- a shared "Medium 8/5 · Hard 2/5
    · Very Hard 0/5" readout, each tier colored red (short)/gold (over)/
    accent (exact match against `difficultyQuotas(target)`).
  - `openTeacherWorkloadDetail(email, level)` (the Assignment tab's
    per-teacher drill-down, opened by clicking a roster row) now shows
    this split under EVERY per-chapter progress card, plus one aggregate
    "Difficulty split (all assigned chapters, PMC-X)" summary
    (`teacherDifficultySummary()`, same per-tier sum/compare) at the top
    of the modal so an admin doesn't have to add it up chapter by chapter.
  - `renderLevelRoster()`'s roster row (before drilling into a teacher)
    gets a small "⚠ uneven difficulty" badge next to their name
    (`teacherDifficultyImbalanced()`) when any tier with a nonzero quota
    has ZERO made while another tier already has some -- a teacher who
    simply hasn't started yet (nothing made anywhere) is deliberately NOT
    flagged, since that's "not started," not "uneven." This is the one
    thing visible without clicking into every teacher one at a time.

Progress breakdown (Oct 2026, no new field -- derived from status +
peerReview.outcome): countByStatus() returns FOUR mutually-exclusive,
sum-to-total buckets, not the 3 raw status values -- {draft, inReview,
reviewed, finalized, total}. "reviewed" is status==="in_review" AND
peerReview.outcome==="agree" (peer-reviewed and agreed, just waiting on a
QB Lead to click Lock); "inReview" is status==="in_review" with any other
peerReview state (still being worked, or disagreed). This split exists
because a real report showed the Workload tab's "Progress by level" chart
reading "8/180" while the roster directly below it read "0/45" for every
teacher -- the chart's number meant draft+inReview+done combined, not done,
against a target that means "locked" everywhere else. Every progress
display now shows locked/target as the headline number, with draft/
in-review/reviewed broken out explicitly alongside it (never silently
folded into one ambiguous total), and a "Complete" badge/checkmark appears
anywhere actual>=target>0 (progressCard(), the per-chapter/per-teacher
roster rows, the Workload level cards, the rail's assignment bars). In
barChartSvg() (per-level, still a stacked column chart) a bar-reviewed
segment (green -- see the recolor note below) renders this as a 4th
stacked segment, between "locked" and "in review".

Per-teacher comparison chart (Oct 2026 rewrite -- `teacherGroupedBarSvg()`,
replacing the old `hBarChartSvg()`): was one horizontal STACKED bar per
teacher (segments concatenated end to end), which made comparing e.g. "how
many in review" across different teachers require eyeballing segment
lengths inside each bar. Now each teacher gets a cluster of separate
vertical bars -- draft/inReview/reviewed/done/reviewsDone -- all on one
shared height scale (`maxVal` across every teacher and metric), so a bar's
HEIGHT alone tells you how that teacher compares to everyone else on that
specific metric, not just within their own cluster. `reviewsDone` (how
much of a teacher's reviewING workload -- reviewing OTHER people's
questions -- is done) is its own 5th bar, not folded into the authoring
breakdown, since authoring and reviewing are different jobs;
`teacherComparisonData()` already computed this field, just wasn't
charting it as its own bar before. Used at both call sites: the Bank tab
rail's "Team" card (narrow, initials-only labels) and the Admin tab's "By
teacher" card (wide, full names) -- same function, different `{W, rowH,
labelFontSize}` opts, same shrink-to-fit-container approach as
`barChartSvg()` (bar width shrinks as teacher count grows, chart never
overflows its viewBox).

Status bar colors (Oct 2026 recolor, `.bar-*` CSS classes): draft=red,
in review=brown (new `--brown`/`--brown-soft` theme tokens, both light and
dark), reviewed=green (`--accent`), locked=blue. This swapped the original
draft=blue/in-review=gold/reviewed=violet/locked=accent(green) mapping --
violet is now free and reused for `.bar-reviewsdone` (the reviewing-
workload bar above), kept visually distinct from the authoring-status
colors on purpose. Since colors live on the CSS class, not the call site,
every existing user of these classes (the donuts, `barChartSvg()`,
`teacherGroupedBarSvg()`) picked up the new colors automatically -- no
call-site changes needed beyond the two legends that list swatch+label
pairs by hand.

Peer-review queue navigation (Oct 2026): a reviewer with several pending
reviews is no longer funneled through them one at a time, always starting
with whichever `pendingReviewsFor()` happened to return first.
`openReviewForm(q)` now shows "Review X of N assigned to you" with ←
Previous/Next → buttons that walk the SAME queue (sorted oldest-assigned-
first) in either direction. Separately, `openMyReviewsPanel()` (opened via
the Bank tab rail's "Reviews" card -- button now always present, not just
when something's pending) lists a reviewer's own two buckets as tabs: "To
review" (pending, click opens `openReviewForm()`) and "Reviewed" (already
submitted, click opens the normal drawer via `openQuestion()` so they can
see it in context) -- same split `myReviewStats()` already counted for the
donut, now browsable as an actual list instead of only a count.

Reviews progress pie (Oct 2026, part of the same pickReviewer() balancing
fix above): the rail's "Reviews" card donut used to only break down
already-COMPLETED reviews by OK/sent-back (`rv.agree`/`rv.disagree`),
with pending work visible only as a count on the "N to do" button --
nothing showed assigned-vs-done at a glance the way the "Your questions"
donut right above it does for authoring. The donut now plots
done(`rv.total`)-vs-assigned(`pending.length`) as its two segments
(label "done"), with the OK/sent-back split kept as a second legend line
underneath -- so a teacher's own view has both progress pies (questions
authored, reviews assigned+done) visible together, side by side, per
explicit request. It also shows the SAME fairness cap the admin panel
below uses (`${rv.total+pending.length} / ${myReviewCap} total reviews`,
with an explicit note once they're AT the cap) so a teacher can see for
themselves why new reviews have stopped coming.

Admin "Review workload" panel (Oct 2026, Admin & Analytics, a new
`<details class="records-details">` between "Pending reviews" and "Daily
limits"): one card per candidate `pickReviewer()` could actually assign to
(`eligibleReviewerCandidates(null, null)` -- no author to exclude, the
full pool), sorted by current load descending so the most-loaded person
sorts first. Each card shows the exact SAME two donuts the teacher's own
rail already renders for themselves -- authored (made/reviewed OK/locked,
via `teamRows.find(r=>r.email===t.email)`) and reviews (assigned/done,
via `myReviewStats()` + `pendingReviewsFor()`) -- "both pie...at top" per
explicit request, now visible to an admin for EVERY reviewer at a glance,
not just their own. Below the pies: `${load} / ${cap} total reviews`,
red and bolded once over cap. A card with pending reviews gets a number
input (defaulted to however many they're over cap, or 1 if under) plus a
"Shift to others" button -> `shiftReviewsToOthers(fromEmail, count)`,
which moves that many of the person's OLDEST pending reviews (most
overdue first) to other eligible candidates, spreading them across
whoever currently has the least load as each one shifts (recomputed
after each pick, not dumped on a single other person) rather than picking
one fixed destination -- same least-loaded shape `pickReviewer()` itself
uses, just scoped to "everyone except the one being relieved." Fixed Oct
2026 after a real bug report: the candidate pool used to be computed
ONCE (`eligibleReviewerCandidates(null,null)` filtered by `fromEmail`
only) and reused as-is for every question being shifted, so a question
could get reassigned to its OWN author if they happened to be an
eligible reviewer -- exactly the thing `pickReviewer()` already excludes
for a normal assignment (`eligibleReviewerCandidates(authorEmail,...)`),
just missed here since this path never threaded `authorEmail` through at
all. Now computes a `basePool` excluding only `fromEmail`, then filters
out `q.authorEmail` PER QUESTION inside the loop (each shifted question
can have a different author) before picking least-loaded among what's
left; if the only eligible people remaining for a given question turn
out to be just its own author, that one question is left in place with
its current reviewer rather than being reassigned to them, and the
toast says so ("N left in place -- only eligible reviewer left was the
question's own author"). This is the admin's actual lever for correcting a backlog that already exists:
the fairness cap above only stops it from growing FURTHER, it never
strips already-assigned work from anyone by itself -- per explicit
request ("allow me at admin to shift a few questions to another
teacher"). Writes through the exact same `peerReview: freshPeerReview(...)`
update shape the drawer's single-question "Reassign" button and the
Pending Reviews table's per-row reassign dropdown already use, batched
via `writeBatch` since several questions move in one action; calls
`renderTab()` on success so the panel's numbers refresh immediately
(the single-row reassign/Take-back handlers nearby do NOT do this --
pre-existing behavior, left as-is; only this new bulk action re-renders,
since seeing the redistribution land is the whole point of it).

Self-assigned-review cleanup (Oct 2026, Admin & Analytics, a real
follow-up question: "what about the question already shifted to
authors"): fixing `shiftReviewsToOthers()` above stops NEW self-
assignments from being created, but does nothing about ones already
sitting in Firestore from before the fix -- a question can right now
have `peerReview.reviewerEmail===authorEmail`, and nothing corrects that
on its own. `selfAssignedReviews()` (`questions.filter(q=>q.peerReview &&
q.peerReview.reviewerEmail===q.authorEmail)`) detects every one of them,
checked regardless of outcome -- an author who already "agreed" with
their own question is just as invalid as one still pending, not only the
unsubmitted case. When any exist, a red `.callout.warn` banner appears at
the TOP of Admin & Analytics, above "Pending reviews" (not buried in a
collapsed `<details>` -- this is a data-integrity issue, not routine
browsing), listing each affected question by title and author, with a
"Fix now" button -> `fixSelfAssignedReviews()`. That reassigns every one
to a different eligible, least-loaded candidate (excluding THAT
question's own author, same per-question exclusion `shiftReviewsToOthers()`
now uses) via a fresh `freshPeerReview()` -- correctly resetting an
already-"agreed"/"disagreed" self-review back to "pending" for a genuine
second opinion, not leaving it standing. Uses ONE shared, incrementally-
updated load map across the whole run (`const load = reviewLoadFor(fullPool)`
before the loop, `load[picked.email]++` after each pick) so fixing
several self-assigned reviews in one click still spreads them out instead
of every pick landing on whoever looked least-loaded before any of this
run's own picks were accounted for -- same reasoning `shiftReviewsToOthers()`
already uses for its own loop. A question whose only eligible reviewer
turns out to be its own author is left untouched (same edge case as
above), with the skipped count called out in the toast. The shared
reassignment core (`eligibleReviewerCandidates()` call, the load map,
the per-question author exclusion, the skip-if-no-candidate guard) was
factored out into `reassignBrokenReviews(brokenList, alsoExclude)` as
part of the role-change bug fix immediately below, so both cleanup
actions reassign the exact same way.

Role-change review cleanup (Oct 2026, real bug report: "sajid and sajjad
are uploader only why assigning them to review questions"): the SAME
class of bug as the self-assigned one above, just triggered by a role
change instead of a buggy bulk-shift. `setTeacherRole()` only ever wrote
the new `role` field to `teachers/{email}` -- it never touched anything
already sitting in that person's PENDING review queue. `eligibleReviewerCandidates()`'s
role check (`t.role==="teacher"||t.role==="qb_lead"`) already stops any
NEW auto-assignment from reaching an uploader/external_reviewer/admin/
automation/student_reviewer account, but an assignment made BEFORE their
role changed away from teacher/qb_lead doesn't notice on its own that the
person holding it is no longer supposed to -- it just sits there,
answering exactly "why is an uploader-only account assigned to review
questions" (they were a real teacher when it was assigned; the role
changed later, and nothing moved the review). Two fixes, same pattern as
the self-assigned cleanup: (1) going forward, `setTeacherRole()` now
checks, right after writing a role that ISN'T teacher/qb_lead, for any
`questions` with `peerReview.outcome==="pending"` still pointing at that
email, and immediately reassigns them via `reassignBrokenReviews(theirPending,
email)` -- the `email` passed as `alsoExclude` since the role write just
sent may not have reached the live `allTeachers` snapshot yet, so the
exclusion can't rely on the role filter catching it in time. The combined
result (role changed + N reviews moved, or N left in place if nobody else
is eligible for that author) is one toast, not two. Deliberately scoped
to `outcome==="pending"` only -- a review they already SUBMITTED while
genuinely still eligible isn't retroactively invalid just because their
role changed afterward, unlike the self-assigned case, which is invalid
at every outcome. (2) `ineligibleAssignedReviews()` is the retroactive
sweep for role changes that happened BEFORE this fix existed (exactly
Sajid/Sajjad's situation) -- finds every still-pending `peerReview` whose
`reviewerEmail` no longer belongs to a teacher/qb_lead (or belongs to no
one at all, if the account was removed). Surfaced as a second red
`.callout.warn` banner at the top of Admin & Analytics, right below the
self-assigned one, listing each question and who it's currently stuck
with, with its own "Fix now" button -> `fixIneligibleAssignedReviews()`
(same `reassignBrokenReviews()` core).

"Sent back" visibility for the author (Oct 2026): previously a reviewer's
"disagree" only ever surfaced once the author happened to open that
specific question (its drawer's peer-review card, or the editor's warning
callout) or noticed the auto-posted comment -- nothing on the dashboard or
the Bank tab's card list distinguished "sent back, needs you" from a
question still just sitting with its reviewer. Fixed with two additions,
both keyed off `q.peerReview?.outcome==="disagree"`: (1) a red-bordered
"Sent back (N) — needs your fix" card, first in the Bank tab rail (ahead
of "Your assignments" -- the most time-sensitive thing there), listing
every one of the author's own flagged questions with its specific
`REVIEW_FLAGS` reason and a button straight into `openForm(q)` to fix it;
omitted entirely when N is 0 so a clean author never sees it. (2)
`cardHtml()` now adds a small red "⚠ {reason}" pill next to the status pill
on ANY flagged question's row in the Bank tab list (not just the rail,
and visible to anyone browsing, not only the author -- useful for
admins/QB Leads scanning too), using the same `REVIEW_FLAGS.short` lookup
the drawer/editor already use for this.

Peer-review feedback as comments, and a "Reviewed OK" status tag (Oct
2026): two related gaps, fixed together. First, `openReviewForm()`'s
submit handler previously only posted an auto-comment for a "disagree"
outcome, and even then it never included the reviewer's own working
(`reviewerNote`) or time taken (`reviewTimeMinutes`) -- both were captured
into `peerReview` but never actually shown to the author anywhere. It now
posts a comment for EVERY outcome (agree included), with the reviewer's
working and time taken appended when provided, tagged `kind:"peer_review"`
+ `reviewOutcome:"agree"|"disagree"` on the comment doc itself (no rules
change needed -- `questions/{id}/comments` already allows any field on
create). Every comment-rendering site (`renderDrawerBody()`'s thread,
`renderCardEngagement()`'s Bank-tab-card preview, and the editor's new
read-only comments section below) checks `c.kind==="peer_review"` to apply
a colored left-border + "Peer review: OK/Flagged" badge (`.comment-card`/
`.card-comment` `.review-agree`/`.review-disagree` CSS), distinct from an
ordinary freeform comment -- including the existing "External Reviewer"
role badge, which stacks alongside it if that's who posted it. Because
these are ordinary comments (not overwritten the way `peerReview` itself
is on a resubmit), the full history survives in the thread even after a
second review cycle replaces the `peerReview` object: an old "Flagged:
..." comment and a later "Reviewed OK" comment both stay visible,
chronologically, so anyone opening the question can see it was flagged,
then fixed, then approved -- not just its current state. `.comment-txt`/
`.card-comment` gained `white-space:pre-wrap` since these comments are
now multi-line (`escapeHtml()` already preserves literal `\n`, no `<br>`
conversion needed).

Second, `questionStatusInfo(q)` (new, next to `matchesStatusFilter()`) is
the same "reviewed" derivation used for the status filter, now also used
for every status PILL display (`cardHtml()`'s card, `renderDrawerBody()`'s
tag line) instead of each reading `STATUSES` directly off raw `q.status`.
Filtering the Bank tab by "Reviewed — ready to lock" used to still show
"In Review" on every matching card (the pill read `q.status`, which
genuinely is still `"in_review"` until a QB Lead locks it) -- looked like
the filter was broken. New `.pill.status-reviewed` CSS class (violet,
matching `backup-viewer.html`'s existing one of the same name) backs the
"Reviewed OK" label this produces. The editor's actual `<select
name="status">` is untouched -- "reviewed" still isn't a real status
value, only ever a derived display label.

The editor (`openForm()`, Edit mode only) also gained a read-only
"Comments" section in step 4, right where the existing "Reviewer flagged"
callout already said "see the comments below" -- previously true nowhere,
since the editor never showed comments at all and an author fixing a
flagged question had to keep the View drawer open in a second tab/window
to read the feedback. One-shot `getDocs` fetch (not a live subscription --
same reasoning as `loadCardEngagement()`'s one-shot fetch, this modal's
lifetime is short), same comment-card markup/badges as the drawer. Replying
still only happens from the drawer -- the editor's copy is explicitly
labeled read-only, so there isn't a second, out-of-sync place comments get
posted from.

studentRoster/{formB}_{sittingKey}   -- Oct 2026, Post Processing tab, Phase 1
  of the post-exam pipeline (Item Analysis + Student Performance -- see
  below). A pre-exam roster CSV (Form B, Name, District, School, Father
  Name columns -- resilient header matching via findColIndex(), not exact
  string matching, since this is hand-built by the admin) imported with
  PMC type/day/slot picked once in the UI and applied to every row --
  sittingKey = `${pmcType}_D${day}_S${slot}`. Doc ID is Form-B+sittingKey
  so re-importing a corrected file for the same sitting safely overwrites
  rather than duplicating. Form B is the student's unique identifier
  project-wide -- the SAME 13-digit number appears as the local-part of
  their Quilgo login email (`<formB>@vss.com`), which is how a results
  import (below) joins back to this roster.
  formB, name, district, school, fatherName, pmcType, day, slot, importedAt, importedBy

examSubmissions/{contestId}_{formB}   -- Oct 2026, Phase 2 of the post-exam
  pipeline (results import + auto-flagging + the post-processing run that
  populates post_test stats -- see `renderResultsImport()`/
  `renderResultsImportBody()`/`renderItemAnalysis()` in index.html).
  One doc per student per contest sitting, parsed from the actual Quilgo
  CSV export client-side (parseCsv() in index.html -- a small hand-rolled
  RFC4180-ish parser, no library, verified against a real export:
  "PMC-5 (Summer 2025).csv" in this repo, 664 students, 1360 columns).
  Real volume per import is ~600-1,500 rows (not 10,000 -- that's the
  total across all 6 slots x 4 PMC categories combined), so parsing and
  batched writeBatch() calls (400/batch, under Firestore's 500 cap) happen
  entirely client-side -- no Apps Script relay for this part (that stays
  where it already is, for the hourly Drive backup, a different job).
  formB, email, name, district, school (the last two backfilled from the
  matching studentRoster doc at import time, when one exists),
  contestId, contestLevel, day, slot,
  score, scorePercentage, durationMinutes, completelyFilled,
  startedAt, submittedAt, trustScore, switchedTabsTotal (numeric, the
  summary-level column), facePresencePct, faceMatchPct, blankShots,
  multipleScreens, botDetection,
  answers: [{questionId, chosenLabel, result, score, switchedTabs (bool --
             Quilgo's PER-QUESTION column of this name is actually a
             Yes/No flag, not a count, unlike the summary-level total
             above; confirmed by reading the raw CSV values directly),
             suspiciousPatterns, suspiciousPhotos, suspiciousScreenshots}],
  -- answers[i].questionId is resolved from contest.questionIds[i] at
  -- import time (confirmed with the project owner: Quilgo's question
  -- column order matches the paper's print order exactly), SLICED to
  -- contest.questionIds.length -- the real Quilgo export reserves more
  -- question-column slots than a given paper actually uses (134 in the
  -- sample file vs. a real 30-question paper), so this slice is what
  -- keeps the padding from being misread as extra questions. Column
  -- blocks are detected by header LABEL (parseResultsHeader() in
  -- index.html, every "[Question]"-prefixed header cell, each field
  -- within a block found by label too, not fixed offsets) so minor
  -- column reordering across export batches doesn't silently misalign
  -- the import -- the Import results screen also shows an editable
  -- override table (defaults to positional) as a safety net. NOTE: in
  -- the sample file, the first 30 raw blocks don't line up 1:1 with 30
  -- real per-student answers (most students show far fewer than 30
  -- attempted among the first 30 blocks) -- the 134 blocks sit under 30
  -- "[Section]" markers with an uneven 3-5 blocks each, so the real
  -- question-to-block relationship for a given paper may not simply be
  -- "the first N in file order." Always check the override table against
  -- a couple of known students' real answers on a genuine import rather
  -- than trusting the positional default blindly.
  integrityFlags: {auto:[reason,...], manual:[{reason,by,byName,at}]},
  -- auto array is a SNAPSHOT computed at import time via computeAutoFlags()
  -- from settings/integrityThresholds (below); the Student Performance
  -- dashboard (Phase 3) recomputes the same function fresh from this doc's
  -- raw signal fields whenever an admin edits a threshold there, so
  -- "more than 10 tab switches, or any number" applies live without a
  -- reimport -- the stored snapshot is only a convenience for anything
  -- that reads it directly (the Review Students tab, badges). Quilgo's
  -- export has no literal "multiple faces" column -- confirmed with the
  -- project owner to use Face match %/Face presence %/Suspicious photos
  -- count as the closest automatic proxies, and leave anything the CSV
  -- can't catch to a human flagging it manually after checking Quilgo's
  -- own proctoring report for that submission.
  meritStatus: "eligible"|"excluded", reviewStatus: "unreviewed"|"assigned"|"cleared"|"flagged",
  -- meritStatus/integrityFlags.manual are written by the Student
  -- Performance dashboard's per-row Flag/Clear actions (Phase 3,
  -- `renderStudentPerformanceBody()` in index.html) -- Flag opens
  -- `promptFlagDialog()` (same #confirm-root/.overlay/.gate-card pattern
  -- as confirmDialog(), with a required reason textarea) and arrayUnion()s
  -- a {reason,by,byName,at} entry onto integrityFlags.manual while
  -- setting meritStatus:"excluded"; Clear only resets meritStatus back to
  -- "eligible" -- the manual flag HISTORY is never deleted, same
  -- "comments survive even after the state they describe changes" choice
  -- already made for peer-review comments above. reviewStatus moves
  -- unreviewed -> assigned (when a reviewAssignments batch is created,
  -- below) -> flagged|cleared (when that reviewer acts on it).
  rosterMatched (bool -- false if no studentRoster doc found for this formB+sitting),
  importedAt, importedBy

contests/{contestId}  -- gains resultsImportedAt, resultsImportedBy,
  submissionCount, set by the Import results screen's "Import results"
  button (Phase 2).

settings/integrityThresholds   -- single doc, admin-adjustable, same
  pattern as settings/limits. maxTabSwitches (default 10), minFaceMatchPct
  (default 50), minFacePresencePct (default 50), maxSuspiciousPhotos
  (default 3), flagOnTrustScoreLow/flagOnBlankShots/flagOnMultipleScreens
  (bool, default true) -- loaded once per session via loadIntegrityThresholds()
  (falls back to these same defaults if the doc doesn't exist yet, same
  "works with zero setup" pattern as settings/limits), used by
  computeAutoFlags() at import time. The Student Performance dashboard's
  threshold inputs (Phase 3) edit a SEPARATE in-memory copy
  (`ppStudLiveThresholds`) applied instantly client-side via the same
  computeAutoFlags() -- "Apply" just re-renders from that local copy, no
  write at all; "Save as default thresholds" is the only action that
  actually writes this settings doc (and updates the shared
  `integrityThresholds` global other code reads), for when an admin wants
  a threshold change to also apply to the NEXT import's stored
  `integrityFlags.auto` snapshot.

reviewAssignments/{assignmentId}   -- admin-created batches assigning
  flagged students to a specific student reviewer, written by
  assignSubmissionsToReviewers() from the Student Performance dashboard's
  integrity table (checkbox per row + an "Assign checked to reviewers"
  action, Phase 4). One doc per reviewer per batch (not one doc per
  student) -- balanced-random, same least-loaded/random-tie-break shape
  as pickReviewer(), except "load" here means each reviewer's total
  already-assigned submissionIds across every past batch (re-fetched
  fresh each time, not a live in-memory count). Three modes: "random"
  (each selected student goes to whichever reviewer currently has the
  least), "district"/"school" (group selected students by that field --
  backfilled from studentRoster at import time -- and send a whole group
  to one least-loaded reviewer, so one person handles one city/school's
  cases together) -- covers the project owner's explicit "randomly or
  city-wise or school-wise" ask.
  reviewerEmail, reviewerName, submissionIds:[...], mode, createdAt, createdBy
  -- submissionIds (examSubmissions doc ids, each already contestId+formB-
  -- scoped) instead of a single contestId + formBs list, since Student
  -- Performance can combine several sittings/levels in one view and a
  -- batch may legitimately span more than one contest.
  Assigning a submission also sets its examSubmissions.reviewStatus to
  "assigned" (same batch, atomic). "Review Students" (renderReviewStudents()/
  renderReviewStudentsBody()) is the reviewer-facing mirror: queries
  reviewAssignments where reviewerEmail==their own email, fetches each
  referenced examSubmissions doc, and offers the exact same Flag/Clear
  action the admin's integrity table uses (promptFlagDialog()/
  computeAutoFlags() shared verbatim) -- Flag also sets reviewStatus to
  "flagged", Clear sets it to "cleared", matching firestore.rules'
  isStudentReviewer() field allowlist exactly.

questions/{id}/stats/post_test (existing collection, see above) -- the
  Import results screen's "Run post-processing" button now populates this
  AUTOMATICALLY from real examSubmissions data (classic top/bottom ~27%
  item-analysis groups by total score) instead of the admin hand-typing
  six aggregate numbers into renderStatForm() -- same fields, same
  qualityLabel() formula, plus two additive fields (source:"csv_import",
  contestId) -- so the existing "Scored questions" table needed zero
  changes itself to start showing real computed numbers, and can be
  re-run any time (e.g. after fixing a question-column mapping) without
  re-importing the CSV.

teachers/{email}  -- gains isStudentReviewer: boolean (Oct 2026, additive --
  independent of the existing single `role` field, which stays completely
  untouched). One person can be e.g. role:"teacher" AND
  isStudentReviewer:true at the same time -- "one person, two jobs" without
  reworking `role` into an array (that was considered and explicitly
  rejected as higher-risk: it would touch every role check across the app
  -- isAdmin(), isContentTeacher(), isQBLeadOrAdmin(), isExternalReviewerUser,
  isUploaderUser, pickReviewer(), teacherComparisonData(), the Manage
  Teachers role dropdown, firestore.rules -- for one additive need).
  Toggled via a checkbox column in Admin -> Manage teachers -> Teacher
  accounts (`renderTeachersTable()`), `updateDoc(doc(db,"teachers",email),
  {isStudentReviewer})` -- no rules change needed, same "updateDoc merge
  preserves the existing role" reasoning as the inline name-edit feature.
  `isStudentReviewer()` in firestore.rules mirrors `isAdmin()`'s pattern,
  used only to gate examSubmissions' review-only fields (a reviewer can
  update integrityFlags/meritStatus/reviewStatus but nothing else on a
  submission -- they didn't import the data and shouldn't be able to touch
  scores/answers). Global `isStudentReviewerUser` in index.html (set in
  checkTeacherStatus(), alongside isAdminUser/isExternalReviewerUser/
  isUploaderUser) gates a new "Review Students" nav tab, hidden from
  external_reviewer/uploader same as every other tab those two roles don't
  get.

New nav tab "Post Processing" (admin-only, same client-side hide pattern
as the existing Admin tab -- `document.querySelectorAll('[data-tab=
"postproc"]').forEach(b=>b.hidden = !isAdminUser)` in checkTeacherStatus()).
Four inner sections via `postProcTab` state + `renderPostProcessing()`,
ALL FOUR now fully built (Phase 5, the plan's last phase, shipped Oct
2026): Import roster (Phase 1); Import results (Phase 2 --
`renderResultsImport()`/`renderResultsImportBody()`); Student Performance
(Phase 3+5 -- `renderStudentPerformance()`/`renderStudentPerformanceBody()`);
Item Analysis (Phase 2, rebuilt for Phase 5 -- `renderItemAnalysis()`/
`loadItemAnalysis()`/`renderItemAnalysisBody()`).

Student Performance: an admin ticks one or more sittings with imported
results (checkboxes, not a single cascading pick, since "combine all 4
PMC-4 slots" or "PMC-4 + PMC-5 merit" both just mean ticking more boxes),
"Load" fetches examSubmissions for those contestIds in chunks of 30
(Firestore `in` cap -- comfortably above this project's real max of 24 =
6 slots x 4 categories), cached in `ppStudSubs` for the rest of the tab
visit. Shows, in the order the project owner asked for: (1) an integrity
table -- only rows with at least one auto-flag, an existing manual flag,
or an existing exclusion, sorted by flag count -- with the threshold
inputs editable right above it and applied live via the SAME
`computeAutoFlags()` results import already uses (no reimport, no
Firestore write unless "Save as default thresholds" is clicked); each
row's Flag/Clear action writes `examSubmissions.integrityFlags.manual`/
`meritStatus` directly (matches firestore.rules' `isStudentReviewer()`
field allowlist exactly -- the Review Students tab's own Flag/Clear
writes through the exact same two fields); a checkbox per row plus
"Assign checked to reviewers" sends the ticked students through
`assignSubmissionsToReviewers()` (see the `reviewAssignments` entry
above) and is how students actually end up in someone's Review Students
tab; (2) Phase 5 additions, both pure read-only computations over the
already-loaded `ppStudSubs` (no new Firestore reads/writes) -- a score-
distribution histogram (`simpleBarSvg()`, bucketed by `scorePercentage`
in 10-point bands rather than raw score, since raw scores aren't
comparable once sittings with different total marks are combined) and a
"Top N performers — question breakdown" table (N capped at 20, not every
loaded submission, to keep the DOM light at real scale): of the top-N
non-excluded students by score, what % got each question right, sorted
worst-first so a question even strong students are missing stands out;
(3) a full merit list (score desc, excluded rows greyed out and skipped
in rank numbering, not deleted or hidden) with a CSV export
(`exportMeritListCsv()`, same Blob/`<a download>` pattern
`exportAllData()` already uses).

Item Analysis was REWRITTEN for Phase 5, not just extended: it now ticks
sittings the same multi-select way Student Performance does (own state,
`ppItemSelectedIds`/`ppItemSubs`), and computes p-value/discrimination/
quality LIVE in the browser from whichever sitting(s) are loaded, instead
of reading the stored `questions/{id}/stats/post_test` doc the way it did
through Phase 2. This is what makes "combine across slots" possible: tick
several sittings a question was reused across and its attempts/correct/
top/bottom pool together client-side before p/d is computed -- read-only,
nothing written to Firestore, so it does NOT disturb the stored
`post_test` docs "Run post-processing" (Import results tab) still writes,
which the pre-existing Admin "Scored questions" table still reads exactly
as before. Below the per-question table: two roll-up bar charts (average
discrimination by skill, average p-value by difficulty tier) and a plain
HTML skill x difficulty pivot table of average discrimination -- all
three derived from the same live-computed rows, no extra Firestore reads.
Known tradeoff, inherited from the identical choice already accepted for
Student Performance's combined merit list: when sittings with different
question sets are combined, a question only in some of them draws its
top/bottom-27% counts from whichever pooled-rank students happen to have
answered it, which can be a small/noisy sample -- not a bug, just how
combining differently-composed papers works.

`parseCsv(text)`/`findColIndex(header, candidates)` (roster) and
`parseResultsHeader(header)` (results -- label-based, not fixed-offset,
detection of every repeating Quilgo question-column block) are the
reusable CSV-shape-detection pieces, both verified directly against the
real Quilgo export file in this repo. Import results still uses the
single-sitting cascading category/day/slot picker
(`resolveContestPicker()`/`contestPickerHtml()`, factored out of the
pattern `renderQuilgo()` already used for the Upload tab) on its own
`ppResLevel/Day/Slot/ContestId` state -- only Item Analysis moved to the
multi-select pattern. `qualityLabel()` and the `questions/{id}/stats/
post_test` write shape are shared verbatim with the pre-existing manual
`renderStatForm()` entry path -- the Admin tab's "Scored questions" table
doesn't care which path populated a question's stats, and nothing about
Phase 5 changes what that path writes.

activityLog/{entryId}    -- admin-only audit trail (Admin tab's "Activity Log")
  type, summary, targetId, actorEmail, actorName, createdAt
  -- append-only (rules block update/delete entirely); any signed-in teacher
  -- can write an entry describing an action they just took (via the
  -- fire-and-forget logActivity() helper in index.html), but only admins
  -- can read the collection back. Separate from the Bank tab's "Recently
  -- posted" panel, which is the teacher-facing equivalent and just reads
  -- the existing `questions` list rather than a dedicated collection.
```

Filtering in the UI (level, type, difficulty, status, unit, search) is done **client-side** over the full `questions` collection (subscribed via `onSnapshot`, ordered by `createdAt desc`, capped at 500) — deliberately not server-side compound queries, since the dataset is small (a school's worth of exam questions, not a large-scale product).

**Bank tab "Used in" filter (Oct 2026, `#f-usedin`, real request)**: a new `filters.usedIn` ("" | "used" | "unused") checks the EXISTING `usedIn` array field directly (`(q.usedIn||[]).length>0`) -- no new data, no new write path, just a filter over a field every question already carries. Lets an admin/teacher isolate exactly which locked questions still haven't been placed in any contest yet ("Not used yet" -- the backlog worth prioritizing for the next session build) versus ones already spoken for ("Used in a contest"). Same dedicated-listener pattern as `#f-book`/`#f-mine`/the date inputs (not the generic `["level","type",...]` loop, since its id (`f-usedin`, lowercase) doesn't match the camelCase `usedIn` filter key the generic loop's `document.getElementById("f-"+k)` lookup would need). Shows as a normal removable chip ("Used in a contest" / "Not used yet") and resets with "Clear all" like every other filter.

**Contests tab "Question usage" counter (Oct 2026, `renderContests()`, real request: "need to check total count of question populated to contest and how many left")**: a new "Question usage" section at the very top of the Contests tab, above the Sessions table, counting over `sessionEligibleQuestions()` -- the SAME contest-ready pool (locked/uploaded/reviewed-OK) a contest or session can actually be built from, not every draft in the bank, since a draft was never going to be "populated" into a contest anyway. Three stat tiles (contest-ready total / already in a contest / not used yet, same `usedIn.length>0` check the Bank tab's own "Used in" filter above uses) plus a per-PMC-category breakdown table, so an admin can tell at a glance whether there's still a real backlog worth running "Add more now" or a new session over, both overall and for one specific category. Pure read-only computation over already-subscribed `questions` -- no new Firestore field, no write path. Gated behind `dataReady.questions` (shows `loadingState()` until the subscription's first snapshot lands) so it never flashes a misleading "0" while loading, same pattern `renderBank()`/`renderActivityFeed()` already use.

**Real bug in that same counter, fixed the same day it shipped**: the three overall stat tiles (`totalEligible`/`totalUsed`/`totalLeft`) were originally computed by SUMMING the per-category table's own `rows` (`rows.reduce((s,r)=>s+r.total,0)`), not from `eligible` directly. `q.level` is an array and a question CAN legitimately be tagged for more than one PMC category (e.g. both PMC-6 and PMC-7) -- each per-category row correctly counts that question once (it genuinely is contest-ready for that category), but summing the rows then counted it AGAIN for every extra category it's tagged with, inflating the overall tiles past the Contests tab's own per-category table and past Admin & Analytics' independently-computed Locked/Reviewed count (real report: Contests showed "551 Contest-ready" while Admin & Analytics showed "545 Locked" + "0 Reviewed (awaiting lock)" for the exact same underlying data). Fixed by computing the three overall numbers straight from `eligible` (a deduplicated array) instead of from the row sums: `totalEligible = eligible.length`, `totalUsed = eligible.filter(q=>(q.usedIn||[]).length>0).length`. The per-category `rows` themselves were never wrong and are unchanged -- only the overall aggregation was. A conditional hint now appears under the table (`eligible.some(q=>(q.level||[]).length>1)`) explaining that the rows can legitimately add up to more than the overall tiles when multi-level questions exist, so a future admin manually adding up the rows doesn't mistake that for the same bug recurring.

**The Bank tab's search box (`#f-q`) used to lose focus after every single character typed** (real bug report, fixed Oct 2026) — `renderBank()`'s `"input"` listener calls `renderBank()` on every keystroke, and `renderBank()` does a full `main.innerHTML = ...` rebuild of the whole tab, which destroys and recreates `#f-q` as a brand-new DOM node each time; browsers don't preserve `document.activeElement` across an `innerHTML` replacement, so typing a second character required clicking back into the box first. Fixed by capturing `wasSearchFocused`/`searchSelStart`/`searchSelEnd` from `document.activeElement` right before the `innerHTML` reassignment, then re-querying `#f-q` on the new DOM and calling `.focus()`/`.setSelectionRange()` on it at the very end of `renderBank()`. The session builder's chapter-total inputs had the identical bug for the identical reason — see the `contestSessions` entry above for that fix (and a real wrinkle it hit that this one didn't: those are `type="number"` inputs, which throw if `setSelectionRange()` is actually called on them).

The Bank tab's status filter (`#f-status`) is driven by `BANK_STATUS_FILTERS`, not `STATUSES` directly (Oct 2026) — it's the same four raw status values PLUS one derived "Reviewed — ready to lock" option (`matchesStatusFilter(q, "reviewed")` → `q.status==="in_review" && q.peerReview?.outcome==="agree"`), so admins/QB Leads can isolate exactly the subset of in-review questions a reviewer already agreed with and is just waiting on a lock. This is additive: the plain "In Review" filter option and every status-pill quick-filter (clicking a card's own status pill) still match ALL `in_review` questions regardless of review outcome, exactly as before — `STATUSES` itself (used by the editor's actual Status field and card status pills) is untouched.

The `Download as image…` affordance aside, `renderDrawerBody()`'s peer-review summary card and the editor's "disagree" callout both surface the specific `REVIEW_FLAGS` label (e.g. "Ambiguous wording") instead of a generic "Disagrees" — look up `REVIEW_FLAGS.find(f=>f.v===q.peerReview.issueFlag)?.short` if touching that copy.

Images (question figure + per-option images) are stored **inline on the Firestore document as compressed JPEG data-URLs**, not in Firebase Storage — a deliberate choice to stay on the free Spark plan (Storage now requires Blaze billing even for free-tier usage). `fileToCompressedDataUrl()` in `index.html` resizes/compresses client-side before writing, with a soft ~250KB-per-image budget so a question with several option images stays under Firestore's 1MB/doc cap. The Print/Export view can also shuffle each question's option order per printout (anti-copying) — grading stays correct either way because correctness is tracked by `correctOptionId`, never by array position.

**`questionPreviewHtml()`'s `revealAnswer` defaults to `false` — do not change this back to `true`.** Fixed Oct 2026 after a real bug report: this shared box backs BOTH the drawer's "Final preview" (labeled "exactly what Download as image produces") and the actual image `downloadQuestionImage()` exports for Quilgo upload into the live exam, so a `✓` marked next to the correct option here was baked directly into the exam image itself, visible to every student. No current caller needs the correct option marked inline — the Contests print view's separate Answer Key section and `openReviewForm()`'s own post-reveal markup already cover every legitimate "show me the answer" need without touching this shared box, and `includeAnswer`'s separate boxed "Answer" section (still off by default, unrelated to this flag) remains available for a future caller that explicitly wants one. If a new feature genuinely needs the correct option marked inline in this specific box, pass `revealAnswer:true` at that one call site — never flip the default, since the drawer preview and the exported image must stay exam-safe by default.

**MathJax output mode is SVG (`tex-svg.js`), not the CHTML combo (`tex-mml-chtml.js`) — do not switch this back.** Fixed Oct 2026 after a real bug report of equations rendering garbled/doubled in downloaded images: html2canvas cannot reliably capture MathJax's rendered output directly (confirmed by testing — the live on-page rendering was pixel-perfect; only an html2canvas-captured canvas ghosted every equation, with CHTML and SVG output alike, regardless of `scale`/`letterRendering`/`foreignObjectRendering` options). The actual fix is `flattenMathToImages()` in `index.html`, called in `downloadQuestionImage()` right after `MathJax.typesetPromise()` and before `html2canvas()`: it walks every rendered `mjx-container svg`, serializes it to a data-URL, and replaces the container with a plain `<img>` — html2canvas draws a plain image via `drawImage()` instead of trying (and failing) to re-interpret MathJax's deeply-nested inline layout itself. This needs real `<svg>` elements to serialize, which is why the output mode had to move off CHTML (font-glyph-based, no equivalent `<svg>` per expression) to SVG. Separately, a multi-line `commonEquation` (a teacher pressing Enter between several equations) used to get wrapped as one `$$...$$` block — MathJax has no concept of a bare newline as a line break in math mode, so every line ran together with no separation, compounding the garbled look. `commonEquationHtml()` now splits on newlines and gives each non-empty line its own `$$...$$` block; use it (not a raw `$$${commonEquation}$$` wrap) at all three render sites (editor live preview, `questionPreviewHtml()`, Contests print view) if this is ever touched again.

**`.overlay`/`.drawer` are now a centered modal dialog, not a right-edge sliding side panel.** Changed Oct 2026 after real feedback: the old `.overlay{ justify-content:flex-end }` + `.drawer{ height:100vh }` pattern (1) left too little width for the question "Final preview" (whose whole point is to show exactly what gets downloaded/exported) to render at a readable size, and (2) `confirmDialog()` reuses the same `.overlay` for small popups like "Delete this question?", which were getting shoved to the screen's right edge along with it instead of appearing as a small centered rectangle. `.overlay` is now `inset:0` with `align-items:center; justify-content:center`; `.drawer` dropped `height:100vh` for `max-height:88vh` (scrolls internally if content overflows) and widened from `min(560px,100vw)` to `min(720px,94vw)` (`.drawer.wide` stays `min(980px,94vw)`, just swapped `100vw`→`94vw` for consistent edge breathing room). `.editor-page` (the full-page question editor, a deliberately different full-screen pattern for a multi-step form) is untouched. Every caller of `.overlay`/`.drawer`/`confirmDialog()` picked up the new centered behavior automatically — no call-site changes needed, including for the External Reviewer role, which goes through the exact same `renderDrawer()`/`renderDrawerBody()` path as everyone else, so it gets the same centered, exam-accurate preview too.

**Long admin tables are now collapsed by default behind `<details class="records-details">`, not rendered open inline.** Added Oct 2026 after a real report that "Pending reviews" alone (191 rows at the time) made the Admin & Analytics page unusably long. Wrapped: Pending reviews, Curriculum's "Added entries" table, Scored questions, and Activity log (all closed by default) — Manage teachers' "Teacher accounts" table uses the same component but stays `open` by default since it's checked often right after creating/editing an account. `.records-details` already existed (the Assignment tab's "All assignment records" used it first) so no new CSS was needed, just reuse. Async population (`subscribeActivityLog()`, `loadAllStats()`, the teachers `onSnapshot`) still works correctly into a closed `<details>`'s content — `innerHTML` writes don't care about open/closed state, only visibility does.

**A brand-new question now defaults to a 3-column options layout, not 2** (Oct 2026, `openForm()`, real request) — `optionsLayoutState = existing ? (existing.optionsLayout || 2) : 3`. Scoped specifically to a NEW question (`existing` is null); re-opening an OLD question that predates the `optionsLayout` field still falls back to the original 2-column default, so this change doesn't retroactively alter how any already-saved question displays — only what a fresh one starts as. Still freely changeable per-question via the existing "1 column"/"2 columns"/"3 columns"/"4 columns" buttons in the editor.

**Teacher names can now be edited after account creation** (new `[data-edit-name]`/inline `<input>` in `renderTeachersTable()`, Admin → Manage teachers → Teacher accounts) — previously `name` could only ever be set once, by typing it into "Full name" at `addTeacher()` time; an account created with that field left blank (or from before it existed) had no way to fix it afterward, so every `t.name||t.email` fallback across the app (Assignment Kanban column headers, the Team/By-teacher chart labels, reassign dropdowns) permanently showed the raw email instead of a name. Click the ✎ next to a name to edit inline; `updateDoc(doc(db,"teachers",email), {name})` — no rules change needed, the existing `teachers/{email}` update rule already allows an admin to write any field as long as `role` stays valid, which an `updateDoc` merge preserves automatically.

**Duplicate question (Nov 2026, real request: "if teacher want to duplicate his question and he changes/modify it ... will also help teacher to build new more powerful question")** — a "⧉ Duplicate" button on every Bank-tab card (`cardHtml()`, hidden only for `isExternalReviewerUser`/`isUploaderUser`, same gate as "+ New Question") and in the drawer's status row (hidden only for `isUploaderUser` — the drawer is never reachable by an external reviewer's own `isExternalReviewerUser` branch in the first place, which shows just "Download as image…"), available even on a **locked** question — duplicating a locked question to build a variant without touching the original was an explicit use case. `duplicateQuestion(q)` builds a plain-object copy of `q`'s content (title gets a " (Copy)" suffix) with every lifecycle-specific field reset — `status:"draft"`, `peerReview:null`, `usedIn:[]`, `usageHistory:[]`, `likes:[]`, `editHistory:[]` — and `authorEmail`/`authorName`/`createdAt`/`updatedAt` left `undefined` entirely (not copied from the original) so `openForm()`'s own existing `existing?.authorEmail || currentUser.email`-style fallbacks stamp the copy as a fresh question by whoever duplicated it, not the original author. Critically, the copy object has **no `.id`** (`delete copy.id`) — this is what makes `openForm()` treat it as a brand-new question on save rather than overwriting the original. That only works because of one matching one-line fix: `openForm()`'s `isEdit` flag changed from `const isEdit = !!existing;` to `const isEdit = !!existing?.id;` — every other `existing?.xxx` read in the editor already used optional chaining and works identically whether or not `.id` is present (confirmed by auditing every `existing.`/`existing?.` site in `openForm()`), and the two genuinely `.id`-dependent spots (the save handler's update-vs-create branch, and the edit-mode-only comments fetch) were already gated behind `isEdit`, so a duplicate correctly flows through `addDoc` (create) instead of `updateDoc(doc(db,"questions",existing.id), ...)` with an `undefined` id. `getQuestionOptions(existing||{}).map(o=>({...o}))` already builds its own independent per-option array/object copies regardless of what's passed in, so the duplicate's `options` (including any option images) carry over safely with no extra cloning needed on the duplicate side.

**Option images are now resizable, and bigger by default (Nov 2026, real report: "in option image there is no option to resize image and image size are too small")** — every option-image render site used to hardcode a tiny pixel HEIGHT (20-34px, varying slightly by call site, with no teacher control at all) left over from when option images were only ever meant for a plain checkmark/icon, not anything with real detail (a diagram, a shape, a fraction bar). Each option in `options[]` now carries an optional `imageWidth` (px) alongside `image`, defaulting to the new `DEFAULT_OPTION_IMAGE_WIDTH = 90` constant for any option saved before this field existed. The editor's option row (`renderOptionRows()`) shows a "−"/px-label/"+" control next to the thumbnail once an image is attached (clamped 30–400px, ±10px per click, same shape as the question figure's own `graphicImageWidth` shrink/grow buttons) — uploading a new image seeds it at the default, removing the image clears `imageWidth` back to `null` too. `optionImgTag(o, label)` is the one shared helper every render site now calls to build an option's `<img>` tag from `o.image`/`o.imageWidth` — the editor's live preview, `questionPreviewHtml()` (the shared box backing the drawer's "Final preview" AND the actual downloaded/uploaded exam image), `openConfirmPopup()`'s "Marked correct" summary, `openReviewForm()`'s blind-answer step, and the Contests print view all go through it, so they can never drift back out of sync on sizing. `backup-viewer.html` got the identical `DEFAULT_OPTION_IMAGE_WIDTH`/`optionImgTag()` ported in by hand (per its own "kept in sync manually" note below) so a resized option image still renders and downloads correctly during an outage.

**Real bug fixed Nov 2026, deep audit of every assignment-progress aggregate ("it shows 184 of 54 assigned -- actually 54 are assigned, it's counting from previous assignment")**: the per-chapter round-scoping fix from Oct 2026 (`assignmentWindowFor()`/`countByStatus(..., assignment)`, see above) was correct for every CALL SITE that already threaded a specific assignment doc through -- but several AGGREGATE views still iterated `assignments.forEach(a=>...)` directly and SUMMED a teacher's target/progress across every doc that ever quotas them for a chapter, instead of only the current one. Since "+ Start new round" deliberately creates a brand-new doc without touching the old one (by design -- that's what keeps the old round's own history/window intact), an old, already-superseded round's quota entry was still sitting in Firestore to be summed by anyone who didn't explicitly dedupe -- a chapter reassigned across 2 rounds (round 1 target 130, round 2 target 54) showed as "184 of 54" wherever an aggregate summed raw instead of picking only the latest entry. Root-caused by a direct Node simulation reproducing the exact scenario (round 1: 130 target, 80 finalized before the round-2 doc existed; round 2: 54 target, 20 finalized after) -- confirmed the buggy raw sum gives 184 while the fix gives the correct 54/20.

Fixed with one new canonical function, `currentAssignmentEntries()` (next to `assignmentWindowFor()`): for every (teacher, level, chapter) combination that has ever carried a quota, across every assignment doc ever saved, keeps only the ONE entry from the latest-created (`createdAt`) doc that still quotas it to that teacher -- `{email, level, unit, assignment, raw, target}`, target already resolved via `resolveQuotaEntry()`. This is now THE one place any aggregate sources its target/count from. Every aggregate that used to sum `assignments`/`.quotas` raw was rewritten to go through it instead, so "current round only" can't be forgotten again at a future call site:
  - `myAssignedChapters()` -- now one entry per (level, unit) via `currentAssignmentEntries()`, not one per assignment doc. This also fixed a SECOND real bug it uncovered: `target` used to be the raw quota value (sometimes a `{target,medium,hard,very_hard}` custom-split object), and several readers (`myAssignedByLevel()`, the off-task warning, the editor's balance-hint text) used `m.target` directly in arithmetic/string interpolation without resolving it first -- broken (`NaN` / `"[object Object]"`) for any chapter with a custom split. `currentAssignmentEntries()` always resolves to a plain number, so this is fixed as a side effect with zero changes needed at those downstream call sites.
  - `teacherQuotaTargets()` / `teacherComparisonData()` -- the Team/By-teacher comparison chart (Bank tab rail + Admin & Analytics) now sums `draft`/`inReview`/`reviewed`/`done` from the SAME round-scoped `countByStatus(..., assignment)` every per-chapter progress card already uses, per currently-assigned chapter, instead of raw lifetime `questions.filter(authorEmail===...)` -- that lifetime count kept climbing forever across rounds while `target` (summed, also buggy) at least sometimes reset, producing the exact "184 of 54" mismatch shape. A teacher with nothing currently assigned now correctly shows 0, matching a fresh round always starting at 0. `reviewsDone` (peer-review completions) is deliberately left as a lifetime count -- review assignment isn't quota'd per round the way authoring is, it's balanced against a lifetime fairness cap (`reviewCapFor()`, which now also inherits the fix via `teacherQuotaTargets()`).
  - `renderWorkload()`'s admin "Workload dashboard" `byLevel` aggregate (stat tiles, "Progress by level" bar chart, "Overall status" donut) -- same dedup.
  - `renderLevelRoster()` (Assignment tab, "who's working on it" per-level roster, the literal `${done}/${target}` display the "184 of 54" report was almost certainly looking at) -- same dedup.
  - `teacherDifficultySummary()` (the per-teacher aggregate Medium/Hard/Very-Hard readout in `openTeacherWorkloadDetail()` and the roster's "⚠ uneven difficulty" badge) -- same dedup.
  - `openTeacherWorkloadDetail()`'s own per-chapter row LIST is deliberately NOT deduped -- showing every past round's own row individually is "keeping rounds separate," the thing actually being asked for, not a bug. Each row now carries an `isCurrent` flag (is this row's doc the one `currentAssignmentEntries()` picked for that chapter); current rows render first, anything superseded is tucked into a collapsed "Previous rounds (N) -- superseded, kept for the record" `<details>` with an inline "(previous round, superseded)" label -- so a historical row can never be mistaken for the live one, without deleting or hiding the audit trail. The headline "Difficulty split" summary above the rows is explicitly labeled "current chapters only" now that it's scoped that way.
  - `renderWorkload()`'s personal "My workload" section got the identical active/past split and collapsed history treatment, for the same reason.
  - Verified end-to-end with the same Node-simulation discipline used for the original round-scoping fix: a direct script reproducing the round-1/round-2 scenario above confirms `currentAssignmentEntries()` picks only round 2 (target 54) and `countByStatus()` windows its `done` count to only the 20 questions made after round 2's `createdAt`, matching exactly what the live `index.html` logic does (the simulation is a byte-for-byte copy of the shipped functions' logic, not a reimplementation).

**Figure/option-text is the author's choice, not forced filler -- the editor's OWN live preview and "marked correct" summary no longer show a placeholder "Option A"-style hint once an image has been attached to that option (Nov 2026, real report: "while adding figures/images it should be the author's choice whether he wants to add text or not -- now there's by default text 'A. Option A', it's unnecessary").** This was never saved or exported data -- the actual exam-facing box (`questionPreviewHtml()`, the Contests print view) never had this fallback text to begin with, it only appeared in the editor's own in-progress preview panes (`openForm()`'s live preview, the step-4 confirm popup) as a scaffolding hint for a genuinely-empty option. The fix: that hint now only shows when an option has NEITHER text NOR an image -- `renderRichText(escapeHtml(o.text)) || (o.image ? "" : <hint span>)` at both sites -- so attaching an image and leaving text blank (a valid, already-supported combination; save validation already only requires text OR an image) no longer shows a redundant "Option A" label next to the image in the editor's own preview.

**Real bug fixed Nov 2026 ("why there is error 'couldn't submit review' appears to some teachers while reviewing questions")**: root-caused to a question ending up BOTH `status:"finalized"` (locked) AND `peerReview.outcome:"pending"` at the same time -- a state the normal UI can never produce on its own (locking is gated on `peerReview.outcome==="agree"`, for every role including admin), but which every admin bulk-reassignment tool (`reassignBrokenReviews()` -- the shared core behind `fixSelfAssignedReviews()`/`fixIneligibleAssignedReviews()` -- `shiftReviewsToOthers()`, the drawer's single-question "↻ Reassign to someone else" button, and the Pending Reviews table's per-row "Reassign to…" select) COULD produce: every one of them only ever wrote `peerReview` via `freshPeerReview(...)`, never touching `status`, so reopening a review on a question that happened to already be locked (concretely: a self-assigned review -- see below -- that got "agreed" with itself and was legitimately locked, THEN later caught and reassigned by the self-assigned cleanup) left it stuck in that impossible combination. `pendingReviewsFor()` doesn't check `status` either, so the stuck question still showed up completely normally in the new reviewer's "Review X of N assigned to you" queue, letting them go through the entire review flow -- and then fail at the very last step, since `firestore.rules`' `questions` update rule only allows an admin/QB-lead to touch an already-`"finalized"` question, never a plain `teacher`. The generic `catch(err){ toast("Couldn't submit review"); }` (the one catch in the whole file that didn't include `err.code`, unlike every other one) gave no hint why.

Fixed two ways: (1) all four write sites above now also reopen `status` to `"in_review"` when the question being reassigned is currently `"finalized"`, so this can never be newly created again -- `if(q.status==="finalized") update.status = "in_review";` alongside the `peerReview` write, same guard comment at each site. (2) A new one-time cleanup for anything already stuck in this state before the fix: `lockedWithPendingReview()` (`questions.filter(q=>q.status==="finalized" && q.peerReview?.outcome==="pending")`), surfaced as a third red `.callout.warn` banner at the top of Admin & Analytics (alongside the existing self-assigned/ineligible-reviewer ones, same pattern) with a "Unlock it/all now" button -> `fixLockedWithPendingReview()`, which only touches `status` (back to `"in_review"`) -- the peer-review assignment itself is left exactly as it is. Also, `openReviewForm()`'s own submit catch now includes `err.code` like every other catch in the file, and gives an actionable message specifically when `err.code==="permission-denied"` and the question is locked ("Ask an admin to unlock it — Admin & Analytics will also offer a one-click fix") instead of leaving a reviewer at a dead end if they hit this before an admin runs the cleanup.

**"Round" tagging for questions, round-aware contest/session building, and a Bank-tab filter-bar redesign (Nov 2026, real request: "there is no filter to separate pmc rounds... need to build clearing naming and clear flow... filter bar need some good design").** `questions/{id}` gains `round: string | null` — which PMC round/cycle a question belongs to. `null`/unset means "reusable across every round" (IQ/cross-cutting content, or anything made before this feature existed) and is NEVER excluded by a round filter anywhere that builds a contest — only the Bank tab's own filter treats it as a literal equality match (see below). No new `assignments` field was needed: a question's round is literally the **name** of whichever assignment doc currently covers its chapter for that teacher (`myAssignedChapters()`'s `assignmentName`, itself `currentAssignmentEntries()`'s resolved doc name) — so naming an assignment round well (e.g. "PMC Fall 2026 — Round 2") when you "+ Start new round" is *the whole mechanism*; nothing else needs to be configured. `allRounds()` (next to `allAuthors()`) derives the full list of known round labels live from `questions.map(q=>q.round)`, same zero-maintenance pattern as `allSkills()` — no separate "manage rounds" admin screen.

- **Auto-tagging in the editor**: `openForm()`'s new "Round" field (`id="round-input"` — deliberately NOT `id="f-round"`, since the editor renders into `#modal-root` while `#main`'s Bank-tab filter bar — which now has its own `#f-round` — stays mounted underneath it; `document.getElementById` would silently grab whichever comes first in the DOM (`#main`, since it precedes `#modal-root` in the body) if both shared an id. This is actually a PRE-EXISTING risk the editor's `#f-book`/Bank-tab's `#f-book` already share — out of scope to fix here, but the new Round field was deliberately built not to repeat it) auto-fills from `myAssignedChapters()`'s match for the currently-selected level+chapter (`autoRoundGuess()`), live-recomputed via `maybeAutoFillRound()` whenever a level checkbox or the chapter `<select>` changes — same hook pair `updateDifficultyBalanceHint()` already uses. Stops auto-filling the instant the teacher touches the dropdown themselves (`roundTouched`), and never auto-fills at all when editing an existing question (its round, once set, stays exactly as saved). The guessed round may not exist in `allRounds()` yet (the very first question under a brand-new round) — `maybeAutoFillRound()` adds it as a fresh `<option>` on the fly rather than leaving the select stuck on its default. `duplicateQuestion()` deliberately does NOT carry the original's round forward (`round: undefined` in its reset list) — a duplicate re-derives fresh from whatever round currently covers its chapter, since a duplicate is almost always meant to build a variant for the CURRENT round, not stay frozen to the original's.
- **Contest-building, round-aware**: both the manual picker (`openContestForm`'s `pickerFilters.round`) and the automatic session builder (`openSessionForm`'s single global `round` selector, next to the overlap-mode checkbox, stored on the `contestSessions` doc same as `overlapMode`/`excludedChapters`) got a "Round" filter — default "All rounds" (unchanged, backward-compatible behavior). The eligibility rule everywhere it's applied (`computeSessionBuild()`, `sessionLiveShortfallCounts()`, `sessionChapterBreakdown()`, and the manual picker's `filteredPickerList()`) is the same: `!q.round || q.round===filterRound` — a round-less question (e.g. IQ, if its assignment is never renamed/reassigned each round) is ALWAYS included regardless of which round is picked, so "PMC-4 chapters restricted to Round 2, IQ included either way" falls out naturally from whether a question carries a round tag at all, with no separate per-chapter/per-book round override needed. Each picker row and the Sessions list table also show the question's/session's round so it's visible while choosing, not just filterable.
- **Bank tab's own Round filter** (`#f-round`, added to the generic `["level","type",...]` listener loop since `round` needs no special-casing) is a literal equality match instead — picking "Round 2" shows ONLY Round-2-tagged questions, not round-less ones too (there's a separate explicit "No round (reusable)" option, value `"__none__"`, for browsing untagged content specifically) — this is deliberately different from the contest-builder's "always include reusable" rule, since here the admin/teacher is looking for a SPECIFIC round's content, not asking "what could go in this round's papers."
- **Filter-bar redesign**: Level, Status, Round, and Search stay always visible; Type, Difficulty, Book, Chapter, Sort, Skill, Author, Used-in, date range, and "Only mine" moved into a collapsed `<details class="records-details">` "More filters" section. `moreFiltersActive(filters)` (next to `activeFilterChips()`) derives the `<details>`'s `open` attribute FRESH every render from whether anything inside it is actually set — rather than relying on the browser to remember a manual toggle (which `renderBank()`'s own `innerHTML` rebuild on every keystroke would wipe out anyway, same reasoning as the search-box focus-preservation fix) — so a filter set via a card's quickfilter pill (chapter/skill/type/difficulty) is never left hidden behind a closed panel.
- **One-time backfill for pre-existing questions** (Admin & Analytics, under "Daily limits"): `questionsNeedingRoundBackfill()`/`backfillQuestionRounds(cutoffDate, beforeLabel, afterLabel)` — a cutoff-date form (defaults: `2026-10-29`, `"PMC Fall 2026 – Round 1"`, `"PMC Fall 2026 – Round 2"`, per the project owner's own exact values) labels every question with no round yet by comparing `createdAt` against the cutoff, batched 400/write same as every other bulk-write in this project. Only ever touches a question that doesn't already carry a round, so it's safe to run again later (e.g. a different cutoff for a different slice) without re-labeling anything already set by a prior run, a teacher's manual choice, or the editor's own auto-fill.
- **No `firestore.rules` change needed anywhere in this feature**: `round` is just another ordinary field inside the same full-document `questions` update every other field already goes through (`isContentTeacher()` + the existing status-gating, no per-field allowlist involved) — including the backfill's round-only `batch.update()`, which runs as admin and is already covered by the existing "admin can always edit regardless of status" branch.

**Real bug fixed Nov 2026 ("why its showing three time reviewed ok")**: the "Submit review" button, and separately the drawer's "Post comment" button, had no guard against being triggered more than once for a single intended click — a fast double/triple click (or clicking again because the network felt slow) fired the `async` handler several times in parallel before the first run's effects (closing the modal / clearing the textarea) ever happened. The `updateDoc` for `peerReview` is harmless to repeat (same end state every time), but `addDoc` always creates a brand-new comment document, so N clicks produced N identical auto-posted "✅ Reviewed OK — ready to lock" comments (confirmed by a real screenshot: the exact same comment, same reviewer, same timestamp, three times). Fixed by disabling the button for the duration of the submit (`btn.disabled = true` immediately on click, same "disable + relabel while in flight" pattern `sf-build`/the session builder already used), re-enabled only on failure — a successful submit closes the modal anyway so there's nothing to re-enable. No cleanup tool was added for comments already duplicated this way before the fix — there's currently no UI anywhere to delete a single comment (even though `firestore.rules` already permits an admin to), only a manual Firebase-console delete; worth adding a "Delete comment" admin action if this keeps coming up.

**Admin comment deletion + duplicate-comment cleanup (Nov 2026, direct follow-up to the double-click fix above — "build tool to delete duplicate")**: there was previously NO UI anywhere to delete a single comment, even for admins, despite `firestore.rules` already permitting it (`allow update, delete: if isAdmin();` on `questions/{id}/comments/{commentId}`). `renderDrawerBody()` now shows a small 🗑 button on every comment, admin-only, next to the timestamp (`data-delete-comment`, a plain `deleteDoc()` with a confirm prompt) — works on any comment, not just a duplicate one. On top of that, the drawer auto-detects duplicates in THIS question's own thread: any comment that's an exact repeat (same `authorEmail`, `text`, and `kind`) of the one immediately before it, posted within 5 minutes — precisely the shape the double-click bug produced — surfaces as a callout right above the comment list ("⚠ N duplicate comments found") with a one-click "Remove duplicates" button that deletes every flagged copy and always keeps the first/original. Detection is pairwise-adjacent (compares each comment only to the one right before it in the already-chronological `_comments` list), which correctly handles a run of 3+ identical copies (flags all but the first) without needing an all-pairs comparison. Scoped to one question's own thread, not a bank-wide sweep — the report was about one specific question, and `_comments` is already a live per-question subscription with no extra reads needed; a global `collectionGroup("comments")` sweep would be the natural next step if duplicates turn up on more than a handful of questions.

**Real bug fixed Nov 2026 ("spatial reasoning is written more then once why")**: `allCurriculum()`'s merge of `curriculumExtra` "chapter" docs never deduplicated by `code` -- nothing stopped more than one doc sharing the same chapter code from existing (e.g. "+ Add chapter" clicked more than once for the same topic), and each one got pushed as its OWN row. Every reader of `chaptersForLevel()`/`allCurriculum()` (the session builder's "Advanced" chapter table, the editor's chapter dropdown, the Curriculum Map tab) then showed the same chapter N times over instead of once -- the project already knew about this class of problem (see `excludedChapters`' own note above about "several duplicate custom entries... with no way to exclude the extras"), but the fix was always meant to be a cleanup of the underlying docs, which never actually happened. Fixed at the merge itself instead of relying on manual cleanup: a later "chapter" doc sharing an already-seen `code` now merges its `subtopics` into the FIRST entry (non-lossy -- two admins may have typed different subtopic lists for what's logically "the same" chapter) rather than being pushed as a second row. This fixes the display everywhere at once, permanently, regardless of how many duplicate docs exist or get added later by mistake. The redundant underlying `curriculumExtra` docs themselves are untouched (still removable one at a time via Admin → Curriculum → Added entries if you want the collection itself tidied up) -- only how they're MERGED for display/building changed, which is what the report was actually about.

**Session-builder shortfall diagnostics now call out when relaxing the Round filter would actually help (Nov 2026, real request: "if questions are not complete in any specific topic ask to pick from previous round or other book or wait")**: `sessionLiveShortfallCounts(session)` now returns `{counts, extraCounts}` instead of a bare counts map -- `extraCounts` is the same per-(chapter,difficulty) tally but over questions tagged for a DIFFERENT round than the session's own, so the difference between the two numbers answers "would relaxing the round filter actually unlock anything here, or is the real gap that no matching question exists in ANY round yet?" directly, instead of leaving an admin to guess. `openSessionResultsView()`'s "Short: ..." line now appends "(+N more in other rounds)" per cell when relevant, and its guidance text branches three ways: eligible-but-unplaced (click "Add more now"), none-in-this-round-but-some-elsewhere (same button, see below), or genuinely none anywhere (go write one). `sessionFillDraft(session)` is the actual lever: called right before EITHER "Add more now" entry point (the Sessions-list row and the results view's own button) builds, it checks whether relaxing the round would help and, if so, asks via `confirmDialog()` whether to fill using ALL rounds just this once -- the session's own STORED `round` setting is never changed by this (the draft with `round:null` is only ever passed to `computeSessionBuild()`, never to `commitSessionBuild()`, which always gets the real, unmodified `session` so its configured round survives for the next build). Declining the prompt (or there being nothing to gain from it) builds exactly as before, no behavior change for anyone who never uses the Round filter.

**Confirmed already working, no change needed ("IQ questions are common among all 4 categories... added randomly to all pmc categories even if repeated no issue")**: a question's eligibility for a given PMC category's contest/session build is driven entirely by its OWN `level[]` tags (set via the editor's level checkboxes, independent per question) -- a teacher ticking all four PMC-4/5/6/7 boxes on one IQ question makes it eligible for every category's build. Cross-category reuse of the SAME question was already explicitly unrestricted (`overlapMode`/`usedThisSession` is scoped to one session's OWN placements -- a different PMC category always gets its own separate `contestSessions` doc, so a question placed in PMC-4's session is still freely eligible for PMC-5's). If IQ content isn't showing up under every category, check that (1) the IQ book's own `levels` field (Admin → Curriculum) actually lists all four categories, since that's what makes its chapters selectable in the editor for each one, and (2) individual IQ questions are actually tagged with all the levels they're meant to serve, not just one.

**Real bug fixed Nov 2026 ("when i type 12 in total column it writes 21")**: the session builder's per-chapter `data-sf-chtotal` total field was `type="number"`, and `type="number"` inputs don't support `selectionStart`/`selectionEnd`/`setSelectionRange()` at all (Chrome throws `InvalidStateError`) -- the EXISTING focus-preservation code (`renderCategoryPanel()` rebuilds its `innerHTML` on every keystroke, same reasoning as the Bank search box's own focus-loss fix) already captured `selectionStart`/`selectionEnd` before the rebuild and tried to restore them after, but for this field they were always `null`, so only `.focus()` ever ran -- and a bare `.focus()` on a freshly-created node can land the caret at the START of the value rather than where it actually was. Typing "1" then "2" landed the "2" BEFORE the "1" instead of after it, producing "21" instead of "12". Fixed by switching the field to `type="text" inputmode="numeric" pattern="[0-9]*"` (keeps the numeric keypad on mobile; `parseInt(inp.value,10)||0` in its own "input" handler already coerces anything else typed to a sane number) -- text inputs fully support selection APIs, so the SAME existing restore code now actually runs and keeps the cursor exactly where it was, with zero other changes needed. Audited every other `type="number"` input in the file for the same risk (re-rendering its own container on every keystroke) -- confirmed none of the others do (`data-split-medium/hard/veryhard` and `data-chapter-count` only update in-memory state on `input`, with no live re-render until a separate Save/Build click), so this was the only one actually exposed to the bug.

**Real bug fixed Nov 2026 ("after refresh or coming back... always takes to question bank tab")**: `currentTab` was a plain in-memory variable, hardcoded to `"bank"`, with nothing ever persisting it -- every full page reload (or just reopening the tab later) lost whatever tab you were actually on. Fixed with `localStorage` (`"pmcqb-last-tab"`): `switchTab()` now saves the tab on every change, and `currentTab`'s own initialization reads it back, validated against a canonical `VALID_TABS` list (so a stale/future tab name can never leave `currentTab` pointing at something `renderTab()`'s if/else chain doesn't handle, which would otherwise silently render nothing instead of falling back to Bank). Safe for restricted roles too -- `enforceTabForRole()`, called at the top of EVERY `renderTab()`, already corrects `currentTab` back to whatever a role is confined to (uploader → quilgo, dedicated student_reviewer → reviewstudents, external reviewer → bank) regardless of what was restored, and `checkTeacherStatus()`'s own role-specific overrides for uploader/student_reviewer run before this even matters. One thing the restore uncovered: the nav's "active" highlight was hardcoded onto the Bank button in the static HTML skeleton -- harmless while `currentTab` really did always start as `"bank"`, but now that it can start as something else, `checkTeacherStatus()` explicitly syncs the sidebar/tabbar's active state to match right before the first render, the same toggle `switchTab()` already does on every later click.

**Real bug fixed Nov 2026, immediately after the round-relaxation prompt shipped ("it says it will add from previous round while i have locked more in round 2")**: `sessionFillDraft()`'s trigger condition was too broad -- it prompted "fill using all rounds?" whenever `extraCounts` had ANY total above zero across the WHOLE session, regardless of whether that content was for a cell that was even still short, or whether the admin had just locked enough SAME-round content to cover it already. Locking a fresh batch of matching Round-2 questions and clicking "Add more now" could still get interrupted by an unwanted prompt, because some unrelated chapter/difficulty combination happened to have leftover cross-round content sitting around. Fixed to only check the SPECIFIC cells this session's own `shortfalls` list says are still empty, and only count a cell as "cross-round would help" when its same-round count (`counts[k]`) is genuinely `0` -- if what was just locked already covers every short cell, `wouldHelp` is false and the build proceeds immediately with no prompt at all, exactly like a plain "Add more now" always worked before the Round filter existed. Verified with a direct simulation of all three shapes: enough same-round content now locked (no prompt), a genuine same-round gap with cross-round content available (prompts), and cross-round content existing only for an unrelated, already-covered cell (no prompt -- this is exactly the scenario the old, too-broad check would have wrongly fired on).

**Clarified, not a bug (Nov 2026, real report: "later i locked around 100 and still it says 36/60")**: confirmed via direct follow-up that locking more questions was never expected to auto-fill a pending session by itself -- that's by design, since silently rewriting a live contest paper the moment someone locks an unrelated question elsewhere would be a surprising, hard-to-predict side effect for exam content specifically. "Add more now" has always been the explicit, deliberate trigger. What WAS a real gap: nothing showed that new content had become eligible in the meantime, so a pending session could look permanently stuck right after locking a batch that would, in fact, fill it. The Sessions list (`renderContests()`) now computes a live `readyCount` per pending session -- the same `sessionLiveShortfallCounts(s).counts` the results view already uses, checked against that session's own still-short cells -- and shows a "⚡ N ready to add" badge next to its status pill when positive, with "Add more now" switching to a primary (highlighted) button at the same time. This is read-only/reactive, never writes anything itself -- the admin still has to click to actually fill, same as always; it just stops the Sessions list from looking frozen when it isn't.

**Deep audit of the authoring/review numbers pipeline, Nov 2026 (real report: "ahmed sohail is shown in his dash 5 in review while at admin end 100% locked... also ahmed sohail is show in dashboard returned question from round 1 however round 1 is locked closed earlier")**: root-caused to the SAME class of bug as the earlier "184 of 54" fix, just in a spot that fix didn't reach. `renderInsightsRail()`'s "Your questions" donut (the Bank tab rail's own personal dashboard) computed its draft/reviewed/inReview/done straight off `mine` -- every question that teacher has EVER authored, lifetime, every round -- while the "Your assignments" bars directly above it and the "Team" chart directly below it, on the exact same dashboard, both already went through the round-scoped `myAssignedByLevel()`/`teacherComparisonData()`. Three different scopes on one screen meant a teacher who was genuinely 100% done with their CURRENT round's assignment (correctly reflected in Team comparison and Assignment → Workload) could still see a nonzero "in review" count in their own "Your questions" donut, left over from an older, already-closed round that was never actually resolved. Fixed by having the donut reuse the exact same `teacherComparisonData()` row the Team chart already computes (and already needed to call for `leaderboard` right below it) -- one shared source for both numbers now, so a future change to the round-scoping logic can't make them disagree with each other again; the donut's own total was also switched from `mine.length` (lifetime count) to `done+reviewed+inReview+draft` (the matching round-scoped total) so the percentages stay internally consistent.

The "Sent back — needs your fix" card had the identical root cause, plus a second real gap: it listed EVERY flagged question an author has ever had, forever, with no indication of which round it was even from -- a genuinely-unresolved flag from a round whose exam already happened looked identical to one from the teacher's current, active work. Fixed by splitting on `myCurrentRounds` (every round name `myAssignedChapters()` currently resolves to for that teacher, the same per-chapter "which round is this, right now" lookup the assignment widgets already use): a flagged question is "current" if it has no round at all (round-less is always "current" by the same reusable-content rule used everywhere else) or its round is still one of those; anything else is from a superseded round. Current ones keep the prominent red card exactly as before; anything older is still fully shown -- never silently hidden, it's real unresolved history someone may still want to know about -- just folded into a closed-by-default "From earlier, already-superseded rounds (N)" `<details>` underneath instead of competing for attention with what's actually actionable today. Each row in both sections now also shows its round label inline.

Separately, confirmed the Admin & Analytics top-of-page stat tiles (Draft/In Review/Reviewed/Locked/Uploaded/Total) are correctly NOT round-scoped -- they're meant as "the whole bank's current state across all time," which an admin genuinely needs unfiltered (the "Pending reviews"/self-assigned/ineligible-reviewer cleanup tools all need to see and act on EVERY stale pending review regardless of round, not just this round's). Rather than changing their scope, added an explicit hint explaining this distinction right above them, and a matching note on "Team comparison" clarifying THAT section is the round-scoped one to check for "is this round actually done." The "Pending reviews" table also gained a Round column so a stale, old-round pending review is now visible and identifiable at a glance instead of blending in with current ones.

**`effectiveRound(q)` -- "the round whose archive a question belongs to" redesign, Nov 2026 (real report, with a screenshot: a question backfilled as "PMC Fall 2026 – Round 1" was still being reviewed/flagged in November, well after Round 2's own assignment took over that chapter -- "round 1 is locked closed earlier... how however nothing was left for review").** The stored `round` field (set once, at authoring/backfill time) is a fixed historical fact and was never meant to silently change -- but reading it LITERALLY for an UNRESOLVED question meant a question drafted just before a Round-2 assignment existed stayed looking like permanently-abandoned "Round 1 debt" forever, even while it was actively being fixed and re-reviewed as current work. `effectiveRound(q)` (next to `allRounds()`) is the fix, and is now THE function every round-aware FILTER/GROUPING in the app goes through instead of reading `q.round` directly:
  - If the question is LOCKED (`finalized`/`uploaded`), it's settled -- returns the stored `round`, exactly as before, forever.
  - Otherwise (still `draft`/`in_review`, any `peerReview` outcome including `pending`/`agree`/`disagree`), it's live, ongoing work -- returns whichever round's assignment CURRENTLY covers that question's own chapter, for its own AUTHOR specifically (`currentAssignmentEntries()`, author-scoped, not whoever happens to have it open -- an admin fixing someone else's flagged question must not get a guess based on the ADMIN's own assignments). Falls back to the stored `round` only if that chapter isn't currently assigned to the author at all (a genuinely orphaned case).
  - Applied everywhere a question's round means "what round does finishing this contribute to": the Bank tab's Round filter and card/drawer round pills, the session builder's and manual picker's round-eligibility filtering (`computeSessionBuild()`/`sessionLiveShortfallCounts()`/`sessionChapterBreakdown()`/`filteredPickerList()`), the Pending Reviews table's Round column, `renderInsightsRail()`'s "Sent back" current/superseded split (now simply "is `effectiveRound()` one of `myAssignedChapters()`'s own current round names" -- a sent-back question is never locked by definition, so this naturally resolves to "current" unless the chapter's been dropped from the author's assignments entirely), and the new Round summary table (below). Verified with a direct simulation: an unresolved question stamped "Round 1" by the backfill tool correctly resolves to "Round 2" once that chapter's Round-2 assignment exists; the same question, once locked, freezes back to its literal stored "Round 1".
  - The editor's own Round field is the one place this does NOT silently override what's displayed -- a teacher/admin can always see and change the real stored value. But its auto-fill logic changed too: `roundTouched` used to be `true` for EVERY existing question (never auto-suggest), now it's only `true` for an already-LOCKED one. Re-opening an unresolved existing question for editing now re-suggests the CURRENT round the exact same way a brand-new question would (via the same `autoRoundGuess()`, now author-aware via `currentAssignmentEntries()` instead of the current EDITOR's own `myAssignedChapters()`) -- so fixing a flagged question and saving it naturally heals its stored round tag to match reality too, with no separate migration step, the moment someone actually acts on it.

**Admin & Analytics -> "Round summary" (Nov 2026, the direct answer to "need this flow very clear so everyone can understand... all progress... should be balanced")**: `roundSummaryRows()` is the one authoritative, fully-reconciled breakdown -- every question in the bank falls into EXACTLY ONE row (by `effectiveRound()`) and EXACTLY ONE of six MUTUALLY EXCLUSIVE status columns (Draft / In Review / Sent back / Reviewed OK / Locked / Uploaded -- "In Review" splits the raw `in_review` status three ways by `peerReview.outcome`, the identical split `countByStatus()` already uses everywhere else in the app, so this table is never a DIFFERENT way of counting the same thing), so the six columns always sum to that row's own Total, and every row's Total always sums to the bank's grand total -- the same number the "Total questions" tile right above it shows. Verified with a direct simulation (940 randomly-distributed mock questions): per-row columns always sum to that row's total, and the grand total across all rows always equals the full dataset size. This is the number to reconcile against when raw mental arithmetic (e.g. "727 locked for round 1 + 216 made for round 2") doesn't quite match the bank's real total -- a mismatch there usually means either some questions are round-less (shown in their own "No round (reusable)" row here) or a multi-level question was being double-counted by summing a PER-CATEGORY breakdown instead of counting each question once (the same class of bug the Contests tab's "Question usage" counter had and was fixed for earlier) -- this table counts each question exactly once, full stop, so it can't exhibit that bug.

**Round summary drill-down (Nov 2026, real request: "complete tracking of question like now 8 in review who is reviewing or sent back not created, exact place where the question exists")**: every number in the Round summary table is now a clickable button (`data-round-drill="<round>|<bucket>"`, split on the LAST `|` since a round name is free text that could in principle contain one itself) opening `openRoundDrillDown(round, bucket)` -- the literal list of questions behind that count, not just the number. `questionBucket(q)` was factored out of `roundSummaryRows()` as the single shared function deciding which of the six buckets a question falls into, so the summary count and the drill-down list can never disagree (verified by simulation: for every round × bucket combination, `roundSummaryDrillDown(...).length` exactly equals that cell's count, including the "All rounds combined" row via the `"__all__"` sentinel). What the detail column shows depends on which bucket was clicked -- reviewer name + assigned date for "In Review", reviewer + the specific flagged reason for "Sent back", reviewer + submitted date for "Reviewed OK", which contest(s) for "Locked"/"Uploaded" -- each row's Question title opens straight into that question's own drawer. This is the direct answer to "where exactly is this number coming from" without having to re-derive it by hand from the Bank tab's filters.

**Real, serious bug fixed Nov 2026, found from a screenshot of a session showing "39/60" while marked "Complete" ("how is that possible... almost all questions have to be used to complete the round")**: root-caused to a structural mismatch between the session builder's blueprint and its storage, not a display glitch. `placements[paperKey][chapterCode][difficulty]` was a single nullable question id -- but a chapter can legitimately need MORE than one question of the SAME difficulty in the SAME paper (e.g. 60 questions/paper over 12 chapters = 5 each = 2 medium + 2 hard + 1 very_hard per chapter; with only 1 paper, BOTH of that chapter's medium questions have nowhere to go but that one paper). `buildGeneralBlueprint()` (used for any session shape other than the literal 6-paper/30-question/12-chapter table -- so any other day/slot/question-count combination, OR the standard shape with a customized `chapterTotals`) correctly produces a blueprint cell listing the same difficulty more than once for exactly this reason, confirmed directly in the fixed table (`fixedBlueprint6x12()`, which never repeats a difficulty within one cell) vs. the general one (which can). `computeSessionBuild()`'s old single-scalar slot silently COLLAPSED the second occurrence: `if(placements[...][diff]) return;` treated it as "already filled" by the first pick, so the second question was never placed -- and, critically, never recorded as a shortfall either, since the code just returned early instead of falling through to the shortfall-recording branch. That's why `shortfalls.length===0` and the session saved as `status:"complete"` despite being genuinely under-filled -- reproduced directly by simulation: a 1-paper/60-question/12-chapter session with an abundant eligible pool placed only 36/60 under the old logic while reporting zero shortfalls, the same shape as the real 39/60 report (the extra few slots in the real case presumably came up genuinely short on top of this).

Fixed by making each difficulty slot an ARRAY of ids (one entry per occurrence that difficulty needs for that chapter+paper) instead of a single id-or-null, tracked via a 0-based `occurrence` index computed per diff as `computeSessionBuild()` walks each blueprint cell (`seenInCell[diff]`, incremented each time that diff repeats within the same cell). `toDiffArray()`/`normalizePlacements()` upgrade an older session's single-scalar shape to this array shape on read (`Array.isArray(v) ? v : (v ? [v] : [])`), so existing session docs already in Firestore keep working with zero migration -- and since the fill loop only ever writes to an array slot that's still empty, re-running "Add more now" on an already-affected session correctly picks up exactly the slots that were silently dropped before, without disturbing anything already placed (verified by simulation: recovering on top of stale, already-buggy placement data reaches the full target while every originally-placed id survives untouched). Every other reader of `placements` was updated the same way: `sessionLiveShortfallCounts()`'s `usedThisSession` seeding and `sessionChapterBreakdown()`'s `used` tally both now flatten through `toDiffArray()` instead of treating each diff's value as a bare scalar.

The harder part of this bug: an already-affected session was saved with `status:"complete"` and an empty `shortfalls` array, and both `openSessionResultsView()` and the Sessions list in `renderContests()` used to trust those STORED fields at face value -- meaning even after deploying the code fix above, a session that was wrongly marked complete before the fix would keep LOOKING complete forever, with "Add more now" hidden, since nothing ever re-checked it. Fixed by having both of those call sites recompute a fresh, read-only dry run (`computeSessionBuild(session)` -- it never writes to Firestore, only `commitSessionBuild()` does, same separation the session builder's "preview" has always relied on) on every render instead of reading `session.status`/`session.shortfalls` directly, and deriving `isComplete`/`completePapers`/the "ready to add" count from that fresh result. This self-heals the display immediately on the very next time anyone opens the Contests tab or a session's results view, with no admin migration step -- and clicking "Add more now" now correctly appears and, once clicked, persists the TRUE recomputed `shortfalls`/`status` back to Firestore via the already-existing `commitSessionBuild()` path, permanently correcting the stored doc. Any admin who sees a session they believed was finished suddenly show a nonzero "left" count after this ships should expect it -- that's the fix surfacing previously-hidden, genuinely-missing content, not a regression.

**"Add more now" no longer interrupts every click with a cross-round prompt (Nov 2026, direct follow-up, real request: "it should 1st add from where planned like planned round 2 taged... [cross-round] is a stand by option not every time it appear")**: the Nov 2026 "only prompt when it would actually help" fix (see `sessionLiveShortfallCounts`'s `extraCounts` above) was correct on its own narrow terms but still fired on nearly every real click in practice -- once an earlier round (e.g. Round 1) has a large pool of locked-but-unused questions sitting around, almost ANY still-short cell in the CURRENT round will have SOME cross-round content available, so the "fill using all rounds?" `confirmDialog()` kept popping up as if it were the normal path, not a fallback. Removed the confirm-and-branch design entirely. "Add more now" (both the Sessions-list button and the results view's own button) now ALWAYS builds from the session's own configured `round` only, silently, no dialog, every time -- exactly "1st add from where planned." A brand-new `sessionCrossRoundWouldHelp(shortfalls, extraCounts, liveCounts)` is a plain, non-interrupting boolean check (replacing the old async `sessionFillDraft()`, removed) used only to decide whether to show a SEPARATE, visually distinct "Also fill from other rounds" button (results view) / "+ other rounds" button (Sessions list) alongside the primary one -- a genuine standby option, present only when the current round alone can't finish the job AND another round genuinely has something to offer, and only ever triggered by its own explicit click. Clicking it builds with `{...session, round:null}` but always commits via `commitSessionBuild(session, build)` with the ORIGINAL session object, so the session's own stored `round` setting is never altered by using the standby option. Verified by simulation across four cases: nothing short (no standby shown), short but same-round still has eligible content waiting to be picked up by "Add more now" itself (no standby -- that's not what the standby is for), short with same-round genuinely empty but other rounds available (standby shown), and short with nothing available anywhere (no standby -- the real message is "lock a matching question," not "try another round").

**Real bug fixed Nov 2026, introduced by the "39/60 Complete" fix above and reported right after it shipped ("its 39 and no add more button in pmc 6 and pmc 7", screenshot: sessions showing "Complete — 1/1 papers" AND "⚡ 21 ready to add" at the same time, with no "Add more now" button)**: that fix derived `isComplete` from `freshBuild.shortfalls.length===0` alone. But `computeSessionBuild()` is a dry run that actively PICKS a question for every still-empty slot that has an eligible pool, so `shortfalls` only lists cells with NO eligible question at all. A session with gaps that DO have matching questions available got zero shortfalls in the dry run without anything having been saved, so it read as "Complete", the button that would actually commit those picks was hidden, and the "ready to add" badge (driven by `newlyPlaced`) contradicted the status right next to it. Fixed: "complete" now means the dry run found nothing left to place at all, `shortfalls.length===0 && newlyPlaced.length===0`, in both `openSessionResultsView()` and the Sessions list in `renderContests()`. The Sessions list's "N/M papers complete" count treats a paper as short if it has either a genuine shortfall or a pending `newlyPlaced` entry. In the results view, a paper with no genuine shortfalls but with pending picks now shows "⚡ N question(s) eligible but not yet added — click Add more now" instead of "Complete". `commitSessionBuild()`'s own stored `status` (line `status: build.shortfalls.length===0 ? ...`) was never affected and is still correct: after a real commit, every pick in `newlyPlaced` has actually been saved, so empty `shortfalls` there does mean complete.

**Session deletion (Nov 2026, real report: "round 2 all categories are written twice... i deleted but this table hasnt removed enteries")**: there was no way to delete a `contestSessions` doc at all. Deleting a paper from the Papers table only ever removed that `contests` doc, so an admin who deleted a session's papers and rebuilt the round was left with the old session rows still listed beside the new ones. Three changes:
  - An admin-only **Delete** button on every Sessions row calls `deleteSession(s)` (next to `commitSessionBuild()`). It deletes the session doc and every paper of it that still exists, removes that session's `usageHistory` entries from questions (matched exactly by `sessionId`), and strips its paper names from `usedIn`. All writes are batched 400 at a time. No rules change was needed: deleting `contests`/`contestSessions` is already `isAdmin()`, and `usedIn`/`usageHistory` are in `isMetadataOnlyChange()`.
  - **The name-collision guard matters**: `usedIn` is stored by paper NAME, and a rebuilt session's papers have exactly the same names as the deleted ones (e.g. "PMC Fall 2026 R2 — PMC-7 — Day 1, Slot 1" in both). `deleteSession()` only strips a name from a question if no surviving paper outside the deleted session carries that same name and contains that question. The existing single-paper delete (`data-delete-contest`) got the same guard (`keepTag()`), and its confirm text now points to the session's own Delete when the paper belongs to a session. Verified by simulation: with two sessions sharing a paper name, deleting the orphaned one keeps the other's tags on a question used by both, and frees a question used only by the deleted one.
  - A session whose papers are ALL gone shows a red "Papers deleted" pill instead of a status, and only offers Delete (no View/Add more now). The check waits on `dataReady.contests` so a still-loading list never flags everything. Separately, `commitSessionBuild()` now treats a `contestIds` entry pointing at a deleted paper as missing and recreates the paper instead of `batch.update()`-ing a doc that no longer exists, which used to fail the whole batch.

**Rename / merge rounds (Nov 2026, real report: the Bank's Round filter listed both "PMC Fall 2026 Round 2" and "PMC Fall 2026 – Round 2")**: the round backfill tool's default label used an en dash ("PMC Fall 2026 – Round 2") while the admin's actual Round 2 assignment was named without one, and new questions auto-tag from the assignment name, so the bank had two spellings of one round. This was more than cosmetic: round matching is exact string equality, so a session built for one spelling (the R2 sessions used the dashed one) treated locked questions tagged with the other as a different round and skipped them, likely part of why those sessions came up short and offered "+ other rounds". A round label lives in three places: `questions.round`, `contestSessions.round`, and `assignments.name` (which is what `autoRoundGuess()`/`effectiveRound()` resolve to). `renameRound(from, to)` (next to `backfillQuestionRounds()`) rewrites all three in batches of 400; renaming to a label that already exists is a merge. Admin & Analytics → "Rename / merge rounds" (under "Round backfill") has the form. `roundUsage()` counts each label's questions/sessions/assignments for the dropdown, and `nearDuplicateRounds()` groups labels whose `roundNameKey()` (lowercased, all non-alphanumerics stripped) collide, shows a warning callout, and pre-fills the form to merge the spelling no assignment uses INTO the one an assignment does (so assignments don't need renaming and future auto-tags keep matching). No rules change: retagging a locked question's `round` is covered by the existing admin branch, assignments are `isAdmin()`, sessions are `isContentTeacher()`.

**Archiving sessions and papers (Nov 2026, real request: "archive previous round or sessions so they can be disabled from every tab, only active contests show everywhere")**: `contestSessions/{id}` and `contests/{id}` gain `archived` (bool), `archivedAt`, `archivedBy`. `isContestArchived(c)` (next to `uploadProgressStats()`) is true if the paper's own flag is set OR its session's is, so archiving a session hides all its papers at once without touching each paper doc; hand-built papers (no `sessionId`) are archived individually. `activeContests()` is what reads now go through on the **Upload tab** (`uploadProgressStats()`, `renderQuilgo()`'s picker and "Progress by paper") and the **Contests tab** (the Sessions table filters `!s.archived`, the Papers table uses `activeContests()`). Both have a collapsed "Archived sessions"/"Archived papers" `<details>` underneath with Restore (and Delete for sessions; Print stays available for archived papers). Admin-only Archive buttons: per session row, and per hand-built paper row (session-built papers say "archived with its session" instead). The `contestSessions` snapshot listener now also re-renders the Upload tab, since archive state there depends on session docs. This also fixed a real Upload-tab problem: Round 1 and Round 2 both had a "PMC-4, Day 1, Slot 1" paper, so the cascading picker matched two papers per choice; with Round 1 archived it resolves to one. **Deliberately NOT filtered**: Post Processing (`resolveContestPicker()` and the results-import/student-performance/item-analysis sitting lists still read every contest), because importing results and analysing a round happens after it's over, exactly when it gets archived; its picker already handles several papers matching one category/day/slot by offering a choice by name. Also untouched: questions' `usedIn` pills and the "Question usage" counter (history, not active work), and the manual/automatic contest builders. No rules change: `contests` and `contestSessions` updates are already `isContentTeacher()`, and the buttons are admin-only client-side.

**Archive tab (Nov 2026, direct follow-up: "there must be archive tab where previous contest should exist")**: the collapsed "Archived sessions"/"Archived papers" `<details>` sections described above were moved out of the Contests tab into their own nav tab, `data-tab="archive"` (sidebar and mobile tabbar, right after Upload), rendered by `renderArchive()` (just before `openContestForm()`). It lists each archived session as a card with its papers nested in a collapsed table (category/day/slot/name/questions/uploaded `N/M` via `contestPendingCount()`/results-imported student count), then any individually archived hand-built papers. Print works from there (the print view is a modal), and Restore/Delete are admin-only. The Contests tab keeps the per-row Archive buttons and shows a one-line count with a link (`data-goto-archive` → `switchTab("archive")`). Archive-flag writes and the session-delete confirm were factored into top-level `setArchivedFlag()` and `confirmAndDeleteSession(btn)` so both tabs share them. Wiring: `"archive"` is in `VALID_TABS`, the `renderTab()` dispatch, the `questions`/`contests`/`contestSessions` snapshot re-render conditions, and all three restricted-role hide lists in `checkTeacherStatus()` (external reviewer, uploader, dedicated student_reviewer), so those roles never see it; `enforceTabForRole()` already keeps them off it regardless.

**Upload tab "Download all as ZIP" (Nov 2026, real request: "download all images in zip file of contest... at once" instead of one by one)**: a "⬇ Download all as ZIP (N)" button at the top of each paper in `renderQuilgoBody()` opens `openPaperZipPopup(c, qs, uploadStatus)` (next to `downloadQuestionImage()`). Options: question+options in one image (default) or as separate images, and "only questions not uploaded yet". `downloadQuestionImage()` was split into `renderQuestionCanvas(q, config)` (the off-screen render + MathJax typeset + `flattenMathToImages()` + html2canvas) and `questionImageFilename(q, config)` (the `_question`/`_options` suffix logic), and the ZIP path calls both with `filenameBase: paperFilenameBase(c, num)`, so ZIP images are pixel-identical to, and named exactly like, the per-row "Download image…" output. Questions render one at a time in paper order; one that fails is skipped and named in the closing toast rather than aborting the paper; "Stop" cancels without downloading. Answers are never included (`includeAnswer:false`, same exam-safety rule as the per-row button). JSZip 3.10.1 is lazy-loaded from cdnjs by `loadJSZip()` on first use only, not on page load. Progress shows in the popup itself (`#confirm-root`), which survives the Upload body re-rendering on a contests snapshot mid-build. Logged as `paper_zip_downloaded`. No rules change.

**ZIP downloads extended: answer key image + whole-round bulk download (Nov 2026, real request: "option to add one image of short answer key in zip also make it possible to download all pmc4 5 6 7 which are build under same name at once or separately")**: the per-paper ZIP code was rebuilt as one shared engine used by both buttons. `addPaperToZip(target, c, opts, onImage, isCancelled)` adds one paper's images to a JSZip instance or folder and returns failed question numbers; `openPaperZipPopup(fixedPapers)` is per-paper when given `[c]` and bulk when called with no argument. Helpers: `correctOptionLetter(q)`, `paperQuestions(c)`, `paperZipBase(c)` (the ZIP/folder name), `canvasToBlob()`, `downloadBlob()`.
  - **Answer key image** (checkbox, on by default): `renderAnswerKeyCanvas(c, qs)` draws a "Q1. B, Q2. D…" grid headed with category/day/slot and the paper name, saved as `<paper>_answer_key.png`. It always covers the WHOLE paper, even with "Only questions not uploaded yet" ticked, since the uploader needs every answer to set in Quilgo. Staff-only content in its own clearly named file; question images still never contain answers.
  - **Whole-round bulk download**: a "⬇ Download a whole round" button in the Upload tab's header. Papers are grouped by `paperRoundGroup(c)`: the paper's session name (or a hand-built paper's `headerText`/`name`) with any trailing " — PMC-N" stripped, so "PMC Fall 2026 R2 — PMC-4" … "— PMC-7" form one "PMC Fall 2026 R2" group, kept separate from R1. The popup picks a round, which PMC categories (all ticked by default), and packaging: **one ZIP with a folder per paper** (`<round>_all_papers.zip`, folders named by `paperZipBase()`), or **a separate ZIP per paper** (downloaded one after another; the browser may ask once to allow multiple downloads). Only `activeContests()` with at least one question are offered, so archived rounds don't appear. Progress shows "Paper 3 of 12 (PMC-5 D1 S2) · image 7 of 30…"; Stop keeps any per-paper ZIPs already saved. Verified by simulation that grouping keeps one round's four categories together and different rounds apart. No rules change.

**Real bug fixed Nov 2026: one question appearing twice in a paper ("why question 27 repeated and no question 28", screenshot of the Upload tab showing two identical "27." rows)**: two separate problems.
  - **Display**: `renderQuilgoBody()` numbered rows with `qs.indexOf(q)+1`, which returns the FIRST position for both copies of a repeated question, so the paper read "27, 27" with 28 apparently missing. Rows are now numbered by position (`items = qs.map((q,i)=>({q, num:i+1}))`, also used for "Up next"), and a warning callout lists any repeats ("Q27 = Q28") with how to fix them.
  - **Root cause in the session builder**: `chaptersForLevel()` flattened chapters across every book at a level without removing repeated codes, so a chapter code listed under two books (as the duplicated IQ chapters were) appeared twice in `sessionChapters()`. Both copies shared one `placements[paper][code]` entry, and `computeSessionBuild()`'s `paperQuestionIds` derivation walked the chapter list and pushed that chapter's questions once per copy. Fixed in three layers: (1) `chaptersForLevel()` now dedupes by code (questions are tagged by code, so a code under two books is one chapter; this also affects the editor's chapter lists, which is intended); (2) `computeSessionBuild()` keeps a per-paper `paperUsed` set, clears any repeat already saved inside one paper while normalizing (keeping the first copy, so "Add more now" refills the slot with a different question), and excludes questions already in the same paper from every pick regardless of `overlapMode` (overlap only ever meant reuse across a session's papers); (3) the derivation never pushes an id twice into one paper.
  - **Repairing already-saved papers**: a paper whose stored `questionIds` repeats an id, or no longer matches the placements-derived list, is detected by `sessionStalePaperKeys(session, freshBuild)` (set comparison plus length and repeat check, never order, so a hand-reordered paper is not flagged). Stale papers keep the session out of "Complete" in both `openSessionResultsView()` (per-paper "⚠ saved list is out of date — click Add more now") and the Sessions list, so "Add more now" appears and its normal commit rewrites the list. Verified by simulation: a paper with one id in two medium slots is cleared to one copy, the empty slot is refilled with a different question, the old saved list is flagged stale, and the Upload numbering reads 1,2,3,4 with "Q2 = Q3" reported. Hand-built papers with a repeat get the warning callout but must be fixed via Edit.

**Typed-answer questions: single number, several numbers, expression (Dec 2026, real request: "along with mcqs... numeric input question where student will enter one single numeric answer or sometime expression... computer as well as paper based... let the teacher author decide")**. Decided with the project owner before building: (1) computer exams stay in **Quilgo**, which this portal can't change, so the portal authors the question, prints a clear student instruction into the image, and gives the uploader the exact answer(s) to enter as a Quilgo short-answer question (no student-facing input UI was built here; students never use this portal); (2) paper exams use a simple labelled **"Answer: ______" line**, not digit boxes or bubbles; (3) expressions are marked by the **author listing every accepted form**, no algebra engine.
  - **Data**: `questions/{id}` gains `answerType: "mcq" | "numeric" | "numeric_multi" | "expression"` (missing = `"mcq"`, so every pre-existing question is unchanged), `answerParts: [{label, accepted:[...]}]` (one part for numeric/expression, up to 6 for numeric_multi; `accepted[0]` is the main answer shown in keys, the rest are alternative forms), and `answerInstruction`/`answerInstructionUr` (blank = the type's default from `ANSWER_TYPES`). MCQ questions save `answerParts: []`; `options`/`correctOptionId` are still saved for typed questions so switching the type back doesn't lose them. Peer review stores the reviewer's typed answers in `peerReview.reviewerAnswers`. No rules change: these are ordinary fields inside the existing question writes.
  - **Shared helpers** (next to `getQuestionOptions()`): `ANSWER_TYPES`, `answerTypeOf()`, `isMcq()`, `answerTypeLabel()`, `answerInstructionEn/Ur()`, `answerPartsOf()`, `answerKeyText(q, opts)` (letter for MCQ, honouring a shuffled print order via `opts`; main answer(s) otherwise), `answerKeyFull(q)` (adds "also accept: …"), `normalizeAnswer()`/`answerNumberValue()`/`answerMatchesPart()` (spaces, case and "−" vs "-" never matter; numbers also compare by value so 3.50 = 3.5 and 6/8 = 0.75), and `answerAreaHtml(q)`, the student-facing replacement for options: bilingual instruction plus one "Answer:"/label line per part (`.answer-area` CSS, `currentColor` lines). It never contains the answer, so it's exam-safe like options.
  - **Wired into**: the editor (`openForm()` step 2: an "Answer type" button row; `#mcq-options-section` vs `#typed-answer-section` with per-line main answer + "Also accept" field split on ";" so "1,000" stays one answer; validation requires a main answer on every line; the live preview and confirm popup show the typed answer; preview refresh is gated on `#live-preview` being visible because `renderLivePreview()` reads settings declared later in `openForm()`), `questionPreviewHtml()` (answer area in place of options; `includeAnswer` shows `answerKeyFull()`), the drawer (staff-only "Correct answer" box for typed questions), Bank cards ("✎ Single number" etc. pill), the single-download popup label, `openReviewForm()` (typed inputs instead of option radios; the reveal shows whether the reviewer's answer matches an accepted form and suggests flagging if theirs is also correct), the Contests print view (answer area instead of options; answer key shows `answerKeyFull()`), the Upload tab (row shows the type + "set up as short answer in Quilgo" and every accepted form; answer key grid too), the ZIP answer-key image (`correctOptionLetter()` now delegates to `answerKeyText()`), and `addPaperToZip()` (a typed question is always ONE combined image even in "separate images" mode, since an options-only image would be empty). `backup-viewer.html` got `ANSWER_TYPES`/`answerTypeOf()`/`answerAreaHtml()` and the CSS ported by hand so outage downloads match.
  - **Fixed alongside**: `openForm()` reset options to six blanks for any non-edit, which included duplicates (`!isEdit`), so "⧉ Duplicate" silently dropped the original's options and correct answer despite the Duplicate notes above saying they carry over. Now `!existing`/`existing ? getCorrectOptionId(existing) : …`.
  - Verified: 16 checks run against the exact helper code extracted from `index.html` (MCQ default for old questions, shuffled-key letters, fraction/decimal/trailing-zero equivalence, unicode minus, expression case/space handling, multi-part keys, default vs custom instructions), plus a headless-Chrome render of the answer area. That render caught a bidi glitch: the Urdu full stop after "2x + 3" in the expression instruction jumped to the wrong side, so the default Urdu text no longer ends in "۔".

**Physical rounds: working space, "held physically" papers, invigilator response entry, scannable response sheets, Contest Dashboard, two new roles (Dec 2026, real request: physical Round 3 where "invigilator will enter student response... automatically merit will be created also item analysis... tie breaker... contest dashboard... downloaded in excel sheet for prizes", then mid-build: "response sheet which should be scanned — bubbles for mcqs and blanks for numeric and expression... take image with mobile... ocr... ask invigilator are your extracted correct... confirm before final upload")**. Decided with the project owner: single entry + a mandatory review/confirm step (not double entry); merit basis is an admin setting in the dashboard.
  - **Working space**: `questions.workingSpace` ("none"|"small"|"medium"|"large", editor step 2, `WORKING_SPACE` + `workingSpaceHtml()`), a dashed box printed under the question in the Contests print view only (toolbar toggle "Working space"); never in `questionPreviewHtml()`, so Quilgo images are unchanged.
  - **Held physically**: `contestSessions.physical` / `contests.physical`, same session-covers-its-papers shape as archiving (`isContestPhysical(c)`, `physicalContests()` = active + physical). Toggled by "🏫 Mark physical" in the Contests tab (admin/contest manager, `canManageContests`). A physical paper ALWAYS prints options in the saved order (`renderPrintView()` ignores the shuffle toggle) because entered letters are graded against the saved order; Post Processing's sitting lists include physical papers even without `resultsImportedAt`.
  - **Roles** (`ROLE_LABEL`, both Manage-teachers selects, `firestore.rules` role list): `invigilator` sees ONLY the Response Entry tab (`checkTeacherStatus()` hides every other `[data-tab]`, `enforceTabForRole()` pins it); `contest_manager` gets Contests, Upload, Archive, Response Entry, Contest Dashboard, Post Processing, SOP (hidden: `CONTEST_MANAGER_HIDDEN_TABS` = bank/activity/workload/curriculum/admin), lands on the dashboard, and is NOT in `isContentTeacher()` (no question authoring). Globals `isInvigilatorUser`, `isContestManagerUser`, `canManageContests`. Neither role gets the gamify bar.
  - **Rules (must be republished in the Firebase console)**: `isContestManager()`, `isInvigilator()`, `canManageContests()`. Contest managers may create/update `contests`/`contestSessions` and write `studentRoster`, `reviewAssignments`, `questions/{id}/stats`, `settings/integrityThresholds`, and create/update/delete `examSubmissions`. Invigilators may create/update `examSubmissions` ONLY where `source=="manual_entry"` (before and after), so a Quilgo-imported result can't be overwritten by them. New collections: `students/{formB}` (read: contest managers/admins/invigilators only, since it holds phone numbers; write: `canManageContests()`) and `resultSettings/{roundSlug}` (dashboard merit settings).
  - **Student list** (`students/{formB}`: formB, name, school, phone, city, district, category, round1Score, round2Score): imported from CSV or Excel in Contest Dashboard → Student list (`readTableFile()` uses SheetJS for .xlsx, `parseCsv()` for CSV; `previewStudentImport()` finds columns by header via `findColIndex()`, normalizes Form B to digits and Category to PMC-N, reports missing/duplicate/non-13-digit Form B, then batch-`set(..., {merge:true})` 400 at a time). `studentsForLevel(level)` filters by category when the list has one, else everyone. Loaded once per session into `studentsCache` (one read per student; ↻ Refresh reloads).
  - **Response Entry** (`renderResponseEntry()`): pick a physical paper (remembered in `localStorage` "pmcqb-re-contest"), search the list (name/Form B/city/district/school; empty search lists not-yet-entered students for that category), or "Enter by Form B" for someone not on the list (`openAdHocStudentPopup()`, saved only on the result). The grid (`reRowHtml()`) has letter buttons + "—" (blank) per MCQ and text inputs per typed-answer line; keyboard: type letters straight through, 0/space = blank, ↑/↓, Enter in a text box moves on. Existing entries load back in with a "already entered by X on date" banner. "Review & save" (`openReReview()`) shows every answer, the blank list, the score and any scan flags, and needs the "I have compared these answers with the student's paper" tick. `gradeResponse(q, value)` marks MCQ by printed letter and typed answers via `answerMatchesPart()`. `saveReEntry()` writes `examSubmissions/{contestId}_{formB}` with the SAME shape as a Quilgo import (answers[] with `result:"Correct"/"Incorrect"`, `chosenLabel:""` for blank) plus `source:"manual_entry"`, `entryMethod` ("scan"/"typed"), `enteredBy*`, `updatedBy*`, `entryHistory` (last 10). So Post Processing's Student Performance and Item Analysis work on physical papers unchanged.
  - **Response sheet + scan**: `responseSheetLayout(c)` is the single geometry (mm on a 190×270 sheet, 2 columns up to 40 questions, else 3) used by BOTH `responseSheetHtml()` (printed from Response Entry "🖨 Blank response sheet" or the physical print view's "🖨 Response sheet"; four 7mm black corner squares, name/roll/Form B/school header, bubbles for MCQ, boxes for typed answers) and the scanner. "📷 Scan response sheet" (`capture="environment"`) → `readResponseSheetPixels()`: grayscale, `findSheetMarkers()` (Otsu threshold, connected components in each corner region; solid roughly-square blobs, ≥60% of the biggest so a filled bubble can't pass, nearest the corner) → `homography()` (8×8 solve) → `warpSheet()` (6px/mm, bilinear) → `diskDarkness()` per bubble relative to the median of a ring just outside it, so shadows cancel → `readBubbles()` (`RS_FILLED` 0.33, `RS_FAINT` 0.12, `RS_MARGIN` 0.15; flags "two bubbles filled", "second mark", "faint mark"). Typed boxes are cropped (`cropToCanvas()`, ink fraction <0.6% = blank) and read by Tesseract.js 5.1.1 (lazy from jsDelivr, digit/expression whitelists, single-line mode) as a SUGGESTION; every inked box is flagged. `withTimeout()` caps the reader at 45s to load / 12s per box and stops trying after the first failure, so a weak connection never hangs a scan; it then says "handwriting — type what you see". Results only fill the normal grid (`applyScanResult()`): flagged rows are outlined, crops show beside their inputs, a thumbnail of the flattened sheet circles detected bubbles, and the review step still requires the tick. The photo never leaves the device.
  - **Contest Dashboard** (`renderContestDashboard()`, `canManageContests`): pick a round group (`paperRoundGroup()`) and category; loads that round's examSubmissions (any source) + students + `resultSettings/{roundSlug(group)}`. `computeCategoryResults()`: R3 = sum of a student's scores across that round/category's papers; final = R3 only, R1+R2+R3, or weighted % (R1/R2 maxima turn raw marks into %, R3 max = question count); `itemStatsFromSubs()` gives p/discrimination (same top/bottom-27% method as Item Analysis); tie-break "hardest" orders equal finals by Σ(1−p) over correctly answered questions, then Σ discrimination; still equal = same rank (competition ranking, "=" shown); `meritStatus:"excluded"` students listed unranked. Shows stat tiles, live-editable merit settings (Save persists), the merit list, "on the list, no result yet", entries by person, item analysis. `exportResultsExcel()` (SheetJS 0.18.5 from cdnjs, lazy) writes per category "Merit" (with phone for prize contact), "Item analysis" and "No result" sheets.
  - **Verified**: syntax; 15 logic checks on code extracted from `index.html` (grading of MCQ/typed/multi/blank, Form B and category normalization, ranking, hardest-question tie-break, keep-ties, excluded, absent, total and weighted merit); and an end-to-end scanner test in headless Chrome: a real `responseSheetHtml()` sheet with known pen fills, a two-bubble question, a blank, a faint grey mark and handwritten numbers, rendered tilted in perspective on a grey background, then read back by `readResponseSheetPixels()`. Zero misreads on a mild tilt and on a harsh one (20° tilt, 7° rotation, heavy shadow, grey pencil fills); filled ≥0.56 vs empty ≤0.06 darkness after the local-ring change (whole-sheet reference had let shadowed empties reach 0.16); exactly the expected rows flagged. Tesseract itself could not be exercised in the sandbox (CDN engine download), which is why it has timeouts and is treated as suggestion-only.

**Contest sections (Dec 2026, real request: "option to create sections of contest so we can separate out mcqs, numeric and iq questions, and in bubble sheet that will reflect as well")**: `contests.sections` / `contestSessions.sections` = `[{title, rule, note}]`; a paper uses its own non-empty list, else its session's (`contestSectionsOf()`). Sections are RULE-based (`SECTION_RULES`: "mcq_not_iq", "typed_not_iq", "iq", "mcq", "typed", "numeric", "expression", "aptitude", "math_puzzle", "rest"), not hand-assigned: each question goes into the FIRST section whose rule matches, unmatched ones into an automatic lettered "Other questions" section at the end, and order inside a section is the paper's own `questionIds` order. That keeps sections valid through a session rebuild ("Add more now" rewrites `questionIds`) with no upkeep.
  - **One ordering everywhere**: `paperSectionGroups(c, override?)`, `orderedQuestionIds(c)` (keeps unresolved/deleted ids, at the end via "Other") and `paperQuestions(c)` (resolved only) are THE order of a paper, and numbering is continuous across sections. Used by the Contests print view (a `.paper-section-head` with the optional note before each section), the response sheet (`responseSheetLayout()` now flows `headBoxes` and questions through the columns, picking the largest row height ≤10mm that fits and never stranding a heading at a column's foot; it adds a column if needed), the scanner (same layout), Response Entry (`.re-section-head` rows), the Upload tab (a "Section A" tag per row), ZIP downloads, the Contest Dashboard item analysis and Excel (Section column), and the **results import column mapping** (`renderResultsImportBody()` maps Quilgo columns to `orderedQuestionIds(contest)`, since uploaders upload in the Upload tab's sectioned order). `paperSectionHeads(c)` gives lettered headings in that numbering (empty sections skipped, no letter used); `sectionHeadingText()` renders "Section B — Number answers (Q25–28)".
  - **Editor**: "§ Sections" on each session row (applies to all its papers) and paper row in the Contests tab → `openSectionsEditor(kind, item)`: title, "Contains" rule, optional student note, ↑/↓/✕ per section, "+ Add section", a preset (`SECTION_PRESET`: Multiple choice (not IQ) → Number and expression answers (not IQ) → IQ and logic puzzles), "Remove all", and a live per-section question count (summed over a session's papers) plus a warning for questions matching no section. It warns that changing sections renumbers the paper, and loudly if any affected paper already has questions marked uploaded (Quilgo would keep the old order). Rows show a "§ N sections" pill (paper: "(from session)" when inherited). Removing a paper's own sections falls back to its session's. No rules change: `sections` rides the existing contests/contestSessions update rules.
  - Verified: 10 ordering checks on code extracted from `index.html` (no-section order, preset order with a deleted id, first-match precedence, Other heading, heading ranges/text, session inheritance and paper override), and the end-to-end scanner test re-run on a 36-question sectioned sheet (3 headings, tilted with shadow): zero misreads, questions read in section order, only the handwritten boxes flagged.

**IQ question generator (Dec 2026, real request: an automatic IQ generator for gifted 10–14 year-olds — shapes standing for numbers, "three triangles equal one circle", balance scales with weights/capacity, all four operations, 5 or 10 questions with increasing difficulty, black-and-white for printing; follow-up: "don't assign fixed value to any shape… generate randomly… shapes appropriate size… not filled… complex arithmetic so real gifted can solve")**. "⚡ IQ generator" next to "+ New Question" on the Bank tab (same visibility, gated by `canMakeNewQuestions()`) → `openIqGenerator()`. Defaults decided without a separate answer from the owner (offered, then built on recommendation): families Shape equations + Balance scales (+ "Mix"); answer format chosen per batch; generated questions are DRAFTS that go through normal peer review.
  - **Engine** (pure functions, next to `openContestForm()`): `iqGenerate({family, level, ops, shapes, range})`. Hidden values are drawn first, ALL DIFFERENT, from the level's range (`IQ_LEVELS[L].range`) or the setter's custom range; no shape ever has a fixed value. Clues are built by `iqBuildClue()` so each pins down exactly one new shape from already-known ones: `rep` (X+X+X = c), `mult`, `sum`, `diff`, `prod`, `quot`, `lin` (a×X + b×Y = c), `lin3`, `sumdiff` (X+Y and X−Y together), and for scales `ratio` (a X balance b Y) and `offset` (X + d kg balances Y). So the answer is unique by construction and always a positive whole number. Some clue types set the new shape's value themselves so quotients/ratios come out whole. `iqBuildAsk()` makes the final question, always involving the last shape found: one shape (L1–2), a two-shape expression (L3), three shapes (L4), and four shapes needing order of operations (L5); scales ask weight, "how many ▲ balance one ●", a combined weight, or capacity ("bag holds at most C kg, how many fit?", round down). Answers capped per level (200/300/600/1200/2500). Unticked operations are respected: if a level's usual clue types or question forms need a missing operation, it falls back to `IQ_ALL_NEXT` clue types and plain-operation question forms. Higher levels print clues out of solving order. `iqCheck()` re-verifies every clue, distinctness, positivity and the answer, and `iqAllUsed()` rejects red herrings (every shape found must be used later), before a puzzle is accepted.
  - **Difficulty**: level → tag (`IQ_LEVELS[L].diff`: L1–2 Medium, L3–4 Hard, L5 Very Hard), plus `iqScore()`, a transparent score with reasons (shapes, clue count, operations used, simultaneous clues, out-of-order clues, order of operations, capacity, number size) shown per question. Measured averages rise monotonically with level (equations ≈ 12 → 17 → 22 → 28 → 34).
  - **Output**: `iqDistractors()` builds 3 wrong options from real mistakes (left-to-right evaluation, answering with a shape's value, + instead of ×, near misses); `iqSolution()` writes the numbered step-by-step solution; `iqFigure()` draws a black-and-white SVG (`iqEquationSvg()` rows of 58px outline shapes with numbered clues, a dashed rule and a boxed "?"; `iqBalanceSvg()`/`iqScaleSvg()` platform balances with 52px outline shapes, each kind of shape on its own row, kg blocks sized to the number, panels sized to the tallest pile, and a separate capacity "bag" panel). `iqSvgToPng()` rasterizes at 1.5× into `graphicImage` (~60 KB), width 600. `iqQuestionDoc()` saves in openForm()'s exact shape: `qType:"iq_puzzle"`, chosen PMC levels and chapter (default: a chapter titled IQ/logic/reasoning, else "N/A"), bilingual prompt (`IQ_PROMPTS`), 4 options (stored even for the single-number format, so switching back to MCQ works), `answerType` "mcq"/"numeric", `workingSpace` small/medium, `round:null` (reusable across rounds), plus a `generator` audit field (family, level, values, score). Admins are exempt from the daily creation cap; others save up to what's left today.
  - Verified: 6,000 puzzles (both families × 5 levels × 6 operation sets incl. "+ only" and "× only") all generate in ~0.3s and pass every check (clues true, unique-by-construction, no unused clue, operations respected, answers within caps, 3 valid distractors, complete solution/figure text); headless-Chrome renders of each family/level reviewed (which led to bigger balance shapes, per-kind rows, sized kg blocks, a capacity-panel gap, answer caps and grammar fixes); and the real generator screen + `iqQuestionDoc()` exercised in headless Chrome with the app's CSS (valid draft, correct option matches answer, 58 KB PNG). No rules change: the new fields ride the existing question create rule.

**Teachers make IQ questions with the generator, by admin assignment (Dec 2026, real request: "let the teacher create iq problem as well, let admin assign teachers to create iq through generate and then go for review and lock as per previous practice")**. The generator was admin-only in practice; it now follows the normal assignment → review → lock flow.
  - **Who can use it**: `canUseIqGenerator()` = admins always; never `external_reviewer`/`uploader`/`invigilator`/`contest_manager`/dedicated `student_reviewer`; otherwise only a teacher whose `teachers/{email}` doc has `canUseIqGenerator: true`. An admin ticks this in Admin → Manage teachers → Teacher accounts (new "IQ generator" column, `data-toggle-iqgen`; admins shown ticked and disabled). The teachers `onSnapshot` shows/hides the Bank tab's `#iq-gen` button live, and `openIqGenerator()` refuses if not allowed. No rules change: an admin writes the flag through the existing `teachers` update rule, and generated questions go through the existing question create rule as the teacher.
  - **What they make**: the admin assigns an IQ chapter quota in the Assignment tab exactly like any chapter. `iqMyAssignments()` is `myAssignedChapters()` filtered to IQ-like chapters (code "N/A" or title matching iq/logic/reason/puzzle), with each chapter's difficulty quotas (`resolveQuotaEntry()`) and how many are already made (`myDifficultyCountForChapter(..., m.assignment)`, round-scoped). The generator opens on the teacher's assignment with its chapter and PMC level preselected, and a "Your IQ assignment" panel shows what's still needed. "Fill my assignment" sets the batch to exactly that mix (Medium → levels 1/2, Hard → levels 3/4, Very Hard → level 5, max 10, sorted easy to hard); changing How many / from / to goes back to a free batch.
  - **Quota guard**: saving never goes past a difficulty's share for an assigned chapter, the same rule the editor enforces (`fits()` in `saveBatch()` counts already-made plus this batch). Questions over the share are skipped with a clear message; if nothing could be saved, the modal stays open.
  - **Two save buttons**: "Save N as drafts" (as before) or "Save N and send to peer review", which saves them `in_review` with a reviewer chosen by `pickReviewer(currentUser.email)` + `freshPeerReview()` (logged `review_assigned`), the same as clicking In Review on a normal question. Review and locking then work exactly as for any question.
  - Verified in headless Chrome: a teacher with a PMC-5 IQ-1 quota of 2/3/1 (1 medium already made) got plan "1,3,3,4,5", generated 5, saved 5 `in_review` with a reviewer and the right difficulties; a second batch over the quota saved 0 with a message.

**IQ generator: choice of 3–8 options, 17 shapes, and a "pattern completion" puzzle type (Dec 2026, real request: "iq also need to be 6 options or custom choice how many options... add more shapes to make it more interesting... one type of IQ like making complex tessellation and one part is missing and choose which fits")**.
  - **Options**: `st.optCount` (3–8, default 6) via the "Options" select; `iqDistractors(p, n)` now takes the number of wrong options (number puzzles fill up with near misses; pattern puzzles delegate to `iqTessDistractors()`). Changing the count re-rolls every batch question's wrong options in place. `iqOptionsLayout(n)` picks the columns: 3–4 options in one row, 5–6 in rows of 3, 7–8 in rows of 4.
  - **Shapes**: `IQ_SHAPES` grew from 8 to 17 (added heart, cross, moon, arrow, octagon, oval, trapezium, parallelogram, semicircle). All are drawn as outlines inside the same box in `iqShapeSvg()`. Shape names in solution text now go through `iqPl()` (an optional `pl` per shape, e.g. "crosses") instead of appending "s".
  - **Pattern completion** (`family:"tess"`; "Mix of all three" = `"all"`, the old mix is now labelled "Mix: equations + scales"): a black-and-white tiled grid (6×8, or 7×9 at level 5) with a k×k piece cut out (2×2, or 3×3 at level 5); the student picks the piece that fits. Each puzzle is a rule `f(row, col) → {m: motif, r: quarter turns}` from `iqTessRule(level)`, using `IQ_TESS_MOTIFS` (half-black square, quarter circle, curved Truchet tile, bar, triangle, arrow, diagonal, corner, ring, dot, square, blank). Levels: 1 chessboard/stripes/diagonals; 2 one shape turning step by step, or a pinwheel block; 3 a repeating 2×2 block of curved tiles or quilt triangles, or rows alternating while turning; 4 mirror-symmetric 4×4 kaleidoscope blocks (`iqMirrorH/V`), or three shapes and a turn changing together; 5 the same with a 3×3 gap and mixed tiles. The right piece is `f` over the gap. Wrong pieces (`iqTessDistractors()`) are real mistakes, each with a `why`: taken one square off, piece turned, one square turned or replaced, two squares swapped. Every one is checked by `iqPatchSig()`, which reduces each square by its motif's own symmetry, so no wrong piece can look identical to the right one or to another wrong piece. Periods are at most 4 and the grid is at least two periods wide, so every kind of square the gap hides also appears outside it.
  - Saved as MCQ only (the answer-format select is hidden; operations/values/shapes are hidden too). Each option is a PNG of its piece (`iqTessPatchSvg()`, `text:""`, `imageWidth` 110/130), the figure is `iqTessSvg()` at width 520, `workingSpace:"none"`, skills Pattern Recognition / Spatial Reasoning / Logical Deduction, `generator:{family:"tess", level, rule, score}`. The solution states the rule, the answer letter, and why each other letter is wrong. The prompt (`IQ_PROMPTS.tess`) tells students the pieces are shown the right way up.
  - Also: the balance figure's question scale no longer carries a stray "?" label (reported from a screenshot; the "? kg" on the pan is the question). A `.field[hidden], .filters[hidden]{display:none !important}` CSS rule was added because `.field`'s `display:flex` overrode the `hidden` attribute.
  - Verified: 3,000 pattern puzzles (600 per level, all 12 rule types) generate, each with 2/3/5/7 distinct wrong pieces, no hidden-only square, and clean SVG; 2,000 number puzzles give 7 distinct positive wrong options with no "crosss"; headless-Chrome renders of all 17 shapes and of every pattern level with its options; and the real generator screen (mode switching, live option count, saved docs with picture options and the correct id, about 80 KB per question, 8-option number puzzles in a 4-column layout).

**IQ generator: eight more puzzle types covering all four IQ domains (Dec 2026, real request after discussing which domains to test: "these generators we should build" — number series and grids, mental rotation / mirror image, paper folding + hole punch, cube nets and counting cubes, coding/decoding and ordering puzzles; motor skills, memory and heavy verbal items were deliberately left out as unfair or unmeasurable on paper/Quilgo)**. Each new type is one entry in `IQ_FAMILIES` (next to the pattern-completion code): `{label, domain, kind:"number"|"text"|"image", gen(level, st), distract(p, n), figure(p)|null, optSvg?, optWidth?, figWidth?, maxOpts?(p), prompt (object or fn of p), skills, workingSpace, levels}`. A puzzle carries `ask.answer`, `score`, `solution`, `ruleId`, and optionally its own `prompt` {en, ur} and (image types) `correctItem`. The older code paths dispatch to the registry: `iqFigure`, `iqSolution`, `iqAskText`, `iqDistractors` (capped by `iqMaxOptions(p)`), `iqPromptOf`, `iqAnswerKind`, `iqImageOptionList` (also used by pattern completion), and `iqQuestionDoc` (no figure → `graphicImage:null`; long text options → 1 column). The "Puzzle type" select is grouped by domain, and `IQ_MIXES` adds "Mix: all number puzzles / all spatial puzzles / coding + ordering / everything" (the old two-type mix kept). Shapes, operations and value settings only show when equations or scales are in play; "Single number" format applies only to number-answer types (`kind:"number"`: series, grids, counting cubes, equations, scales); every other type is always multiple choice.
  - **Number series** (`iqSeriesGen`): rules from add/subtract (L1) to cubes, square steps, ×r−c and two interleaved series (L5). `iqSeriesPredictions()` runs every simple explanation (finite differences to 3rd order, geometric, Fibonacci, a·x+c recurrence, two interleaved arithmetic/geometric series); a puzzle is kept only if every one that fits predicts the same answer.
  - **Number grids** (`iqGridGen`, `IQ_GRID_RULES`): 3 rows with a row rule (a+b … (a−b)², three-input rules at L5); from L3 the gap can be an input (work backwards). Kept only if every rule of the same shape that fits the two full rows gives exactly one value for the gap (brute force 1–200 for inputs).
  - **Mental rotation & mirror images** (`iqRotGen`): random polyomino (4–8 squares, a dot from L4), required to be chiral and to look different when turned. "Rotate" mode: wrong options are mirror images, one square moved, or the dot moved, and are rejected if they equal any rotation (`iqItemWrong` with a validity test). "Mirror" mode: a dashed mirror line; wrong options are the shape just moved, flipped top-to-bottom, mirrored and turned, turned only, or changed.
  - **Paper folding** (`iqFoldGen`): 4×4 sheet (6×6 at L5), 1–3 folds (L/R/T/B, then a diagonal on a square quarter), 1–2 holes; `iqUnfold()` reflects through each fold in reverse. Wrong sheets: a fold not unfolded, unfolded along the wrong line (`IQ_FOLD_OTHER`), a hole moved, missing or extra. The figure shows each fold with a dashed line and curved arrow, then the punch.
  - **Cube nets** (`iqNetGen`): random hexomino accepted only if rolling a cube across it gives 6 distinct faces (this finds all 11 nets). `iqNetFold()` rolls with east/west swapped because rolling stamps the mirror image of a printed-side-out fold; verified on a hand-worked cross net. L1–2 ask which face is opposite (max 5 options); L3–5 ask which cube it makes. A view (top, front, right) is valid iff the faces are mutually adjacent and front = right × top (`iqViewValid`); wrong cubes show two opposite faces (L3), mirror-order corners (L5), or both (L4), and none can be valid. Symbols are all 90°-symmetric; a puzzle never uses both + and ×, or both square and diamond, because on a slanted face they look alike.
  - **Counting cubes** (`iqCubesGen`): isometric stack built in a corner (heights never rise towards the front, so every column top shows and nothing is hidden behind), depth-sorted drawing. L5 sometimes asks how many more make a solid box. Wrong answers: visible cubes only, columns × height, near misses.
  - **Coding & decoding** (`IQ_CODES`): A=1 numbers (L1), letter shift (L2), shift + reverse with two examples (L3), position-dependent shift (L4), A↔Z swap, backwards numbering or letter totals (L5). Wrong options apply a nearly-right rule. In the Urdu prompt, Latin words and codes are wrapped in U+2066/U+2069 (left-to-right isolate), or right-to-left text showed "4-15-7" as "7-15-4".
  - **Ordering puzzles** (`iqOrderGen`): 3–6 named people (English + Urdu names), marbles or points themes, comparison clues, "more than … but fewer than …" clues (L3+), a counting clue (L5). Clues are added until exactly one order fits (all permutations checked), then pruned so every clue is needed. Asks most / fewest / k-th / full order; options are names (max = number of people) or orders (max 6 for 3 people). Clues go inline as "(1) … (2) …" because question prompts don't keep line breaks.
  - Verified: 6,000 puzzles (8 types × 5 levels × 150) all generate, with 2/3/5/7 distinct wrong options (or the honest maximum), none equal to or valid as the answer, no undefined/NaN in prompts, solutions or figures; type-specific checks (series unambiguous, grid rule true, cube count true, cube views valid/invalid, wrong rotations not rotations); headless-Chrome renders of every type at levels 1/3/5 reviewed (which caught the reversed Urdu codes and the +/× look-alike); and the real generator screen saving every type and two mixes (all options valid, both languages present, largest doc 121 KB).

**Student list upload made findable, Test City, "Already in VSS" merit decision, and a demo/practice setup (Dec 2026, real report with a screenshot: "where to upload student list… unable to find upload list option"; plus "add one more column test city also flagged column student already part of vss, let the admin decide either student is to be counted in merit or not"; plus "make some demo account and demo contest to check the whole process")**.
  - **Findability**: the Student list was a collapsed `<details>` whose summary read only "Student list (0 students)". Now: a "⬆ Upload student list" button in the Contest Dashboard header (opens the section, scrolls to it, opens the file picker), the summary reads "Student list — upload or update", the section auto-opens when the list is empty, the file input is a visible "⬆ Choose file to upload" button, and "⬇ Download blank template (Excel)" (`downloadStudentTemplate()`, SheetJS) writes the headings with the Form B column pre-formatted as Text (`z:"@"`, 1000 rows) so Excel keeps all 13 digits.
  - **New columns** on `students/{formB}`: `testCity` (headers "Test City"/"Test Centre"/"Exam City"/"Centre"/"Venue"…) and `vssFlag` (headers "Already in VSS"/"VSS"/"Flagged"…, parsed by `isYesCell()`: yes/y/true/1/x/✓/flagged/haan). `findColIndex()` is exact-match after normalizing, so "City" never grabs a "Test City" column. Test city shows in the import preview, merit list, "no result" list, both Excel sheets, Response Entry search/cards, and is copied onto entered `examSubmissions` (`testCity`).
  - **Merit decision**: `students/{formB}.meritDecision` = "count" | "exclude" (absent = pending), plus `meritDecisionBy`/`meritDecisionAt`, written from a per-row select in the merit list (`data-vss-decision`, `canManageContests` only; read-only label otherwise). `computeCategoryResults()` sets `vssFlag`/`decision`/`notCounted` per row; `notCounted` rows are listed unranked like integrity-excluded ones ("Not counted" pill); pending flagged rows are ranked PROVISIONALLY (decided with the owner's wording "let the admin decide": counted until someone says otherwise, with a warning callout giving the pending count and a "Show only flagged" shortcut). Excel Merit sheet gains Test city / Already in VSS / VSS decision columns and "Not counted (VSS)" status. Merit list filters: test city (`cdCityFilter`) and "only VSS" (`cdVssOnly`); ranks stay category-wide. Re-importing never clears a decision (merge write, `meritDecision` isn't in the import record). No rules change: `students` writes are already `canManageContests()`.
  - **Demo / practice setup** (`renderDemoSection()`/`buildDemoData()`/`deleteDemoData()`, admin-only collapsed section at the bottom of the Contest Dashboard). Builds, per ticked category, a physical hand-built paper "DEMO Practice Round — PMC-N" (`demo:true`, `physical:true`, `SECTION_PRESET` sections, day 1 slot 1) from EXISTING questions via `demoQuestionsFor()` (12 MCQ non-IQ, 4 typed non-IQ, 4 IQ; this level's contest-ready ones first, then this level's others, then any level) without touching their `usedIn`; N (40/200/500) students per category (`demo:true`, Form B `99999` + level digit + 7-digit index, so never a real Form B), ~8% `vssFlag`, random test cities, Round 1/2 scores correlated with ability; and `examSubmissions` for ~85% of them (`demo:true`, `source:"manual_entry"`, `entryMethod:"demo"`, three fake entrant names) graded by the real `gradeResponse()` from a 1-parameter logistic ability model (`demoAnswerFor()`, difficulty tiers medium −0.8 / hard 0 / very hard 0.9) so p-values, discrimination and tie-breaks look realistic. Optionally creates demo `invigilator` and `contest_manager` logins (`createDemoLogin()`, same secondary-app trick as `addTeacher()`, refuses an email that belongs to a real account; an already-existing login is reused). Remove deletes demo papers, every result on them (including ones typed in while testing, found by contestId) plus any `demo:true` result, demo students, `resultSettings/demo_practice_round`, demo teachers docs; the Auth logins themselves remain (Spark has no Admin SDK). No rules change: all of it is admin-writable already. Verified in Node against code extracted from `index.html` (sections order M…T…I, round group "DEMO Practice Round", 200 students → 172 results/28 absent, decision "exclude" unranked, compute ~3 ms).

**Scanner rewrite, live auto-capture camera, and scanned copies kept as proof (Dec 2026, real report: "two student scanned copies… performing poor on camera results… make it dynamic, when camera can understand sheet corners it should lock automatically… image quality can be poor and angle can be poor"; the "Couldn't find the four black corner squares" message; and "at admin dashboard we also need that scanned copy to verify and keep it as proof")**. This supersedes the physical-rounds note above that "the photo never leaves the device".
  - **Why the old finder failed**: it searched only fixed corner zones (38% of the photo), used one global Otsu threshold capped at 110, and required a bounding-box fill ≥72%, so a rotated sheet (a square turned 25° fills ~64% of its box), a sheet not filling the frame, an upside-down/sideways photo, or a shadow over a corner all failed. Measured on synthetic photos: old finder failed rotated 25°/−40°, small-in-frame, upside-down, sideways and the harsh combo.
  - **New pipeline** (next to `findSheetMarkers()`, which stays as a fallback): `downscaleGray()` (≤900 px) → `sheetMarkerCandidates()` (adaptive threshold from an integral image, window ≈ min side/14, plus absolute dark <50; connected components anywhere in the photo; moment-based solidity and a rotated-bounding-box fill over 12 angles, ~1.0 for a square at any angle vs ~0.79 for a filled bubble) → `bestMarkerQuad()` (top 18 blobs, every 4-combination: convex, opposite sides ≤2.6×, long/short ≈ `RS_MARKER_ASPECT` 263/183, each blob's area vs the sheet scale AT ITS OWN CORNER (so strong perspective's big near squares / small far squares still match), solidity, and the share of all other blobs lying INSIDE the quad; returns the best 6) → `refineMarker()` (full-res dark-blob centroid) → `sheetMarkersOk()` (each corner square much darker than the paper just inside it; blur-proof) → `sheetSolutions()` tries every confirmed quad in both ways up and keeps the one where `layoutFit()` says this paper's bubbles really are there (fraction of multiple-choice rows whose bubble discs are darker than the gaps between bubbles, ≥ `RS_FIT_MIN` 0.7; right readings measured 0.92–1.00, wrong ones ≤0.56, including the 180° reading of the right corners). `sheetOrientationScore()` (header lines) only orders candidates. Then `readResponseSheetPixels()` flattens at 6 px/mm and `bestRowOffset()` nudges each multiple-choice row ±1.5 mm onto its printed outlines (typed rows use their column's median nudge) before reading bubbles.
  - **Verified** (headless Chrome, synthetic sheets drawn from `responseSheetLayout()`, perspective-warped onto a cluttered table, shadow, dimming, blur, noise, JPEG): 11 fixed cases all 36/36 (old: 5 failures); 40 random photos (any rotation, perspective ≤0.28, blur ≤2.4 px, noise, shadows): every accepted photo 100% correct (1,080/1,080), the rest refused, mostly sheets with a corner outside the frame; no false lock on a background with black squares, and a sheet with corners cut off is refused rather than misread. Desktop ~0.2–0.5 s per scan.
  - **Live camera** (`openLiveScanner()`, "📷 Scan with camera" in Response Entry; "🖼 Upload photo" keeps the file route, now without `capture` so gallery photos work): `getUserMedia` back camera (ideal 2560×1440), every 180 ms a ≤640 px copy runs `detectSheetCorners(…, {fast:true})` (~15 ms), the outline is drawn on a canvas over the video (amber → green with a progress ring), and after 4 steady frames (corner movement <2% of the diagonal) a full-resolution frame goes through the full checks; if refused it keeps looking ("Capture now" and "Upload photo" stay available). Verified with Chrome's fake camera fed a tilted, shadowed synthetic sheet: auto-captured in 1.2 s, 36/36, camera closed. Needs HTTPS (both hosts are).
  - **Scanned copy as proof**: `makeScanProof()` stores the flattened sheet (4 px/mm greyscale JPEG) and the original photo (≤1280 px JPEG), quality stepped down until both fit under ~900 KB (photo dropped as a last resort), in `scanProofs/{contestId}_{formB}` (same id as the result) = {contestId, formB, name, sheet, photo, scannedBy, scannedByName, scannedAt, score, totalQuestions}, written by `saveReEntry()` BEFORE the result so `examSubmissions.hasScan`/`scanAt` are only set when the copy really saved (a failed copy doesn't block saving the answers). `openScanProof(contestId, formB)` shows the flattened sheet with the SAVED answers drawn on it (green correct, red wrong, dashed blue the right bubble, typed answers printed by their box), the original photo, who scanned/saved and when, a warning if answers changed after the scan, the answer table, and download. Opened from the Contest Dashboard merit list's new "Scan" column (one 📄 per scanned paper; Excel gains "Scanned copy") and from Response Entry's "already entered" banner. **Rules change** (must be deployed): `scanProofs` read/create/update for `canManageContests() || isInvigilator()`, delete for `canManageContests()`. Demo removal also deletes demo scan copies.

**Categories, contest operations for physical rounds, response reviewer, dashboard redesign, scanner accuracy and load audit (Dec 2026, real report after the first real scans: "few mistakes in every photo… sometimes a filled question unmarked, sometimes a blank marked… Q7 had 6 options but the system 4… unable to find uploaded sheets and students… make the contest dashboard minimalistic… add VSS Sem 0–3 and RMC Grade 5… share a paper between PMC-6 and VSS Sem 0… Urdu optional… response reviewer role… pending/entered per category and centre… logo, one page, same options on every row… audit as if 100 people enter at once")**.
  - **Categories**: `LEVELS` = PMC-4..7, "VSS Sem 0".."VSS Sem 3", "RMC Grade 5" (stored as these exact strings), `LEVEL_FAMILIES`/`levelFamily()`, `LEVEL_SUFFIX_RE` (round grouping strips any category suffix), `normalizeCategory()` reads loose forms ("vss semester 1", "6", "RMC"). Progress charts hide categories with no work (`activeWorkLevels`, usage/upload tables). `curriculumExtra` type `"book_levels"` {bookId, levels} sets which categories a BUILT-IN book serves (Curriculum → "Which categories each book serves"); custom books keep levels on their own doc. Demo Form B prefix is now the category index (VSS/RMC digits collided).
  - **Copy to category** (`openCopyToCategory()`, Contests tab "⧉ Copy to category" on papers and sessions, `canManageContests`): new hand-built contests in the chosen category with the same `questionIds` and sections, `copiedFrom`, named `<round> — <category> — Day d, Slot s`; adds `usedIn` tags best-effort.
  - **Urdu optional**: `hasUrdu(q)`; an empty `promptUr` renders English only, full width (editor preview, `questionPreviewHtml()` with `config.noUrdu`, print view); `answerAreaHtml(q, noUrdu)` drops the Urdu instruction too; print toolbar "Urdu" toggle (`opts.urdu`). `backup-viewer.html` NOT updated (still shows an empty Urdu box).
  - **Bubble sheet**: every MCQ row has the paper's largest option count (`nOptAll` in `responseSheetLayout()`); a scanned letter beyond a question's options is flagged and graded wrong; entry buttons extend to show it. SundarSTEM logo in the header (x 12–25 mm, clear of the corner-square checks). Prints on exactly one A4 page: named `@page rs` with zero margin, and `body.rs-printing > :not(#modal-root){display:none}` (the visibility-hidden app behind the overlay had added a blank page; verified via Playwright PDF page count).
  - **Scan accuracy**: `readBubbles()` judges each row against its own empty bubbles (base = second-lightest; filled if lift ≥ `RS_LIFT_FILLED` 0.22, or dark ≥ 0.45 with lift ≥ 0.15; lift ≥ 0.10 = "light mark — check"). `alignSheetRows()`: per-row wide search (±min(2.5, 0.45×row/spacing) mm), robust quadratic surface fit (`fitSurface()`/`solveLinear()`, outliers > 0.9 mm dropped), narrow re-search; typed boxes use the surface; each bubble sampled at 5 points ±0.4 mm (max). `RS_FIT_MIN` 0.8 (a wrong candidate on curled paper scored 0.72). Live camera tries `ImageCapture.takePhoto()` (full sensor resolution) before a video frame. Measured on synthetic photos with pen/pencil/light-pencil/half fills, smudged and ticked blank rows, lens barrel, paper curl and 720p frames: right 820, flagged 6, silently wrong 2 (both half-fills on one extreme-lens photo; old rule 807/19/2); random-angle regression 1078/1080 right, 2 flagged, 0 wrong.
  - **Response Entry rework** (phone-first): pick paper + CENTRE (`reCenter`; centres from `settings/studentSummary` = {centersByCategory, countByCategory, total, updatedAt}, written by `writeStudentSummary()` after every student import and demo build/remove). Students loaded by `query(category==, center==)` (`loadReStudents()`, cached per device in localStorage keyed by the summary's `updatedAt`); results live via `onSnapshot(contestId==, center==)` (`subscribeReSubs()`, stopped on tab switch). Lists: To enter / Entered / Needs fixing. Sticky entry top/bottom bars, 42 px tap targets, no auto keyboard on touch. `saveReEntry(c, graded, force)` is a `runTransaction`: if the saved doc's `updatedAt` ≠ `reLoadedVersion` (set when the student was opened) it returns `{conflict}` and the review dialog asks before replacing; a live banner (`reCheckLiveConflict()`) warns as soon as a colleague saves the open student. Results gain `center`, `verifyStatus` ("pending" when scanned, "no_scan" when typed), `verifyNote`, `verifiedBy/ByName/At` (reset on every re-save). Students gain `center` (headers "Test Center"/"Centre"/"Venue"…; "Test City" no longer matches Centre/Venue).
  - **Response reviewer role** (`response_reviewer`, `isResponseReviewerUser`, only the new **Verify Responses** tab `data-tab="verify"`, `renderVerify()`/`renderVfList()`/`openVfItem()`): per paper + centre, lists To check / Needs fixing / Verified / Typed; shows the flattened sheet with the saved answers drawn on it (`drawSavedAnswersOnSheet()`, shared with `openScanProof()`; "blank" written on blank rows), "✓ Correct — next" / "✗ Needs fixing" (note required). Admins and contest managers can use it too. **Rules** (deploy required): `isResponseReviewer()`; may update ONLY `verifyStatus/verifyNote/verifiedBy/verifiedByName/verifiedAt` on `manual_entry` results; may read `scanProofs`; role added to the teachers role list; contest managers may also write `settings/studentSummary`. Demo setup can create a demo reviewer login.
  - **Contest Dashboard redesign** (`renderContestDashboard()`; tabs Overview / Merit list / Questions / Students / Settings; round select + category chips incl. "All"): results are LIVE (`onSnapshot` over the round's papers in chunks of 30, `cdScheduleRender()` redraws at most every 1.5 s and never under the cursor). Overview (`dashProgress()`): KPIs (on list, results in, pending, scanned, waiting for a check, verified, sent back) + tables by category and by centre with progress bars + papers + entries by person. Merit list gains a Centre column and filter. Merit rules and Demo moved to Settings; student upload to Students. `itemStatsFromSubs()` now builds one answer map per submission (was a linear find per question per student).
  - **Load audit** (Spark: 50k reads, 20k writes per day): invigilators and response reviewers use `startLeanSubscriptions()` — only physical sessions/papers (`where physical==true`, papers of physical sessions by `sessionId in`) and those papers' questions (`documentId() in`, `loadLeanQuestions()`), no question bank/assignments/curriculum; measured ~100 reads to open a phone in the e2e test. Firestore runs with `persistentLocalCache` (multi-tab) so reopening within ~30 min bills only changes; `loadStudents()` (dashboard) reuses a localStorage copy while `studentSummary.updatedAt` is unchanged. Routine entries/verifications no longer write an activity-log line (only overwrites and send-backs do). Estimated exam day, 5,000 students / 100 phones / 20 centres: writes ≈ 5k results + 5k scan copies + 5k checks = 15k (under 20k); reads ≈ 100 phones × ~300 to open + ~5 listeners per entry × 5k ≈ 55k — at or just over the free daily limit, so for a full-size exam day Blaze with a small budget alert is recommended (cost is cents).
  - **Verified end to end**: the real `index.html` in headless Chromium (Playwright) with an in-memory Firebase stand-in (`fake/firestore.js` etc. in the scratchpad, not in the repo): 22 checks — dashboard tabs and live update, copy to category, one-page sheet PDF, invigilator-only tab, phone entry and save (centre/verify fields), list counts updating, live colleague warning, overwrite confirmation, lean read count, reviewer verify; zero page errors.

**QR response sheets, per-round student lists, roll numbers, reviewer corrections, entry team blind to scores (Dec 2026, real request: "response sheet unique for every individual with name, Form B, district, test center and a QR code... invigilator only opens camera, QR detects the student... manual plan B if QR fails... a blank-QR sheet for a student at the wrong centre asks for Form B... reduce processing time, camera takes long to start... short roll numbers up to ~600... reviewer can correct himself or send back... response entry team should not see score or correct answer... only admin sends sheets and papers to centres... portal should handle upcoming contests")**.
  - **Student lists are per round**: `students/{roster}__{formB}` with `roster` = `roundSlug(paperRoundGroup(c))` (`rosterOf(c)`, `studentDocId()`), plus `round`, `rollNo`, `fatherName`, `testDay`, `gender`. `loadStudents(group, force)` queries `roster==`; the cache is `studentsCache`/`studentsCacheFor` (localStorage key per roster). Summaries are `settings/studentSummary_<roster>` (`studentSummaries[roster]`, `loadStudentSummary(roster)`, `writeStudentSummary(group)`; includes `maxRoll`). Old flat `students/{formB}` docs (no `roster`) are simply not read any more. Dashboard Students tab imports into the round selected at the top; "Download this round's list" exports it. Merit-decision writes use the cached doc id; a bulk "Set all N undecided to Count / Don't count" button sits in the VSS callout.
  - **Roll numbers** (`previewStudentImport()`): from a "Roll No" column if present; otherwise students already on the round keep theirs and new ones get the next free numbers in (centre, test day, category, name) order; "Renumber everyone from 1" when the list already has numbers. Shown as a `.re-roll` badge in Response Entry cards/entry/review, Verify, merit list and Excel; Response Entry search treats ≤5 digits as an exact roll number.
  - **QR sheets**: `responseSheetHtml(c, who)` with `who` = `{student}` or `{spare:n}` uses `sheetPersonalHeader()` (fields left of x=147 mm, QR at `RS_QR` {x:150,y:10,s:28} mm, instructions y 39–54.5; everything from y 56 is the unchanged layout, so the scanner's geometry is identical). QR text is 24 digits: `9` + `contestQrCode(c.id)` (6-digit FNV hash) + Form B padded to 13 (zeros = spare) + 4-digit roll/spare no, encoded Numeric with ECC Q → version 1 (21×21, ~1 mm modules). `qrSvg()` uses qrcode-generator 1.4.4 (cdnjs, lazy `loadQrGen()`); decoding uses the native `BarcodeDetector` when available, else jsQR 1.4.0 (jsDelivr, `loadJsQR()`, preloaded by `preloadScanLibs()` when Response Entry opens). `openSheetPrintDialog(c)` (admins/contest managers only; Response Entry "🖨 Sheets" and the physical print view) prints personal sheets per centre sorted by roll, then N spares per centre, or one blank sheet; `renderResponseSheetPrint(c, pages)` puts one sheet per A4 page (`break-after:page`).
  - **Scan pipeline**: `scanFromCanvas()` finds corners once (`detectSheetCorners(..., {all:true})`), `readSheetQr()` decodes a full-resolution crop of the QR area mapped through each candidate homography (then the whole photo as fallback), switches to the QR's paper if it's another physical, non-archived paper (`qr.otherPaper` otherwise), and passes the same corner candidates into `readResponseSheetPixels(..., sols)` → `sheetSolutions(..., solsIn)`. `handleScanResult()` routes: QR Form B → `findStudentForScan()` (local list, else one `getDoc`) + `existingEntryFor()` → `openStudentWithScan()`; spare or unreadable → `openWhoIsThisPopup()` (shows `headerCropDataUrl()`, finds by roll (`findStudentByRoll()`, one query if not local), Form B or name; "Not on the list" → `openAdHocStudentPopup(c, prefill, scanRes)`). A QR that belongs to a different student than the one open asks before switching. Results gain `rollNo`, `roster`, `fatherName`, `testDay`, `qrMatched`, and `center` = the invigilator's centre with `listedCenter`/`centerMismatch` when the list said elsewhere; `subscribeReSubs()` also listens to `listedCenter==` so the listed centre doesn't show them as missing.
  - **Camera**: `getCamStream()` asks for 1920×1080 with continuous focus and keeps the stream for 90 s after closing (`releaseCamStream()`; `stopCamStream()` on leaving the tab or page hidden), so the next sheet opens instantly; frames checked every 120 ms on a 560 px copy, locks after 3 steady frames; `ImageCapture.takePhoto()` only when the stream is under 1000 px. After a scanned save the camera reopens automatically (`reAutoCamera`, checkbox, localStorage `pmcqb-re-autocam`).
  - **Blind entry team**: `canManageContests` gates every score display in Response Entry (pills, banners, review, toasts, conflict text) and Verify; `drawSavedAnswersOnSheet(..., showKey)` draws saved marks plain blue without the answer ring for reviewers. The print button is admin/contest-manager only. Note: invigilator phones still load the paper's question docs for marking, so a technical person could find the key in browser data; true secrecy would need marking moved off the phone.
  - **Reviewer corrections**: Verify has ✓ Correct / ✎ Fix it / ✗ Send back. While fixing, `#vf-work` gets `.vf-split`: sheet and answer list side by side on wide screens (sheet sticky), stacked on phones with the sheet pinned in the top 44vh; tapping or focusing a row scrolls the sheet to that question (`showOnSheet()`), and Save/Cancel (`.vfx-bar`) stay pinned at the bottom. `openVfFix()` edits letters/typed answers, re-marks with `gradeResponse()`, and in a transaction (refuses if `updatedAt` changed) writes answers/score/updatedBy/entryHistory (`kind:"reviewer_fix"`) plus `verifyStatus:"ok"` and a note listing the changes. **Rules** (deploy needed): reviewer update keys extended with `answers, score, scorePercentage, completelyFilled, updatedBy, updatedByName, updatedAt, entryHistory`; contest managers may write `settings/studentSummary_*`.
  - **Round 3 file**: `~/Downloads/Round3_Students_Upload_Ready.xlsx` (made outside the app from the master file): 619 students, roll 1–619 sorted by centre (Lahore, Karachi, Multan), day, category, name; VSS P3/V6/V5 → VSS Sem 0/1/2; "Already in VSS" = Yes for PMC students with a VSS SSID (423); Retake score kept as its own column (not merged into Round 2); second sheet lists roll ranges per centre/day/category.
  - **Verified**: Playwright on the real `index.html` with the in-memory Firebase stand-in (scratchpad, not in repo), 34 checks — per-round import preview of the real 619 file, 20 personal/spare sheets → 20 printed pages, invigilator scans of real rendered sheets photographed tilted/shadowed (opens the right student by QR in ~0.6 s, 27/27 bubbles), spare sheet → roll lookup across centres → saved with actual/listed centre, covered QR → asks, upside-down photo, 12 random photos (11 opened correctly with all answers right, 1 refused, none wrong), no scores or print button for invigilators, reviewer fix re-marked and verified; plus the earlier 22-check regression run on the new data shape.

**Day/slot hidden for single-sitting rounds (Dec 2026, real request: "don't mention day and slot if there is 1 day and 1 slot")**: `isSingleSitting(c)` is true when every paper in the paper's round group is Day 1 Slot 1. `sittingText()`, `paperShortLabel()` (category, plus "Day d · Slot s" only when needed) and `paperDisplayName()` (drops a trailing " — Day 1, Slot 1" from the stored name) are used by `contestPaperLabel()`, the Response Entry/Verify paper menus, response sheet headers and title, the print view title/answer key/solution manual, the ZIP answer-key image, the Contests/Archive/Upload/Dashboard paper tables, and the Post Processing sitting lists. Stored names are NOT renamed (questions' `usedIn` tags match by name). New 1-day 1-slot sessions are named without the suffix (`sessionPaperName()`); `commitSessionBuild()` tags `usedIn` with the paper's actual stored name, and `deleteSession()` matches both forms. Copy-to-category omits Day/Slot when the source round is single-sitting. Data tables keep their Day/Slot columns.

**Student profiles, Registration Desk, cash prizes, auto paper builder, more IQ types, active-only assignments (Dec 2026, real request: "student information entered independently of any contest ... CSV upsert on Form-B, never duplicate ... photos ... Contest Registration Manager role ... verify original Form-B, smart card, parent's ID, match the face, capture a photo if missing, check-mark/clear buttons, remark, then a roll number ... every action logged ... cash prizes per category and a ceremony sheet ... photos for Round 3 students ... auto-build 10 MCQ + 5 numerical + 15 IQ per paper, compact printing, IQ difficulty by category ... teachers see only the latest active assignment, completed ones archived, review balanced only on active work, each teacher reviews 24 of the others'")**.
  - **Profiles** (`studentProfiles/{formB}`, bio only: `PROFILE_FIELDS`) + **photos** (`studentPhotos/{formB}` = {photo ≤320 px JPEG data URL ~20 KB, source}) kept separate so lists stay light. Students tab (`renderStudentsTab()`, `canManageContests`): list/search/filter, add one (`openProfile(null)`; an existing Form B opens instead), CSV/Excel import (`previewProfileImport()`: matched on Form B, only non-blank cells written, preview of new/changed/unchanged), photo ZIP import (`importPhotoZip()`: files named by Form B, unknown names reported), export, "⇪ From a round's list" (`profilesFromRoundDialog()`: profiles for students already on a round list, only missing fields filled), per-profile edit, photo capture (`openPhotoCapture()`: camera with front/back switch or file), enrolments and history. `loadProfiles()` caches in localStorage keyed by `settings/profilesMeta.updatedAt`.
  - **Enrolment** stays the per-round record `students/{roster}__{formB}` (`enrolmentRecord()`, `openEnrolDialog()`, per-profile Enrol), so Response Entry, scanning, the dashboard and merit lists are unchanged; a student can be in any number of rounds. The Contest Dashboard round import also upserts profiles, and has "Don't give roll numbers now — the desk gives them" (`cd-leave-rolls`).
  - **Audit**: `studentAudit/{auto}` (append-only; `auditStudent()`; kinds profile_created/profile_updated/import/photo/photo_import/enrol/registration) with who/when; per-profile History and the desk's 📜 Log (`renderRegLog()`, Excel download) read it (managers only).
  - **Registration Desk** (`renderRegDesk()`, tab `regdesk`; role `registration_manager` = "Contest Registration Manager", only this tab, lean data loading like invigilators; admins/contest managers too). Pick round + centre; live list (`onSnapshot` roster==/center==) with Waiting / Verified / Not verified; search Form B, roll or name; 13 digits not on the list → `rdWalkIn()` (finds/creates a minimal profile with `walkIn:true` and enrols). `openRdStudent()`: photo on record next to "Take a new photo", details, four checks (`REG_CHECKS`: original Form-B, smart card, parent's ID, face) each with ✓/✗ (click again clears), remark; Verify needs all four ✓, "Not verified" needs a remark. `rdSave()` is a transaction: keeps an existing roll or takes the next from `rollCounters/{roster}` (max(counter, highest known roll+1)), writes `registration` {status, checks, remark, by, at, rollNo} + `regHistory` (last 10), then shows the roll number big. Dashboard Overview shows "Verified at the desk".
  - **Prizes**: `resultSettings/{round}.prizes` {category: [{rank, title, amount}]}, `prizeTie` each|split, `prizeOrder` last_first|first_last, edited in Dashboard → Settings (`renderPrizeSettings()`, copy to all categories). `prizeAwards()` follows the tie rule (each = every tied student gets that position's prize; split = they share the positions they take; uncovered positions say "tie above"); excluded/not-counted students never win. `openCeremonySheet()` (Settings or Merit list) prints per category in announcement order with name, father, school, district, score, roll and amount, plus Excel with phone numbers.
  - **Assignments** (`currentAssignmentEntries()` rewritten): a round = assignment docs sharing a name (`assignmentRoundKey()`). For each teacher only their LATEST non-completed round is active (`teacherActiveRoundKey()`, memoised per `assignments` array); older rounds are completed/archived for them (My workload: "In progress"/"✓ Completed" pills; "Completed assignments (N)"). Admin "Assignment rounds" card (`assignmentRounds()`, Mark completed / Reopen → `status:"completed"` on every doc of the round); "+ Start new round" offers "Mark all earlier rounds as completed". "Edit current assignments" skips completed docs.
  - **Difficulty split optional (Dec 2026, real request: "it's difficult to make 2 questions in three difficulty levels -- make difficulty level optional")**: `difficultyRequired(a)` is true only when an assignment has `difficultySplit:"required"` (missing = optional). Only then do the editor's save guard, the live balance hint, the IQ generator's per-difficulty quota and "Fill my assignment" mix, the roster's "uneven difficulty" badge and the coloured split readout apply; otherwise any difficulty counts toward the chapter target ("any difficulty is fine"; IQ "Fill" uses the category's difficulty plan). Set per round: the assignment form's "Require an even Medium / Hard / Very Hard split" checkbox (saved on every doc) and the Rounds card's Required/Optional toggle. Auto-build papers has "Difficulty (MCQ / number): Any — not required" (default) or "Balanced mix when possible" (`abPickBalanced()`). The blueprint session builder still uses per-difficulty cells.
  - **Reviews**: `eligibleReviewerCandidates()` = teachers with an active assignment; `reviewLoadFor()` counts only reviews on `activeAssignmentQuestions()` (author's active chapter/category, made after that assignment), so past rounds never tilt balancing. "⚖ Distribute reviews" (`openReviewDistribution()` / `planReviewDistribution()`): active-round questions not locked and not reviewed (drafts optional, re-balance pending optional) get a reviewer by rotation (author i's k-th question → (k+i)-th of the other teachers), then a pass evens totals; 500 simulated runs of 4×24 always gave 24 each, 8 per colleague, never self.
  - **Auto-build papers** (`openAutoBuilder()` / `runAutoBuild()`, Contests tab, `canManageContests`): one paper per ticked category; counts (default 10 MCQ / 5 number / 15 IQ), round name (questions tagged for it first, `abPick()` spreads across chapters and orders easy→hard), per-category topic choice for MCQ and number separately, skip already-used, physical, compact print, **test paper** (`test:true`, "TEST — …", never tags `usedIn`). IQ: generated fresh (admin only; saved as finalized questions with `generator.forContest`/`test`) at `iqLevelPlanFor(category)` or taken from locked bank IQ questions. Sections = `SECTION_PRESET`. `deleteTestPapers()` (admin) removes test papers, their results/scans, the IQ generated for them and test-only round lists; profiles untouched.
  - **Print layout**: print view "Layout" one column / compact two columns (`.print-page.compact .q-list` columns, ×0.88 text, Urdu under English) and "Working space" as set by each teacher / none / small / medium / large for all; saved on the paper as `printLayout`.
  - **IQ**: 15 more families (`IQ_FAMILIES` entries matrix, fseries, oddfig, fanalogy, views, numana, tri, letters, ratio, symbol, dir, liar, syl, elim, words) with mixes for pattern/spatial/logic/verbal; `IQ_CATEGORY_MIX` + `iqLevelPlanFor()` set level shares per category (PMC-4 mostly 2–4 … VSS Sem 2 mostly 5); generator has "🎯 Difficulty by category" (uses the youngest ticked category) and 15-question batches. `iqtest.js` (devtools) generated 6,900 puzzles across all 23 types: no wrong option equal to the answer, no duplicates, enough options. IQ chapters (`isIqChapter()`) are hidden from the Curriculum Map and the question editor's book/chapter lists (kept for the generator and assignments).
  - **Rules** (deploy needed): `isRegistrationManager()`; role list; `students` read + desk-only update (`registration, regHistory, rollNo, updatedAt`) and walk-in create; `studentProfiles` (read: managers/invigilators/desk; write: managers; desk photo-flag update and walk-in create); `studentPhotos`, `rollCounters` (managers + desk); `studentAudit` append-only (create with own email, read managers); contest managers may write `settings/profilesMeta`.
  - **Round 3 photos**: `pmcqb_devtools/r3photos.py` (outside the repo) matched the 619 Round 3 students to "PMC Participants.xlsx": 500 photos, 57 Google-account pictures only, 7 failed downloads, 55 not in the sheet → `~/Downloads/Round3_Photos.zip` (import via Students → 🖼 Import photos) and `~/Downloads/Round3_Photo_Report.xlsx`.
  - **Verified**: Playwright on the real `index.html` with the in-memory Firebase (`pmcqb_devtools/fake`, `pw/e2e.js`), 42 checks, repeated 4×: profiles (add, no duplicate, CSV upsert keeping blanks, photo ZIP, enrol, audit), curriculum hides IQ, prizes + ceremony with a tie, rounds card, balanced distribution, teacher sees only Round 3 (24 not 54), auto-build 10/5/15 test paper and its deletion, compact print, generator 15 mixed PMC-7 puzzles, registration desk (only tab, checks gate, rolls 1 and 2 from the counter, photo from file, rejection needs remark, walk-in, audit, counter).

**Event Coordinator role, contest-stage dashboard, edit/add students at any stage, management downloads, import previews (Dec 2026, real request: "Student data import ... preview before saving: new students, updated students, errors, and students whose photo is missing ... Event Coordinator (focal person) ... call and message students who must attend on contest day ... confirmed / not coming / no response, reason, accommodation 1 or 2 days, max 1 guest ... one-tap status buttons, comment box, call log ... no scores ... pre-contest dashboard KPIs ... then Registration Desk, Responses, Results ... Admin and Contest Manager edit/add students at every stage ... only they download files")**. Decided with the owner: the Response Reviewer stays as it is (check, ✎ fix, send back), no separate view-only account; students are given to coordinators by an admin split.
  - **Calling list** `contactList/{roster}__{formB}` (same id shape as `students/`): contact fields copied by `contactFields()` from the round list + profile (name, father, phone, WhatsApp, city, district, category, centre, school; never scores), `coordinatorEmail` (lowercase)/`coordinatorName`, attendance `status` ("" | confirmed | declined | no_response), `statusAt`, `reason`, `accommodation` ("" | none | 1 | 2), `guests` (0/1), `callLog` [{at, by, byName, outcome, note}] (`CALL_OUTCOMES`), `callCount`, `lastContactAt`, `lastOutcome`, `history` [{at, by, byName, change}]. Kept apart from `students/` because Firestore can't hide fields: a coordinator can read only their own contactList docs, so they never receive a score. `saveContactChange()` / `logContactCall()` are the only writers (arrayUnion history/log). Setting a status other than confirmed clears accommodation and guests. "Pending" everywhere = not confirmed and not declined; accommodation and guests count confirmed students only.
  - **Role** `event_coordinator` ("Event Coordinator", `isEventCoordinatorUser`): only the **Calls & Attendance** tab (`data-tab="coord"`, `renderCoord()`), phone-first. No data subscriptions at all (`startDataSubscriptions()` returns early); `renderCoord()` listens to `contactList where coordinatorEmail == me` (`coUnsub`, stopped on tab switch/sign-out). Round select if several, KPIs, filter chips To call / No response / Confirmed / Not coming / All, search, cards with a 📞 `tel:` button. `openContactPanel(getC, onChange)` (shared with managers): Call + WhatsApp (`waLink()`, 03xx → 923xx) buttons, three status buttons, accommodation and guests (only when confirmed; guests 0 or 1), comment, "Log a call" (outcome + note), call list, change history; managers also get a coordinator select and "✎ Edit student details".
  - **Contest Dashboard** tabs are now Pre-contest → Registration Desk → Responses (the old Overview) → Results (the old Merit list) → Questions → Students → Settings; default tab Pre-contest. **Pre-contest** (`renderDashPrecontest()`, live via `ensureCdContacts()`): KPIs (on list, contacted, confirmed, declined, pending, stay 1 day, stay 2 days, guests, not assigned), coordinator activity table (assigned, contacted, progress, confirmed, declined, no response, not called, calls logged, calls today, last activity), by-category table, filterable list → contact panel. "👥 Assign to coordinators…" (`openCoordAssignDialog()` / `planCoordSplit()`): tick coordinators, category, centre, split evenly (contiguous by city), by city or by category, only-unassigned (default, evens out existing loads) or re-split everyone (calls/statuses kept, reassignment logged in history); batch `set(..., {merge:true})`, audited. **Registration Desk** (`renderDashRegistration()`, round list kept live by `ensureCdStudentsLive()`): KPIs incl. "Confirmed attending, not yet arrived", by centre, by desk person, list with checks/remark/by/when and the attendance status.
  - **Edit / add students at any stage**: "+ Add student" in the dashboard header and the Students tab's new list (`renderRoundStudentTable()`); clicking a row in Registration/Students, a name in Results, or "✎ Edit student details" in the contact panel opens `openRoundStudentEditor(group, formB)` (`ROUND_EDIT_FIELDS`). Saves the round doc, the profile (`PROFILE_SYNC_KEYS`, creates one if missing) and the contactList doc if present; refuses a duplicate roll number; audited; rewrites the round summary when centre/category/roll changes.
  - **Downloads** (admins/contest managers only): the dashboard's "⬇ Download" opens `openDashDownloads()`: Student list (`exportRoundStudentsExcel()`), Attendance & accommodation (`exportAttendanceExcel()`: Summary incl. per-coordinator, Attendance, Accommodation, Call log sheets), Registration status (`exportRegistrationExcel()`), Responses (`exportResponsesExcel()`: one sheet per paper, every answer, who entered, check status), Results (existing `exportResultsExcel()`); scoped to the selected category; each download goes to the activity log. The desk's 📜 Log download and the scanned-copy ⬇ Download are now hidden from everyone but admins/contest managers. (The Upload tab's question-image downloads for the uploader role are unchanged; uploaders need them for Quilgo.)
  - **Import previews**: `previewProfileImport()` now shows KPIs new / updated / unchanged / errors / photo missing; errors by spreadsheet row (no Form B, not 13 digits (skipped unless ticked), new student without a name), warnings (letters in Form B, repeated Form B, unknown category), the students without a photo, and "⬇ Download problem list". `importPhotoZip()` previews first: files matching a student, replacing an existing photo, files with no matching student, students still without a photo (downloadable list), then "Import N photos".
  - **Rules** (deploy needed): `isEventCoordinator()`, role added to the teachers list, new `match /contactList/{id}` (read: managers, or coordinator if `coordinatorEmail == auth email`; create/delete: managers; update: managers, or the assigned coordinator touching only status/statusAt/reason/accommodation/guests/callLog/callCount/lastContactAt/lastOutcome/history/updatedAt/updatedBy/updatedByName; `validAttendance()` on every write: guests int 0–1, status and accommodation in their lists).
  - **Verified**: Playwright e2e (`pmcqb_devtools/pw/e2e.js`), 63/63: import preview counts and photo-missing, ZIP preview before saving, dashboard tab order, pre-contest KPIs, assign evens the load and copies no scores, manager records attendance, registration stage, add and edit a student (list + profile + calling list), the five downloads, coordinator sees only their tab and no scores, tel/WhatsApp links, confirmed + 1 day + 1 guest + comment + two calls + history saved, list updates.

**VSS classes asked at the registration desk (Dec 2026, real request: "for these students at reg desk ask them how many classes you took in VSS and let that reg desk account enter that number")**. For a student whose round-list doc has `vssFlag` (the "Already in VSS" column; for Round 3 only the 15 students selected for VSS from PMC Summer 2026 R2), `openRdStudent()` shows a gold box asking "How many VSS classes did you take?" with a number field (`#rd-vss-classes`, 0–999); Verify stays disabled until a whole number is entered (0 allowed). Not verified can be saved without it. Stored as `registration.vssClasses` (so it also lands in `regHistory` and the `studentAudit` entry) -- deliberately inside `registration`, which the desk may already write, so **no rules change**. Re-opening a student pre-fills the last number. Shown: desk list cards ("⚑ Already in VSS — ask how many classes"), `auditText()`, dashboard Registration tab (Remark column), Results merit list (under the VSS decision select, so the Count/Don't count decision can use it), merit Excel ("VSS classes taken"), registration Excel. Verified in e2e (66/66 with the placeholder removed: verify disabled until entered, saved with the registration and audit, not stored for a non-VSS student).

**Admin can mark a student "Already in VSS" in the portal (Dec 2026, real request: "those who will be marked yes to vss by admin should be asked at reg desk about vss classes")**. `ROUND_EDIT_FIELDS` gained `vssFlag` (a No / Yes select in `openRoundStudentEditor()`, i.e. Contest Dashboard → any student → edit), written to the round doc's existing `vssFlag` and audited (`Already in VSS: "No" → "Yes"`). The desk's question, the merit-list Count / Don't count decision and the downloads all read that same field, and the desk list is live, so a student an admin marks Yes is asked about VSS classes at the desk straight away (and one switched to No stops being asked). No rules change. For Round 3 the upload file has exactly 7 Yes (the PMC Summer 2026 R2 qualifiers who were on the VSS summer roster).

**Printed paper redesign: no answers in the question paper, document type in the header, full PDF file names (Dec 2026, real report with a printed Round 3 PMC-7 PDF: "paper format is not good ... name the paper with its type and name ... naming of downloaded pdf should reflect complete detail ... the question paper includes answer key that is not needed")**. `renderPrintView()` rewritten:
  - **"Print" selector** (`PRINT_DOCS`): Question Paper (default) / Answer Key / Solution Manual / Answer Key and Solutions. The question paper no longer contains the answer key or solution manual; those print as separate staff-only documents. The per-print option shuffle is kept in the view state (`opts.seed`) while switching between the paper and its key, so a key printed from the same window matches that shuffled paper (reshuffling clears it).
  - **Header**: logo, "Pakistan Math Contest (PMC) · a SundarSTEM project", the round name (`paperRoundGroup()`) as the title, pills for category, sitting (only when the round has several) and the document type (e.g. QUESTION PAPER), and time / questions / total marks on the right. Student fields: Name, Roll number, Form B, School. An instructions line (physical papers: "Mark every answer on your response sheet."). "— End of paper —" at the end.
  - **Layout fixes**: a section heading is wrapped with its first question (`.sec-start`, break-inside avoid) in one-column layout. The old `break-after:avoid` heading split across pages and drew a huge empty grey box (visible on page 3 of the report). Tighter question boxes. `print-color-adjust:exact` on the header pills, section headings and option letters so they print without "background graphics". `@media print` drops the on-screen page padding.
  - **File names**: `printWithTitle(title)` sets `document.title` for the print (the browser's "Save as PDF" uses it) and restores it on `afterprint` (4 s fallback). `printFileTitle(c, docLabel, extra)` = round - category - sitting (if any) - document type - extra - date, file-safe, e.g. `PMC Fall 2026 Round 3 - PMC-7 - Question Paper - 30 Qs 60 min - 2026-12-12.pdf` (non-physical shuffled papers add "shuffled"). The toolbar shows the file name. Response sheets use the same naming ("Response Sheets - N sheets" / "Blank Response Sheet"). Each print goes to the activity log (`paper_printed`).
  - Verified by rendering the real `index.html` to PDF in headless Chromium (Playwright `page.pdf`): no answer key or solutions in the paper, section heading kept with its first question, pills print without background graphics, the key document prints on its own, and the print title is the full file name. e2e 66/66.

**Test run: test logins + reset a round's activity (Dec 2026, real request: "test the whole flow with dummy or real accounts and then delete the flow ... pre-contest, reg desk, response entry, review and admin dashboard ... deleteable even if performed over actual students")**. Contest Dashboard → Settings → "Test run — test logins and reset a round" (admin only, `renderResetSection()`, next to the demo section).
  - **Test logins** (`createTestLogins()`, `TEST_ROLES`): one login per ticked role (event coordinator, registration desk, invigilator, response reviewer, contest manager) as `<prefix>.<role>@<domain>` with one password, via the existing `createDemoLogin()` (teachers doc `demo:true`); refuses an email a real account uses. "Remove test logins' access" deletes those teachers docs (Auth logins stay; Spark has no Admin SDK).
  - **Reset this round** (`previewRoundReset(parts)`) for the round picked at the top. Parts: calls (`contactList` roster==), desk (registration/regHistory on the round list; `rollNo` only when the desk gave it: new `rollFromDesk:true` written by `rdSave()`, or an audit `registration` entry with `rollAssigned`; `rollCounters/{roster}`; walk-in round docs; walk-in profiles created at this round's desk (audit `profile_created` "walk-in" with this roster, or the round name in the summary) and their photos; desk photos put back: `saveStudentPhoto()` now keeps the replaced photo in `studentPhotos.prev`, and a reset restores it, or deletes the photo and sets `hasPhoto:false` if there was none), responses (`examSubmissions` + `scanProofs` of the round's papers), merit decisions, merit rules/prizes (`resultSettings`, off by default), and the round list itself (off by default; also `settings/studentSummary_<roster>`). Shows the counts, then requires typing the round name. Batched 400. Papers, questions, other rounds and profiles are untouched. `studentAudit` stays (append-only) plus a `round_reset` entry; activity log too.
  - **Rules** (deploy needed): the desk's `students` update allowlist gained `rollFromDesk`.
  - Profile screen wording (real report: "I already enrolled but it says not enrolled in any round"): a profile import is not an enrolment; the box now says so and points to "Enrol" / the round list upload, and when no round is offered it explains that no active round has a paper for that category yet (build or copy one; archived rounds aren't offered).
  - Verified: e2e 74/74 incl. reset preview counts, name-typed confirmation, calls/responses/desk records/counter deleted, desk roll removed but uploaded roll kept, desk photo restored to the earlier one and a desk-only photo removed, walk-in removed, real profiles and round list kept, reset recorded.

**One person, several contest-day duties (Dec 2026, real request: "assign a person multiple roles, e.g. response entry, reg desk and pre-contest at the same time, or a single role; roles can be increased or decreased from the admin end")**. `teachers/{email}.extraRoles` = array of extra staff duties (`STAFF_ROLE_TAB`: event_coordinator→coord, registration_manager→regdesk, invigilator→responses, response_reviewer→verify), held alongside the main `role`. `rolesOf(t)` = main role + valid extra duties; `isInvigilatorUser`/`isResponseReviewerUser`/`isRegistrationManagerUser`/`isEventCoordinatorUser` now mean "holds this duty" (main or extra). `staffOnlyUser` = the MAIN role is a staff duty: such a person sees only the tabs of every duty they hold (`staffTabs`, fixed order Calls → Registration Desk → Response Entry → Verify), lands on the first, and keeps the lean data loading (none at all for a coordinator-only login). Anyone else (teacher, contest manager, ...) keeps their normal tabs and gains the duty tabs; the gamify bar and IQ-generator checks now use `staffOnlyUser` so an extra duty doesn't take those away. Admin → Manage teachers has a "Contest-day duties" column: four checkboxes per person (the main role's own duty ticked and locked); ticking writes `arrayUnion`/`arrayRemove` on `extraRoles` and logs it; takes effect at the person's next sign-in/reload. **Rules** (deploy needed): `hasStaffRole(r)` (main role == r or r in `extraRoles`) now backs `isInvigilator()`, `isResponseReviewer()`, `isRegistrationManager()`, `isEventCoordinator()`. Verified in e2e (83/83): a desk-main login with coordinator + entry duties sees exactly those three tabs and can switch; a teacher with an entry duty keeps Bank/Assignment and gains Response Entry; admin adds and removes a duty.

**Any role for any staff member, several at once (Dec 2026, direct follow-up: "not only contest-day staff -- all staff, including present ones, can be assigned review, reg desk, response entry etc.; all roles should be given to any staff")**. Supersedes the duties-only version just above: `extraRoles` may now hold ANY role (validated in the teachers rule against the full role list). Client: `rolesOf(t)` = main role + `extraRoles`; `hasRole(t,r)`, `hasContentRole(t)` (teacher/qb_lead/admin/automation), `isAuthorRole(t)` (teacher/qb_lead). Tabs are the union of `ROLE_TABS[r]` over every role held (`visibleTabs`; `CONTENT_TABS`, `CONTEST_TABS`; admin = both + Admin; Review Students also via the `isStudentReviewer` flag), and `enforceTabForRole()` is now just "if the current tab isn't visible, go to `landingTab()`". The old one-tab blocks and `CONTEST_MANAGER_HIDDEN_TABS` logic are replaced by this. The "restricted" flags now mean "this role and nothing broader": `isExternalReviewerUser`/`isUploaderUser`/`isStudentReviewerOnlyUser`/`isContestManagerUser` are false once the person also has an authoring role; `isAdminUser`, `canFinalize`, `canManageContests` and the four duty flags use the full set; `staffOnlyUser` (lean loading) = only contest-day duties. Peer-review eligibility, team charts, the stale-reviewer sweep and the Kanban board use `isAuthorRole()` (Kanban: authors and admins only, no longer every non-automation account); coordinator lists and the external-reviewer comment badge use `hasRole()`. `setTeacherRole()` drops the new main role from `extraRoles` and moves pending reviews on if no authoring role is left. Manage teachers: "Additional roles" column (pills + "＋ Roles" → `openRolesDialog()`: every role with a one-line description, main role locked, confirm when adding Admin, writes the full `extraRoles` array, logged; removing the last authoring role reassigns their pending reviews). **Rules** (deploy needed): `me()`, `hasRole(r)`, `hasAnyRole(rs)` now back `isContentTeacher()`, `isAdmin()`, `isQBLeadOrAdmin()`, `isContestManager()`, the four duty checks and `isStudentReviewer()`. Verified (e2e 95/95): mixed uploader + contest manager + teacher gets the union and can author; desk + coordinator + entry duties only; teacher + entry; single uploader / external reviewer / contest manager / admin tab sets unchanged; external reviewer still read-only; admin adds three roles and removes two.

**Reviews card counts the current round; IQ text review (Dec 2026, real report with a screenshot of a teacher's rail: "290 / 24 total reviews — at the fairness cap ... 290/284 are from previous rounds, the active assignment has only 24 questions"; plus "build review for IQ questions generated automatically, send one contest to each teacher, 15 questions, with authority to edit Urdu or English")**.
  - **Reviews card** (`renderInsightsRail()`): `myReviewStats(email, onlyIds)` now takes an optional id set; the donut, legend and "N / cap" line count only reviews of `activeAssignmentQuestions()` (the same scope `reviewLoadFor()` and the cap already used). The "N to do" button still counts every pending review (old-round ones still need doing), with "· N still to do from earlier rounds", and "Earlier rounds: N reviews done" underneath. Admin → Review workload's per-person review donut uses the same active scope.
  - **IQ text review**: `questions.textReview = {contestId, contestName, reviewerEmail, reviewerName, assignedAt, assignedBy, status "pending"|"done", doneAt, changed, note}`. Contests tab → "📝 IQ text review" (`openIqTextReviewAssign()`, admins/contest managers): every active paper with IQ questions (`paperIqQuestions()` = `qType:"iq_puzzle"` in paper order), its progress (`textReviewProgress()`), a teacher select per paper (authors via `isAuthorRole()`), "Auto: one paper per teacher" (fewest papers first, avoiding the paper's own authors), "send again" option; batch-writes `textReview` on that paper's IQ questions. Teacher side: Bank rail card "IQ text review — N to check" → `openTextReviewPanel()`: numbered dots (green = fine, blue = edited), live preview with the answer, English and Urdu textareas, optional note (also posted as a comment), "✓ Fine as it is" / "Save text changes", ←/→; editing appends an `editHistory` entry. Figures, options and answers can't be changed here (the note is for those).
  - **Rules** (deploy needed): in `questions` update, `isTextReviewByMe()` lets the assigned reviewer change only `promptEn, promptUr, textReview, updatedAt, editHistory`, even on a locked question; `isTextReviewAssign()` lets admins/contest managers write only `textReview`/`updatedAt` (contest managers aren't content teachers).
  - Verified e2e 102/102: assignment of a paper's 3 IQ questions; teacher edits English+Urdu of a locked question (status stays finalized, history logged) and marks another fine with a note; a teacher with 30 old-round reviews sees them as "Earlier rounds", not against the cap.

**Coordinator role label (Dec 2026, real report: "I am unable to find role PMC coordinator / focal person")**: `ROLE_LABEL.event_coordinator` is now "PMC Coordinator (focal person)" (was "Event Coordinator"), with matching wording in the roles dialog, the test-logins list and the "no coordinators yet" hints. The stored role id stays `event_coordinator`, so rules and existing accounts are unaffected.

**Events: student lists, calls and the registration desk without papers (Dec 2026, real report: "to assign coordinator students, the student total depends on contest categories -- I haven't prepared the VSS contest so VSS students aren't included ... the student list, pre-contest and registration desk should be independent of contest preparation; response entry can depend on the contest")**. Round groups used to exist only as papers (`paperRoundGroup()` of `contests`), the dashboard's category chips came only from papers, and `openEnrolDialog()` skipped students whose category had no paper. Now:
  - `events/{slug}` = {name, categories[], date, archived, createdAt/By, updatedAt/By}, subscribed by everyone who uses rounds (`subscribeEvents()`, full and lean loading; `contestEvents`). Created/edited from the Contest Dashboard ("+ New event" / "✎ Event", `openEventDialog()`, admins/contest managers). An event IS a round group: papers named "<event name> — PMC-7" join it automatically, so the same roster/calls/desk data carries on into response entry and results.
  - `allRoundGroups(activeOnly)` = event names ∪ paper round groups; used by the dashboard round picker (paperless events marked "— no papers yet"), `rdRounds()` (desk), `roundsForCategory()` (profile enrol), `openEnrolDialog()` and `profilesFromRoundDialog()`. `levelsInRound(group)` = categories from papers ∪ the event's categories ∪ categories on the loaded student list; used for the dashboard chips (the chips redraw once the list loads), the round student editor's category select and the desk's walk-in category. Enrolment no longer skips any category. Download is enabled for any round. Response entry, results and the questions tab still use papers (`cdPapers()`), as intended.
  - Defaults: dashboard and desk open on a round with papers held on paper first, then the first active event. Fixed a race found while testing: lean loading set `dataReady.contests` after the FIRST of its two paper listeners fired, so a screen could pick its default round from half the data; it now waits for both (`gotSessions`/`gotContests`).
  - **Rules** (deploy needed): `match /events/{id}` read `isTeacher()`, write `canManageContests()`.
  - Tests: e2e serves the CDN libraries from `pmcqb_devtools/pw/libs` and loads pages with `domcontentloaded` (slow CDN downloads were failing runs at random). 110/110, incl. a paperless event listed, its 2 students counted and offered to coordinators with their category chip, creating an event, and the desk picking it.

**Test day and centre on every calling record (Dec 2026, real request: "two test days, 12 and 13 Dec ... for the PMC coordinator it's important to know which student is called on which day and which centre")**. The Round 3 upload file already carried "Test Day" (Sat 12 Dec / Sun 13 Dec) and "Test Center" for all 621 students, and the round import already stored `testDay`; what was missing was the calling list. `contactFields()` now copies `testDay` and `testCity` too (and the round-student editor's contact sync includes them). `dayCentreText(c)` ("📅 Sun 13 Dec · 📍 Lahore") is shown on every coordinator card and in bold at the top of the contact panel (a gold "not on the list — ask the admin" note if missing). Coordinator view gets day chips ("📅 Sat 12 Dec (n)") when their students span several days, and the status chip counts follow the chosen day. Pre-contest gets a "By test day and centre" table (assigned, confirmed, declined, pending, stays, guests, expected people), a test-day filter, Test day / Centre list columns, and "⟳ Refresh contact details" (re-copies name/phone/WhatsApp/city/district/category/centre/school/test day from the round list + profile onto existing calling records; coordinator, calls and statuses untouched) for records assigned before this change. Attendance Excel gains Test day / Test centre columns and a "By day and centre" sheet. No rules change (managers write those fields; coordinators still only touch attendance fields). e2e 113/113.

**Assign coordinators by district/city/centre/category, choosing per group (Dec 2026, real report: "when I tried to assign by cities it never asked me which district to assign to which coordinator")**. `openCoordAssignDialog()` now has split modes Evenly / By district / By city / By test centre / By category (`COORD_GROUP_MODES`, `coordGroupKey(s, mode)`: district falls back to city and vice versa, centre to test city). In a group mode the dialog lists every group of the students being assigned with its student count and a coordinator select (`data-ca-group`, kept in `st.groupPick`); groups not yet picked are pre-filled with a suggestion (largest groups first to whoever has the fewest, counting existing loads when "only unassigned" is ticked), "↻ suggest again" clears the picks, and the coordinator list above shows "gets N" live. The plan is exactly the admin's picks. `planCoordSplit()` uses the same `coordGroupKey()` for its own group modes. No rules change. e2e 115/115 (by district: both districts listed, Kasur → Coord Two and Lahore → Coord One saved).

**Coordinator assignment made simple: tick districts, split the rest evenly; test day filter and split (Dec 2026, real requests: "let me assign a few districts at the Lahore centre to one coordinator and the rest to another, or the rest divided evenly among the others" and "there is no mention of days ... day-wise distribution as the contest is on two days")**. Supersedes the per-group suggestion above. In a group mode (district / city / test centre / test day / category) every group starts on **"Split evenly"**; the admin ticks groups (`st.ticked`, "Tick all") and "Give ticked to this coordinator" (`#ca-bulk-to`/`#ca-bulk-give`) or "Ticked → split evenly", or uses each row's "Goes to" select (`data-ca-group`, value "" = split evenly). Students of split-evenly groups go through `planCoordSplit(..., "even")` with the group key as the sort key, so a district stays together where possible, among `evenEmails`: by default the ticked coordinators who did NOT get a group of their own (`st.evenPool` "others"), or all ticked coordinators ("all"); the dialog shows who that is. New filter **Test day** (`#ca-day`, from the list's `testDay`) next to Category and Test centre, and a new split mode **By test day** (`coordGroupKey(s,"day")`); filters are shown in the hint ("Only Lahore · Sat 12 Dec — run Assign again for the others"). Typical use: filter Lahore + Sat 12 Dec, split by district, tick a few districts → one coordinator, rest evenly. No rules change. e2e 119/119.

**Coordinator assignment, Excel-style (Dec 2026, real report: "select a centre, then see the districts coming to that centre with the day split, few to one and few to another ... at present you can use one filter at a time ... like Excel columns")**. Supersedes the single-dimension group modes above. `openCoordAssignDialog()` (now `min(760px,96vw)` wide): filters at the top **all combine** to choose which students are assigned: Test day, Category, Test centre and a new **District** (`st.district`, its options narrowed by the chosen centre/day). "How to split" is now two choices: **Evenly** (`planCoordSplit(...,"even")`) or **I choose**, which adds **Rows by** checkboxes (any of district / city / test centre / test day / category, default district + test day, `st.dims`); the table shows one row per combination (`keyOf(s)` = the dims' values joined with " · ", one column per dim, sorted), each with "Goes to" (coordinator or Split evenly), tick + "Give ticked to this coordinator" / "Ticked → split evenly" / Tick all, and the even-split pool choice as before. Fixed while testing: changing a filter used to delete the choices for rows it hid; choices now persist (only dropped if that coordinator is unticked) and the "others" pool counts only coordinators given a visible row. No rules change. e2e 119/119 (Lahore A + rows by district × day → "Kasur · Sun 13 Dec" / "Lahore · Sat 12 Dec"; tick one → Coord One, rest → Coord Two; district filter combines; choices survive a filter change).

**Coordinator assignment as a spreadsheet (Dec 2026, real report: "still difficult, make it simple like Excel filters on the important columns")**. Supersedes both earlier versions of the assign dialog. `openCoordAssignDialog()` is now a wide modal (`#modal-root`, `min(1100px,97vw)`) listing EVERY student of the round as a row: Student (search box in its header) | Centre | Test day | District | Category | Coordinator (current coordinator or "Not assigned"). Each column header has an Excel-style filter dropdown (`data-ca-f`), whose options are the values left after the OTHER filters, with counts; filters combine; "clear filters". Tick rows (`data-ca-s`) or "Tick all shown" (header checkbox, ticks every filtered row even beyond the first 300 listed), then either "Give ticked to this coordinator" (`#ca-to`/`#ca-give`) or "Share ticked evenly" among the coordinators ticked in the bar (`data-ca-even`, `planCoordSplit(...,"even")` keeping district+centre+day together). Writing goes through `saveCoordAssignments(students, plan)` (same record shape, merge, reassignment history, audit), which also updates `cdContacts` immediately so the Coordinator column and the per-coordinator counts at the top refresh; the window stays open for the next batch, "Done" closes it. Reassigning works the same way (filter Coordinator = someone, tick, give to another). No rules change. e2e 116/116 (rows listed, centre + day filters combine, give to one coordinator, "Not assigned" filter, share evenly to the rest).

**Excel-style multi-select column filters in the assign sheet (Dec 2026, real request with a screenshot of the District dropdown: "there should be an option to select all districts and uncheck a few")**. The single-select header dropdowns became checklist popups (`data-ca-fbtn` button → `.ca-pop`): a search box, **(Select all)** (`data-ca-fall`), one checkbox per value with its count (`data-ca-fv`; values are those left after the other columns' filters), "Only these N" after a search, and OK; clicking outside closes it. `st.f[k]` is now a Set of allowed values (missing = all; `passes(s,k)`; a Set holding every value is tidied back to "all"); the button reads "All", the single value, or "N of M" and turns teal when filtered. The table area gets a 400px min-height while a popup is open so it isn't clipped. e2e 118/118 (Select all ticked by default, untick Kasur → 1 of 2 rows, centre + day checklists combine).

**Contest Dashboard stuck on "Loading results…" (Dec 2026, real report with a screenshot)**. Not reproducible with test data shaped like Round 3 (event with PMC-4..7 papers, VSS students without papers, 620 students: every tab opens in under 2 s), and the live sites were current, so the fix is defensive. Several redraws can arrive while a round loads (events, contests and the live student list each re-render the dashboard), and `loadAndRenderDashboard()` used to start overlapping loads; with a slow connection the copy left on screen could wait forever. Now: `loadDashboardData(want)` runs once per round (`cdLoadPromise`/`cdLoadFor`, every other caller awaits the same promise); the student list, the first result snapshots and the result settings each have a time limit (`withLimit()`, 20 s / 15 s), after which the dashboard renders what it has with a "connection is slow — click ↻" note (`cdLoadSlow`); a load error shows "Couldn't load this round (…). Click ↻" in the current body; and `renderDashboardBody()` wraps the tab renderers (`renderDashboardBodyInner()`) in try/catch so a failure in a tab shows its message instead of a permanent spinner. e2e 118/118.

**Photos and full profile from the round student editor (Dec 2026, real report with a screenshot of "Edit student — PMC Fall 2026 Round 3": "where is the complete profile with photo of student")**. `openRoundStudentEditor()` now shows the profile photo and, if taken, today's desk photo (`#rse-photos`, from `readPhotoDoc()`/`photoParts()`) above the fields. The "👤 Full profile (photos, history)" button (`#rse-profile`) is always shown for an existing student; it used to appear only when the student was in `profilesCache`, so a student on a round list without a profile (or missing from a stale cached copy) had no way to reach it. On click it looks in the cache, then `studentProfiles/{formB}`, and if there is still none creates the profile from the round's details (`PROFILE_SYNC_KEYS`, audited `profile_created`), then opens `openProfile()`, where photos are added or changed. No rules change.

**Admin undo for staff mistakes (Dec 2026, real request: "let admin overwrite, reset or delete any mistake done by response entry staff or the reg desk -- erase that specific student or entry so the flow remains in control")**. `renderAdminUndo(group, enr)` adds an "Admin — undo or correct staff mistakes" card (`#rse-admin`, admins only) to `openRoundStudentEditor()` for a student on the round list. It reads the student's round doc, their `examSubmissions` on every paper of the round and their `contactList` doc fresh, and offers, each needing a reason (`#au-reason`) and a confirm:
  - **↺ Reset desk record** (`#au-desk`): deletes `registration`, `deskPhoto`, `deskSlip`; optionally the desk photo itself (`deleteStudentPhoto(formB,"desk")`) and a roll number the desk gave (`rollNo`/`rollFromDesk`, only when `rollFromDesk`; the counter is not wound back, so the number is not reused); appends `{status:"admin_reset", remark, by, at}` to `regHistory`. The desk then sees the student as not registered.
  - **🗑 Delete this entry** (`data-au-del`): deletes the `examSubmissions` doc and its `scanProofs` copy, so Response Entry shows the student as not entered and the sheet can be scanned again.
  - **✎ Correct answers** (`data-au-fix`): opens that student in Verify Responses (`vfContestId`, `vfOpen`, new `vfPendingOpen` makes the first snapshot open the item), where ✎ Fix it edits and re-marks the answers.
  - **Clear cheating report** (`data-au-cheat`): removes `cheating`, sets `meritStatus:"eligible"`, `reviewStatus:"cleared"`, adds an `entryHistory` note (the manual flag history stays).
  - **↺ Clear attendance answer** (`#au-att`): resets status/reason/accommodation/guests on the calling record, keeps the call log, adds history and notifies the assigned coordinator.
  Every action writes a `studentAudit` entry (kind `admin_reset`) and an activity-log line (`desk_reset`, `response_deleted`, `cheating_cleared`, `attendance_cleared`). Reached by clicking a student in the Contest Dashboard (Registration Desk, Students, Results tabs). No rules change: admins already write `students`, `examSubmissions`, `scanProofs`, `contactList`.

**Slow phone connections: the dashboard fills in by itself (Dec 2026, real report with a phone screenshot: "on mobile it keeps saying slow internet, loading less data")**. Supersedes the `cdLoadSlow` note just above. The old flag was set when the student list or results took over 20 s, but nothing cleared it or redrew when the data did arrive, and every later redraw (tab switch, contacts arriving) saw `studentsCache` still empty, showed the spinner again and started another full `getDocs` of the student list. Now: `loadStudents()` runs one fetch per round at a time (`studentsLoading[roster]`, the body moved to `loadStudentsNow()`); `loadDashboardData()` starts the student list, the result listeners and the merit settings at the same time (they used to run one after another, so a slow phone waited 20 s + 20 s + 15 s) and waits at most 15 s in total, records what is still missing in `cdSlowParts` ("students" / "results" / "settings", for round `cdSlowFor`), and keeps the promises running; when one arrives `cdLateArrived(want, part)` drops that part and redraws (category chips too if the list added a category). `loadAndRenderDashboard()` doesn't restart the load while parts are still arriving. The note now reads "⏳ Still loading the student list / entered results (slow connection). This page updates by itself when it arrives — no need to reload", and the results part is only mentioned on tabs that use results (not Pre-contest, Registration, Dispatch, Students). The live student listener (`ensureCdStudentsLive()`) may also fill the list from its first server snapshot if the first load is still slow. The fake Firestore in `pmcqb_devtools/fake` gained `globalThis.__fakeSlow = {collectionPath: ms}` to delay `getDocs` and first snapshots; e2e covers a 22 s delay on a phone-sized dashboard.

**Pre-contest Manager role, notices to the assigned coordinator, official message, "which WhatsApp?", up to 5 guests, admin edits unassigned students, Prealgebra book (Dec 2026, real request: "two pre-contest managers with extra access: overall pre-contest dashboard, overwrite students assigned to others, keep a log, the assigned coordinator should see who updated ... one-click official default message set by admin, or a chat / custom message ... ask which WhatsApp (some phones have two) ... up to 5 guests as an exception ... admin can confirm and update any student ... add Prealgebra for VSS Sem 1")**.
  - **Role** `precontest_manager` ("Pre-contest Manager", `isPrecontestManagerUser`, tab `coord`, a contest-day duty so it gets lean loading). The Calls tab (`renderCoord()`, rewritten) has "My students / Everyone — pre-contest dashboard" for pre-contest managers, admins and contest managers (`coSeesAll()`): Everyone listens to `contactList where roster ==` the round (`coAllMap`), shows KPIs, a coordinator filter, and the shared `pcCoordTableHtml()` / `pcDayCentreTableHtml()` tables (also used by the Contest Dashboard). Rounds there = the user's own records' rounds plus active events (`subscribeEvents()`).
  - **Notices**: `saveContactChange()` / `logContactCall()` go through `notifyPatch()`: a change by anyone other than the assigned coordinator writes `contactList.notify = {at, by, byName, change}`; the coordinator sees a banner, a "🔔 Updated by others" filter, the notice on the card and in the panel, and "OK, seen" (or any change of their own) clears it. Reassigning (`noNotify`) clears it. The panel shows "Coordinator: X" to anyone who isn't the assignee. History still records every change with who.
  - **Official message**: `events/{roster}.messages = {templates:[{id,name,groups[],isDefault,text}], links:[{center,day,url}]}`, edited by admins/contest managers in Contest Dashboard → Pre-contest → "✉ Official message…" (`openMessageSettings()`; saving creates the event doc if the round had none). Defaults (`DEFAULT_MSG_TEMPLATES`) are the three messages from the Round 3 messages sheet (qualified: Open merit + Micro merit; on-campus: Micro absentee; VSS top performers). A student gets the first template whose groups include `inviteGroup`, else the default (`msgTemplateFor()`); `{link}` = the group link for their centre + day (`msgLinkFor()`, days matched by `dayKey()` so "Sat 12 Dec" = "Saturday 12 Dec"; a link with a blank day applies to the whole centre); placeholders `{name} {father} {category} {centre} {day} {link} {roll} {school} {district}` (`fillMessage()`, `{day}` long form via `longDay()`). "⬆ Read links from a messages sheet" pulls `chat.whatsapp.com` links per centre/day from an Excel file. `inviteGroup` comes from the round list's "Round 3 group" / "Invite group" / "Invite category" column (`previewStudentImport()`, `contactFields()`, round student editor, ⟳ Refresh contact details). Panel: "📨 Send official message" (logs outcome `official` + `officialSentAt/By/ByName`), "💬 WhatsApp chat", "✎ Custom message" (logged as "Message sent" with the text). KPI and filter "Message not sent".
  - **Which WhatsApp**: `sendViaWhatsApp(phone, text)` shows the message and asks WhatsApp / WhatsApp Business / let the phone ask on Android (intent URLs with `package=com.whatsapp` / `com.whatsapp.w4b`, wa.me fallback), "Remember my choice on this phone" (`pmcqb-wa-app`, "change" link in the panel); other devices open wa.me.
  - **Guests** 0–5 (`MAX_GUESTS`, `guestsOf()`); more than 1 is shown as an exception; counts sum guests (`contactCounts().guests`, `guestExceptions`, `msgSent`).
  - **Admin edits any student**: Pre-contest status filter "Not assigned to a coordinator" lists round-list students with no calling record; clicking creates one (`ensureContactDoc()`, coordinator "") and opens the panel; the coordinator select has "— Not assigned —".
  - **Prealgebra (AoPS)** built-in book `pa` for VSS Sem 1, chapters PA-C1…PA-C15 from the contents pages (Summary sections left out).
  - **Rules** (deploy needed): `isPrecontestManager()`; role in the teachers lists; contactList read for pre-contest managers; update allowlist (`attendanceOnly()`) adds `notify, officialSentAt, officialSentBy, officialSentByName`, and pre-contest managers may update any record with it; guests ≤ 5.
  - Verified: e2e 137/137 (official message filled with the right template and centre link, asks before opening WhatsApp, recorded; 3 guests as exception; coordinator notice + OK seen; pre-contest manager sees only Calls, Everyone dashboard, overwrites and notifies; admin confirms an unassigned student; message settings saved).

**Fraction answers, response entry without registration, papers of a round + one student's sheet, district on coordinator cards (Dec 2026, real requests: "teachers asked fractions in answers ... 1/2 can be entered in many ways, with spaces, as a decimal ... check all edge cases"; "response entry should be independent: a student who hasn't confirmed or registered can still be scanned, but log that they were entered without registration"; "a lot of confusion assigning papers ... easy and foolproof ... I want to give a student the PMC-4 paper and test his response sheet but can't get that sheet"; "coordinators outside Lahore see the city column, show the district")**.
  - **Typed answers** (`cleanAnswerText()`, `parseAnswerNumber()`, `answerMatchesPart(part, given, {simplest})`, replacing the old `normalizeAnswer`/`answerNumberValue`): two numbers compare by VALUE only, anything else as text. Accepted forms: `1/2 = 0.5 = .5 = 0.50 = 2/4 = 1 / 2 = (1/2) = +1/2 = ½ = ۱/۲ (Urdu/Arabic digits) = １/２ = 1÷2 = 1⁄2 = 0,5 = "x = 1/2" = 50/100`; mixed numbers `1 1/2 = 1½ = 1 ½ = 3/2 = 1.5` (never read as 11/2); `1,000 = 1 000 = 1000` (comma groups of three = thousands, otherwise a decimal comma: 2,75 = 2.75); signs `−3 = – 3 = -3`, `3/-2 = -3/2`. Exact comparison (relative 1e-12), so 0.33 and 0.3333333333 are NOT 1/3. New per-question `answerSimplest` (editor checkbox "Fractions must be in lowest terms"): a fraction must be reduced (2/4, 4/2, 2/1 wrong; 1/2, 0.5, 2, 1 1/2, 3/2 right). The default "Single number" instruction now says "(a whole number, fraction or decimal)". OCR whitelist for number boxes adds space and comma. 95 edge-case checks run against the code extracted from `index.html` (`anstest.js` in the scratchpad).
  - **Entered without registration**: Response Entry never checked registration and still doesn't block anyone. `saveReEntry()` reads the student's round doc inside its transaction (fresh, not the phone's cached copy) and writes `examSubmissions.regStatus` = verified / not_verified (desk marked not verified) / not_registered / not_on_list (ad-hoc Form B) and `enteredWithoutRegistration` (true unless verified); the `entryHistory` entry carries `regStatus` too. The review step shows a note ("…has not been registered at the desk. You can still save — it is recorded as entered without registration."). Dashboard Responses KPI "Entered without registration"; the Responses Excel gains "Registration at the desk" (`REG_STATUS_TEXT`). No rules change (invigilators already write any field on manual entries).
  - **One rule for papers**: a student sits the paper of THEIR CATEGORY in the round (`roundPaperFor(group, s)`); to change the paper, change the category; to take a student out, remove them. Contest Dashboard → Students: "Papers of this round" card (`renderRoundPapersHtml()`: per category the student count, its paper(s), held-on-paper status with "🏫 Mark held on paper" (`markPaperPhysical()`, session or paper doc) and "🖨 Sheets", or "⚠ No paper yet — build or copy one named '<round> — <category>'"; students with no category flagged). The student table gains Paper (✓ category / ⚠ none) and a 🖨 button: `printStudentSheet(group, s)` prints just that student's personal QR sheet (asks which paper if several, offers to mark the paper held on paper first, explains when there is no paper). The student editor shows "Paper: …", "🖨 Print response sheet" and "Remove from this round" (deletes the round doc and the calling record, keeps the profile, warns that an entered result is not deleted, audited `unenrol`, rewrites the round summary).
  - **District first** on coordinator cards, the contact panel ("District: X · City: Y" when they differ) and the Pre-contest list column (was City, which outside Lahore held the test city); Pre-contest search also matches district.
  - Verified: e2e 146/146 (incl. the above: invigilator saves a not-registered student and it is logged; papers card; one student's QR sheet printed alone; editor names the paper; remove keeps the profile; card shows the district).

**VSS Sem 2 books (Dec 2026, real request with the contents pages)**: two more built-in books in `CURRICULUM`, both `levels:["VSS Sem 2"]`: `ia` "Introduction to Algebra (Art of Problem Solving)", chapters IA-C1…IA-C22 (95 topics from the contents PDF, star marks and Summary sections left out), and `cp` "Introduction to Counting & Probability (Art of Problem Solving)", chapters CP-C1…CP-C15 (45 topics from the CSV template, its generic Introduction and Summary sections left out; the three problem-set chapters keep a single "Problems" topic). Same pattern as the Prealgebra book for VSS Sem 1; categories a built-in book serves can still be changed in Admin -> Curriculum.

**Test centre filter in Calls & Attendance (Dec 2026, real request with a phone screenshot: "need a test center filter here for pre contest manager")**: `renderCoord()` shows centre chips ("All centres", "📍 Lahore (n)" …) above the search when the list spans more than one centre (`coCenter`, by `center||testCity`). It applies after the coordinator filter and before everything else, so the KPIs, the dashboard tables, the day chips, the status chips and the list all follow the chosen centre. Works in both My students and Everyone. e2e 147/147.

**Bubble sheet made clearer, camera only locks on a whole sheet, centre package (Dec 2026, real report: "bubble sheet is very dim, students can't see the options ... bubbles too close ... the camera took a capture with an edge out of view, but with the complete page it doesn't detect ... need admit slips for the reg desk, 8 roll-number slips per page, hall attendance sheets, one sheet of roll numbers to paste on chairs -- the complete package for one centre")**.
  - **Sheet**: corner squares 12 mm (were 7; `RS.marker`, `RS.bottom` 252), twice a bubble's width, after a real report that a filled bubble was taken for a corner; the logo, titles, header fields and the QR (`RS_QR.x` 144) were moved so the paper the scanner checks around each square (`sheetMarkersOk()`, 1.2–1.45 × the square size) stays clear. Corner candidates must fill ≥ 83% of their best rotated box (a filled bubble ~79%, a square ~100%; was 68%) and the four squares' size must match the sheet scale within 0.35–2.8× (was 0.2–5×). Everything that assumed 7 mm now derives from `RS.marker` (`RS_MARKER_ASPECT`, the corner-scale ratio in `bestMarkerQuad()`, the inside/ring sampling in `sheetMarkersOk()` scaled by `RS.marker/7`). Bubbles: up to 6 mm wide, spacing up to 10 mm with at least 2.5 mm of paper between neighbours, row height up to 11 mm (`responseSheetLayout()`); black 0.4 mm outlines, darker bold letters (#555), bold black question numbers, black answer boxes. Sheets printed before this change no longer match the layout: **reprint them**.
  - **Live camera** (`openLiveScanner()`): analyses a 800 px copy every 100 ms (was 560 px / 120 ms); a found sheet is accepted only if the whole printed area (the four corners mapped through the homography) lies inside the frame with a 1% margin and covers at least 12% of it, otherwise "Part of the sheet is outside the camera — move the phone back a little" / "Move closer"; still 3 steady frames to lock.
  - **Centre package** (`openCentrePackage(group)`, Contest Dashboard header "📦 Centre package", admins/contest managers): pick centre, optional test day, categories, and what to include: admit slips 8 per A4 (`pkSlipsPage()`: roll number, name, father, Form B, category, centre/day, photo box or the student's photo with "with photo" (`studentPhotos` read in chunks of 30), hall/seat/desk stamp line), exam hall attendance sheets per test day + category, 22 per page (`pkAttendancePages()`: #, roll, name, father, Form B, present box, signature; hall/invigilator header and totals footer), chair labels 24 per A4 (`pkLabelPages()`: big roll number, category · day), and the personal QR response sheets for each category's paper plus N spares per category. All sorted by roll number, one A4 `.rs-page` each (`renderCentrePackagePrint()`, PDF title "<round> - <centre> - <day> - Centre package - <date>"); warns about students without a roll number and categories without a paper. Logged `centre_package`.
  - Verified: e2e 153/153, including a real scan: a personal sheet printed in the browser, five bubbles filled, tilted in perspective and photographed, then scanned by an invigilator from "🖼 Photo": the QR opened the right student and all five answers were read correctly; the same photo with the bottom cut off was refused, not misread; a harsher photo (16° tilt plus turn, blur, dim light, four round bubble-sized ink blots placed near the corners) also read every answer right. Centre package for one centre: 3 slips, 2 attendance sheets (two days), 3 labels, 3 QR sheets + 3 spares, 10 pages.

**Distribute reviews by category, for questions made without an assignment (Dec 2026, real request: "VSS Sem 1 and Sem 2 papers are made by teachers directly, without an assignment; I want to see whom they're assigned to for review and have them reviewed evenly")**. Questions outside an active assignment were left out of `openReviewDistribution()` (it only took `activeAssignmentQuestions()`), and `pickReviewer()` draws only from teachers with an active assignment. The dialog (Assignment tab → ⚖ Distribute reviews) now has two modes (`rdMode`): **Active assignment round** (unchanged) and **By category (with or without an assignment)**: tick categories (default: VSS categories that have unlocked questions outside any active assignment, `rdCats`) and reviewers (default: everyone who wrote questions there, `rdPeople`). It shows "Who reviews these questions now" (to review / done / total per reviewer, plus "in review, no reviewer"), a collapsed question-by-question list (click opens the question), and the plan: already has / gets now / total after. Questions planned: not locked, no reviewer, or (re-balance ticked) a pending review not yet submitted, or a pending review held by someone not ticked. `planReviewDistribution(qs, reviewers, startCount)` now takes each reviewer's existing count in the scope (done reviews, and pending ones not being moved), so totals end even. Nobody reviews their own question. e2e 156/156 (12 VSS Sem 1 questions, 2 already reviewed → 4 each).

**Registration desk: mandatory live photo with face detection, and desk stations (Dec 2026, real request: "take a live photo of every candidate, mandatory: a nice official profile photo with straight posture; detect the face automatically, click and save after the photo taker confirms; maybe one desk account takes only photos, another checks the details, another gives the registration slip")**.
  - **Live photo** (`openFacePhotoCapture(title, onPhoto)`): camera (front by default, ↺ switch, remembered in `pmcqb-face-cam`) with an oval guide. `loadFaceDetector()` uses the browser's `FaceDetector` if it works, else MediaPipe's BlazeFace short-range detector (`@mediapipe/tasks-vision@0.10.14` from jsDelivr + the model from storage.googleapis.com, about 10 MB the first time, 15 s time limits), else none (then "Fit the face in the oval, then press Capture now"). Every 140 ms the frame is judged: exactly one face, face width 30–62% of the visible 3:4 frame, centred (±10%), at the right height, eyes level (±7°), nose between the eyes (looking straight), face not too dark/bright; the hint says what to fix. Five good frames in a row take the photo by itself (`facePortrait()`: passport-style 3:4 crop, head and shoulders, 480×640 → `canvasToPhotoDataUrl()`), then "✓ Save photo" / "↺ Retake"; "📸 Capture now" always works.
  - `saveDeskPhoto(s, url)` saves it to `studentPhotos` (source "registration desk"; the earlier photo is kept in `prev`) and marks the round doc `students.deskPhoto = {at, by, byName}`. **Verify needs it**: in `openRdStudent()` the faces are "Photo on record (before today)" (the `prev` photo once today's is taken) and "Live photo — today, required" (📷 Take live photo / ↺ Retake); `#rd-verify` stays disabled until `deskPhoto` exists.
  - **Stations** (`rdStation`, chips at the top of the desk, per device in `pmcqb-rd-station`, `RD_TABS`): *All steps* (as before), *📷 Photo* (Need photo / Photo taken; tapping a student opens the camera directly, no verification), *✓ Verify* (Waiting / Verified / Not verified), *🎫 Slip* (Verified, no slip yet / Slip given; tap prints that student's admit slip, "🖨 Print all N (8 per page)" prints everyone waiting). `printDeskSlips(list)` reuses the centre package's slip page (`pkSlipsPage()`, with photos) and marks `students.deskSlip = {at, by, byName}`. The verify desk's roll-number screen also offers "🖨 Print admit slip". Desk cards show 📷 ✓ / 🎫 ✓. Dashboard Registration KPIs gain "Live photo taken" and "Slip given"; the test-run reset clears `deskPhoto`/`deskSlip`.
  - **Rules** (deploy needed): the desk's `students` update allowlist adds `deskPhoto`, `deskSlip`.
  - Verified: e2e 162/162 with Chrome's fake camera (the face model download is blocked in tests, so it uses Capture now): Verify off until the live photo, photo saved and recorded, photo station saves without verifying, slip station prints both verified students' slips with roll numbers and photos and records them. The face-judging itself needs a real face and was not exercised in the test.

**Portal audit, phone layouts, IQ print format review (Dec 2026, real request: "run a complete audit -- efficiency, edge cases, flow, errors, load, loading time, mobile views; IQ options are not well aligned; review the format before finalising; change option columns/rows for good printing, each question individually; assign anyone or myself")**.
  - **Audit** (`pmcqb_devtools/pw/audit.js`, outside the repo): every visible tab for 8 roles at phone (390 px) and desktop width, with the normal test data plus 1,600 extra questions, 650 students, 650 calling records and 500 results with 30 answers each. Results: page ready ~0.25–0.33 s; every tab renders in under 0.25 s, including the Contest Dashboard tabs with 650 students; assign sheet 53 ms; a 220-student centre package (272 A4 pages) 1.2 s; no console errors. Saves phone screenshots to `pw/data/audit/`.
  - **Phone layout fix**: on screens under 1400 px `.content-row` stacked with `align-items:flex-start`, so the main column grew to its widest table and 25 tab/role combinations scrolled sideways (up to 790 px extra). Now `align-items:stretch`; header button rows wrap (`.pagehead > div`, `.cd-actions`, `.cd-head`, `.re-head-row`), and selects/fields/grid children get `min-width:0` / `max-width:100%`. Re-audit: 0 overflow issues in 85 screens.
  - **Printed question block** is one function, `printQuestionHtml(q, i, opts)`, used by `renderPrintView()` and the review screen, so a reviewer sees exactly what prints. Picture options are centred in their columns (`.img-opts`, `.has-img`). New per-question `optionImageWidth` overrides every option picture's width (`optionImgTag(o, label, q)`, also in `questionPreviewHtml()`).
  - **IQ review (text and print format)**: `openTextReviewPanel(startId, paper)` adds a "Print format" card under an "As it prints" preview: option columns (Auto/1/2/3/4), option picture size, figure size, text size (English and Urdu together), working space (`FMT_KEYS`). The assigned teacher (existing 📝 IQ text review assignment per paper) saves text and format together. Admins get "✎ Format review" on every paper in the Contests tab (`openFormatReview()`): all questions of the paper (or IQ only), saves the format directly and marks `formatReviewedAt/By`, `formatChanged`; dots show progress. Changes go to `editHistory`.
  - **Rules** (deploy needed): `isTextReviewByMe()` also allows `optionsLayout, optionImageWidth, graphicImageWidth, fontSizeEn, fontSizeUr, workingSpace`, so the assigned reviewer can change the print format (still never options, answers or figures).
  - Verified: e2e 166/166, including the teacher saving 3 columns + 16 px on a locked IQ question and the admin format review; IQ print screenshots re-checked (picture options centred).

**Centre package in sealed day packs, 10 spare QR sheets, blank attendance sheets (Dec 2026, real request: "send 10 extra open QR sheets to each centre, not 5; add around 5 attendance sheets; make two packs day-wise, we seal the papers for each day")**. `openCentrePackage()`: "One sealed pack per test day" (`#pk-split`, on by default) builds one pack per test day of the chosen centre, each starting with a cover sheet (`pkCoverPage()`: PACK n of m, centre, day, student count and roll range, a contents table with counts and Checked boxes -- admit slips, printed attendance pages, blank attendance pages, chair labels, QR sheets per category as "students + spares", question papers per category packed separately -- the number of printed pages in the pack, and packed/received/opened-by signature lines). Spare QR sheets default to 10 per paper in each pack (`#pk-spare`) and only for categories sitting that day; spare numbers run on across a centre's packs. Blank attendance sheets (`pkBlankAttendancePage()`, 22 empty rows with category/hall lines) default to 5 per pack (`#pk-blankatt`). Attendance tables carry `.pk-list` so their column widths don't affect the cover tables. e2e 167/167 (Lahore A: 2 packs, 41 pages, 20 spares, covers checked).

**Centre tiles on the Pre-contest tab (Dec 2026, real request: "a centre-wise tile: how many are enrolled, how many confirmed at each centre")**: `pcCentreTilesHtml(roster, contacts)` draws one tile per test centre right under the Pre-contest KPIs, following the category filter: enrolled (on the round list at that centre), confirmed (calling list) with a progress bar and %, not coming, pending, not assigned to a coordinator, and expected on the day (confirmed + guests). A centre that only the calling list still has (the round list moved those students elsewhere) gets a note to click ⟳ Refresh contact details. e2e 168/168.

**Clear path to add / remove papers of a round (Dec 2026, real request: "clarity and a clear path to detach / delete a contest from any round and add new papers; remove all experimental papers")**. `deletePaper(c)` is now the one delete path (Contests tab paper Delete and the round's papers card): the paper, every result entered on it and its scanned copies (`examSubmissions`/`scanProofs` by `contestId`, batched), the IQ questions generated only for it when it's a test paper, and its `usedIn` tags (same-name guard). The confirm says how many results go. Before, deleting a non-test paper left its results behind. Contest Dashboard → Students → "Papers of this round" now has, per paper, ✎ Format (format review) and 🗑 Delete (admins) and a TEST pill; a category without a paper gets "⚡ Build the <category> paper" and the card has "+ Add papers" (`buildPaperFor(group, cat)`: opens the auto-builder pre-set to this round name, that category, physical, not a test). The card explains that a paper belongs to a round when its name starts with "<round> —". e2e 172/172.

**Accommodation detail, hotel list, pre-contest manager download (Dec 2026, real request: "how many are taking accommodation and total guests for accommodation, so they can be separated; send the guest list with student details to the hotel; fill the empty space on the right with tiles; a downloadable list for the pre-contest manager, centre-wise and district-wise, confirmed, accommodation and other details")**. `contactCounts()` adds `accStudents` (confirmed, staying 1 or 2 nights), `accGuests` (their guests), `accPeople`, `personNights` ((1+guests)×nights) and `dayGuests`. `pcStayTilesHtml()` adds two tiles after the centre tiles (🛏 Accommodation: students / their guests / people to house, 1 vs 2 nights, person-nights, not asked yet; 👥 Guests: all / staying / day only, exceptions, expected on the day), on the Contest Dashboard's Pre-contest tab and on the Calls tab's Everyone view; centre tiles show "🛏 n staying (+g guests)". `hotelListRows()` = the hotel's list (centre, day, nights, student, father, Form B, roll, category, district, school, phone, WhatsApp, guests, people, person-nights, comment, totals row); `centreDistrictRows()` = summaries by centre, centre+day, district, centre+district. The admin's attendance download gains "Hotel list" and "By centre and district" sheets and the new totals. Calls tab → Everyone → "⬇ Download list (Excel)" (`exportCallsWorkbook()`, pre-contest managers, admins, contest managers): Summary, Confirmed, Hotel list, Everyone, for what is shown (centre/coordinator filters). e2e 174/174 (file downloaded and read back).

**Pre-contest board: day-wise, centre-wise (Dec 2026, real request: "day-wise, centre-wise tiles with accommodation, coming directly on contest day, pending, not contacted -- well organised in minimum place, easy to understand")**. `pcBoardHtml(roster, contacts)` replaces the Pre-contest KPI row and centre tiles (Contest Dashboard) and the KPI row + accommodation tiles on the Calls tab's Everyone view. One summary row of 7 tiles (enrolled, confirmed %, 🛏 staying + people, 🚌 coming on the day, pending, not contacted, not coming; 4 per row on phones), then one section per test day ("(no day)" last) with a tile per centre: confirmed / enrolled with a bar and five small numbers (staying +guests, on the day +guests, pending, not contacted, not coming). When the round has more than one test day, a "🗓 Both days — total per centre" section (`.pb-total`, accent border) comes first, with each centre's totals over all days (Dec 2026, real request: "cumulative both-day tile for each city"). `pcSplit()` puts every student in exactly one of: staying (confirmed, 1–2 nights), on the day (confirmed, no overnight stay), not coming, pending (contacted, no decision), not contacted (incl. students with no calling record yet). Day and centre come from the round's student list, status from the calling list. The hint line under it carries official-message count and "not assigned to a coordinator". `pcCentreTilesHtml()`/`pcStayTilesHtml()` remain (no longer shown on these screens). e2e 174/174.

**Paper-to-round linking made robust (Dec 2026, while confirming the paper flow)**: `paperRoundGroup()` now uses `roundOfText()`, which also drops a trailing "— Day N, Slot N" (a name like "<round> — PMC-5 — Day 2, Slot 1" used to give a wrong round group, so the paper would not join its event), and a hand-built paper whose header text names something else still joins the event its NAME names. Session papers and test papers ("TEST — …") are unchanged. e2e 175/175.

**Delete a round's papers, or a whole round (Dec 2026, real request: "delete a contest already linked; delete a complete round from the dashboard, e.g. the test round 3; delete the papers of the other round and build them again")**. Contest Dashboard → Settings → "Delete papers or the whole round — <round>" (admins, `renderDeleteRoundSection()` / `deleteRoundData(group, whole)`), for the round picked at the top. Shows what will go and needs the round name typed. *Papers only*: every paper whose `paperRoundGroup()` is this round, sessions whose papers are all in it, the results on them and their scanned copies, IQ generated only for test papers, `usedIn` tags (same-name guard); students, calls, desk records and the event stay. *Whole round*: the above plus the round's `students` docs, `contactList` docs, `rollCounters/<roster>`, `settings/studentSummary_<roster>`, `resultSettings/<roster>` and the `events` doc; profiles, photos, the question bank and other rounds stay; `studentAudit` is append-only and keeps its history. Logged `round_papers_deleted` / `round_deleted`. No rules change (all admin-writable). e2e 179/179.

**Cheating report from Response Entry (Dec 2026, real request: "a button for the response entry account to red-mark any student caught cheating after scanning the bubble sheet, with remarks on what he / she did")**. Response Entry student screen: "🚩 Report cheating" (`openCheatDialog()`): tick what happened (`CHEAT_REASONS`: copying, phone/device, cheat sheet, talking/signalling, someone else sitting, leaving the hall, other) and a required remark. If the student already has a saved result it is written at once: `examSubmissions.cheating = {reasons, remark, by, byName, at}`, a `integrityFlags.manual` entry (`arrayUnion`), `reviewStatus:"flagged"`; otherwise it is kept (`reCheatDraft`) and saved with the entry by `saveReEntry()`. A red banner on the entry screen shows the report; the button becomes "Edit cheating report". The student is not dropped automatically: Contest Dashboard → Results shows "🚩 Cheating: … — remark (who)" under the name, with "Exclude from merit" / "Count again" (`meritStatus`, admins and contest managers, confirmation, logged `cheating_decision`); the Responses tab counts "🚩 Reported for cheating". No rules change (invigilators already update their own manual entries). e2e 184/184.

**Pre-contest board as one table (Dec 2026, real request: "the dashboard needs to be minimal, a clear table, easy to understand")**. Under the 7 summary tiles, `pcBoardHtml()` now draws one table instead of day sections of centre tiles: Centre | Test day | Enrolled | Confirmed (with % and a small bar) | 🛏 Staying +guests | 🚌 On the day +guests | Pending | Not contacted | Not coming | Expected (confirmed + guests). One row per centre and day, a shaded "Both days" row per centre when it has several days, then "All centres" per day and a bold Total in the footer. Same on the Calls tab's Everyone view. e2e 183/183.

**Round report, extra phone numbers, one paper for several categories (Dec 2026, real requests: "question count is suspicious ... unable to find VSS Sem 2 made by Ahmed Jamil, he made 15 ... for round 3 only tell who made how much and how many are reviewed"; "add another number for a candidate -- sometimes the number says I am a teacher, contact the parent"; "build the same paper for PMC-7 and Sem 0, for any two or three papers")**.
  - **Round report** (Admin & Analytics, `#round-report` under Round summary, `renderRoundReport()`; state `rrRound`, `rrSince`, `rrUntagged`, `rrLevel`). Why counts looked low: questions made WITHOUT an assignment (VSS papers) usually have no `round`, so `effectiveRound()` can't place them and Round summary shows them under "No round". `roundReportQuestions()` takes questions whose effective/stored round matches the chosen round by `roundNameKey()`, plus (ticked by default) untagged questions created on or after `rrSince` (default `roundStartDate(name)` = earliest `createdAt` of that round's assignment docs). One row per author: a column per category (a multi-level question counts in each category but once in Made), Made, Draft, In review, Sent back, Reviewed OK, Locked (finalized + uploaded), and Reviews done (of others) = questions in the same set whose `peerReview.submittedAt` is set, by reviewer. Totals footer. Every number is a button (`data-rr="email|what"`) opening the question list. "Tag them '<round>'" (`#rr-tag`) writes `round` on the untagged ones (batched 400) so they count in Round summary and the session builder too. Read-only otherwise; no rules change.
  - **Extra phone numbers**: `contactList.altPhones = [{number, label, by, byName, at}]`. The contact panel lists them under the call buttons (📞, 💬 WhatsApp, ✕) and has "+ Add another number (parent, guardian…)" (`#ct-alt-num`, `#ct-alt-label`); saved through `saveContactChange()` (history + notice to the assigned coordinator). With more than one number, the official/custom message first asks "Send to which number?" (`pickContactNumber()`). Cards show "☎ +N number"; Calls Excel and the admin attendance download gain "Other numbers"; the hotel list column is "WhatsApp / other numbers". **Rules** (deploy needed): `attendanceOnly()` allows `altPhones`.
  - **Shared paper**: the auto-builder (Contests → ⚡ Auto-build papers) has a "Paper" column per ticked category: "Its own paper" or "Same paper as <another ticked category>" (`abState.sameAs`; a category that follows another can't be followed itself). Only leaders are built; each follower gets its own `contests` doc with the leader's `questionIds`, sections and settings, its own category/name (`abPaperName()`), `copiedFrom` (leader id) and `sharedWith` (leader category), and its own `usedIn` tags (not for test papers). Separate docs keep response entry, results and merit per category unchanged. The existing "⧉ Copy to category" still does the same for a paper that's already built.
  - Verified: e2e 190/190 (Round 3 report counts Teacher 1's untagged VSS Sem 1 questions and tags them in one click; coordinator adds a Father number and the official message asks which number; PMC-4 built as "same paper as PMC-5" with identical questions).

**Profile photo and desk photo kept apart; admins delete either (Dec 2026, real report: "I captured a photo from the reg account, now it became the student photo and his profile photo is missing -- keep both for comparison, and let admin delete any photo taken for a test")**. `saveDeskPhoto()` used to go through `saveStudentPhoto()`, so the live desk photo replaced `studentPhotos.photo` (the old one only survived one level back in `prev`, and a retake lost it). Now `studentPhotos/{formB}` = profile photo `photo/source/updatedAt/updatedBy` (+`prev`) AND `desk = {photo, at, by, byName, roster, round}`, written whole by `writePhotoDoc(formB, profile, desk, prevProfile)`. `photoParts(d)` reads both shapes: an old doc with `source:"registration desk"` is read as desk = `photo`, profile = `prev` (unless `prev` was also a desk photo), so students already affected get their profile photo back on screen with no migration; the next write stores the new shape. `saveStudentPhoto()` (profile screen) and the photo ZIP import keep any desk photo. Readers: the desk shows profile (left) vs today's live photo (right); slips and the centre package use `bestPhoto()` (desk, else profile); `getStudentPhoto()` = profile only. Profile screen (Students tab) shows both, the desk one labelled with date/who/round; admins get 🗑 on each (`deleteStudentPhoto(formB, "profile"|"desk")`): deleting the desk photo also clears `deskPhoto` on the student's round docs so the desk must take a new one before verifying; deleting the profile photo sets `hasPhoto:false`. Round reset now removes only that round's desk photo (profile photo kept); old-shape docs still restore `prev`. No rules change. e2e 194/194.

**Auto-builder: question counts per paper (Dec 2026, real request with a screenshot: "change the number of MCQs, numerical and IQ manually for each paper individually")**. The MCQ / Number entry / IQ boxes above the table are now the DEFAULT; each category row has its own three number boxes (`data-ab-n="<cat>|mcq|num|iq"`, `abCountInput()`) with "N available" under each, and a Total column. A value different from the default is stored in `abState.counts[cat][k]` (shown bold/teal, "↺ default" clears that row); `abN(st, cat, k)` = the row's own number, else the default, and `runAutoBuild()` uses it for picking MCQ/number questions, the shortage check, and IQ generation/bank picks. A follower row ("Same paper as X") shows X's numbers greyed out, since it sits X's paper. The change listener ignores events fired while the table redraws (`st._drawing`; removing a focused box could fire a second "change" mid-redraw). e2e 195/195.

**Print counts (Dec 2026, real request: "how would I know how many question papers to print for each category for each centre ... add print count total and centre-wise each category")**. Contest Dashboard header → "🖨 Print counts" (admins/contest managers) → `openPrintCounts(group)` (just before `openCentrePackage()`), a read-only table: one row per centre × test day (a pack), "Both days" per centre, "All centres" per day and a grand "Total to print" row; one column per category plus "All categories". Each cell = papers to print = counted students + spares (small line shows both; hover gives on-the-list and confirmed). "Count" chooses everyone on the list (default) / everyone except "not coming" / confirmed only (status from `contactList`, using the live `cdContacts` if already loaded, else one `getDocs`). Spares (default 10) are added per category for each pack that has students of it. Categories whose papers have the same question set (shared papers) get a combined "print these together" total. Warns about students with no category and categories with no paper yet. "⬇ Excel" (`<round>_print_counts.xlsx`): "Print counts" (the matrix) and "Detail" (centre, day, category, on list, confirmed, not coming, counted, spares, to print). No rules change. e2e 199/199.

**Profile centre vs round centre (Dec 2026, real report with screenshots: a profile's "Usual test centre" changed to Multan while the round list still said Lahore, so it wasn't clear where his QR sheet goes)**. A profile's `center`/`category` are only defaults; each round's `students/{roster}__{formB}` doc carries its own `center`/`category`, and THAT is what the QR sheet header, centre package, print counts, registration desk and response entry use. Saving a profile with a changed centre or category now calls `syncProfileToRounds(rec, p0)` (next to `openProfile()`): for every ACTIVE round the student is on whose value differs, it lists the changes and asks; on yes it updates the round doc, the `contactList` doc if one exists, the in-memory caches, audits ("… (from the profile)") and rewrites the round summary; on no it says only the profile changed. The profile's enrolment table marks a centre that differs from the profile ("≠ profile"), has "✎ Edit" per round (`openRoundStudentEditor(round, formB)`), and explains which centre the contest uses. `confirmDialog()` now shows line breaks (`white-space:pre-line`). No rules change. e2e 201/201.

**Balance-scale figure spacing (Dec 2026, real report with a printed screenshot: "is it a formatting issue, question not looking good")**. `iqBalanceSvg()` used one row height for the whole figure (the tallest pile anywhere), so one-row scales had large empty gaps, and a full pan (3 shapes edge to edge on a 180px pan) ran straight into the neighbouring scale's pan. Now `IQ_SCALE` = {plateW:176, item:48, rowH:58}, shapes take item+6, a pan row holds at most plateW-10 (so 3 shapes leave margin), pans sit at cx±94, each row of two scales is only as tall as its own tallest pile, and a grey dashed line separates the two columns. Only affects newly generated questions: an existing question stores its figure as a PNG (`graphicImage`), so regenerate it (or replace the figure) to get the new layout.

**Change a paper's questions (Dec 2026, real request: "how can I delete and add a new question in a contest")**. Before, a paper's question list could only change by deleting and rebuilding the paper (Edit changes details only). "✎ Questions" (Contests tab paper rows and the round's "Papers of this round" card, admins/contest managers) opens `openPaperQuestions(contestId)` (next to `deletePaper()`): the paper's questions in printed order (`orderedQuestionIds()`) with ↔ Replace / ✕ Remove per row and "+ Add question"; changes are staged (new ones highlighted, "N change(s) not saved yet", Undo) and saved together. The picker (a second overlay) lists questions not on the paper, filtered by search, type (MCQ / number-expression / IQ; a replacement starts on the old question's type), "<category> only", "Not used in any paper yet" and "Show drafts and unreviewed too" (default contest-ready only), with figure thumbnail and text. Save: a replacement takes the old question's place, added ones go at the end (sections still group by rule); `uploadStatus` entries of removed/replaced questions are deleted; `usedIn` tags follow (removed: same-name guard; added: not for test papers). `paperTwins(c)` = other active papers in the same round with the identical question set (shared papers); "Also change …" (ticked) applies the same edits to them. Session-built papers: remove/replace only (no add), and the session's `placements` entry is updated (removed → null, so "Add more now" refills it). Warnings: results already entered (count, confirm before saving), questions marked uploaded, physical paper (reprint question paper and response sheets). No rules change. e2e 205/205.

**Answer lines off the question paper (Dec 2026, real request: "no need of answer line in the question book as the student enters the answer on the response sheet ... option to remove all answer lines ... but there can be working space as the teacher set")**. The print view has "Answer lines" (shown only when the paper has number/expression questions): **On the question paper** (`answerAreaHtml()`, as before) / **None — "answer on the response sheet" note** (`.answer-note`: one line "✎ Write your answer for Question N on the response sheet.", plus the Urdu line when the question has Urdu) / **None at all**. Saved on the paper as `printLayout.ans` (with `layout`/`ws`, by `keepLayout()`); default "note" for a paper held on paper, "lines" otherwise. `printQuestionHtml(q, i, {answerMode})` applies it; working space is independent (still "as set by each teacher" or one size for all). The format review preview follows the paper's setting. Quilgo images (`questionPreviewHtml()`) are unchanged. e2e 208/208.

**Dispatch tab and "everything as a ZIP" (Dec 2026, real request: "download all question papers as set in the contest tab format, and the complete centre sheets separately, in a ZIP: three centre copies and four papers separately, with the number of students registered for that category so we print that many copies"; "one table in the dashboard: how many papers to dispatch to which centre of which category"; "PDF with the default margins usually used for printing")**. Supersedes the "Print counts" popup above; `openPrintCounts(group)` now just opens the new **Dispatch** tab (Contest Dashboard, after Students; `renderDashDispatch()`).
  - **One model for every count**: `printCountModel(group, students, statusOf, basis, spare, onlyCat)` builds cells `{list, conf, decl, n, spare}` per centre × test day × category, plus totals and shared-paper groups. `printCountTableHtml()`, `printCountNotesHtml()`, `printCountWorkbook()` (Excel "Print counts" + "Detail", `<round>_dispatch_print_counts.xlsx`) and the ZIP's README and file names all read from it, so they can never disagree. Count basis `DISP_BASIS` (all / not declined / confirmed) and spares (`dispSpare`, localStorage `pmcqb-disp-spare`, default 10) are set on the tab. Its change handlers redraw through `setTimeout` and ignore unchanged values, because the focused box is replaced by the redraw and its blur fired a second change mid-redraw.
  - **ZIP** (`openDispatchBundle(group)`, the tab's "🗂 Download everything (ZIP)" and the header's "🗂 All as ZIP", admins/contest managers): choose the basis, spares, PDF quality (`PDF_QUALITY` standard/high), the categories (each shows "print N copies (n students + s spare)"), answer keys (optional, staff-only folder), the centres, and the centre-package contents (same options as the Centre package). Output `<round> - Dispatch - <date>.zip` (STORE): `Question papers/<category> - Question Paper - print N copies (n students + s spare).pdf`, `Answer keys (staff only)/<category> - Answer Key.pdf`, `Centre packages/<centre> - Centre package - N students.pdf`, `README - copies to print.txt` (copies per category, shared papers, per centre/day, file list, failures) and `<round> - Print counts.xlsx`. Progress with Stop; logged `dispatch_zip`.
  - **PDFs in the browser**: jsPDF 2.5.1 lazy from cdnjs (`loadJsPDF()`) + html2canvas (`waitForHtml2Canvas()`). Question papers: `paperPrintHtml(c, what)` renders the normal print view (`renderPrintView()`, the paper's own saved layout / answer lines / working space, never shuffled) and `paperHtmlToPdf()` lays it on A4 with **12 mm margins** and a "<paper> — page i of n" footer, typesetting MathJax and flattening it to images first. Pages are built in the DOM: the paper's blocks (header, each question / section start, splitting `.q-list`, `.staff-section`, `.answer-key-grid` into their children inside shallow clones) are moved one at a time onto A4-height page boxes, a block that overflows goes to the next page, and each page is captured separately (a single question taller than a page is shrunk to fit). A page is never left without a question (real report: PMC-7 and VSS Sem 0 had only the header on page 1 because question 1 had a tall figure): when a question would overflow a page that has no question yet, it stays there and is scaled down (`transform:scale`, top-centre, negative bottom margin, at least 45%) to fill the space left; if even that is too tall, the whole page is shrunk when captured. This replaced capturing one long canvas and slicing it at measured positions, which cut a question in half with a blank gap in a real Round 3 PMC-4 paper (capture layout and measured layout differed). Centre packages: the page-building code moved out of the Centre package dialog into `buildCentrePackPages(group, centre, day, list, cs, o)` (shared by both), each page rendered via `centrePageHtml(p)`, and `a4PagesToPdf()` keeps them **full-bleed A4** at the same 13/10 mm offsets as printing, because the QR response sheets' scanner geometry depends on exact positions.
  - **Question papers only**: "📄 Question papers only (ZIP)" on the Dispatch tab and "📄 Papers ZIP" in the dashboard header call `openDispatchBundle(group, {papersOnly:true})`: same dialog without the centre-package section, ZIP `<round> - Question papers - <date>.zip` with the papers, optional answer keys, README and Excel.
  - No rules change. e2e 213/213 (adds a 26-question paper with figures: papers-only ZIP, 9 PDF pages, no question split); earlier 211/211 (Dispatch rows, ZIP contains the PMC-6 paper named "print 23 copies (3 students + 20 spare)", the Lahore A package, the Excel and README; PDFs start with %PDF-).

**Auto-builder uses only the chosen round by default (Dec 2026, real report: "PMC-4 few questions I made from Round 3 material only but it used previous contests' 4-option questions, around Q8–10")**. `abPick()` used to take questions tagged for the round first and then silently top up from every other round (`preferRound`), so when Round 3 had fewer contest-ready, unused PMC-4 MCQs than asked for, older questions filled the gap with no warning. Now `abState.roundMode` = "only" (default: only questions whose `effectiveRound()` matches the round name by `roundNameKey()`), "first" (the old behaviour) or "any", picked from a "Questions from …" select. The table shows "N this round · M with no round tag" (questions made without an assignment have no round; tag them in Admin & Analytics → Round report), shortages turn red against the round-only count, and the "not enough questions" confirm explains the round rule. `openPaperQuestions()` gains a Round column (⚠ pill when a question isn't from the paper's round, "IQ generator" for generated IQ) and its picker a "<round> questions only" filter (default on, IQ exempt) and shows each candidate's round. A question with 4 options is still graded correctly: the answer is stored by option id, the printed letter is A–D, and the bubble sheet's extra E/F bubbles on that row are flagged and marked wrong if filled. Papers already built are not changed; fix them via ✎ Questions.

**Earlier-round scores visible, VSS semester final score, Hotel list button (Dec 2026, real report: "unable to find score of their round 1 and round 2, also need to upload the VSS sem final score, also hotel management list where is it hidden")**. Round docs gain `vssFinalScore` (number). `ROUND_EDIT_FIELDS` has `round1Score`/`round2Score`/`vssFinalScore` (`num:true`: parsed with `parseScoreCell()`, blank = null), so the round student editor shows and edits them; `SCORE_FIELDS` + `fmtScore()`. Contest Dashboard → Students table gains R1 / R2 / VSS final columns and "⬆ Upload scores" (`previewScoresImport()`): Excel/CSV with Form B plus any of Round 1 / Round 2 / VSS Final (many header spellings), only students already on the round list, only non-blank score cells change; preview (to update / same / not on list / non-numbers), batched 400, audited + logged `scores_uploaded`. The full round-list import also reads a "VSS Final" column; the template and list downloads include it. Results tab shows "VSS final" next to R1/R2 and the merit Excel has a "VSS semester final" column; it is display-only and NOT part of any merit basis. Hotel list: `exportHotelList(contacts, round, label)` = `hotelListRows()` as "All centres" + one sheet per centre, from a "🏨 Hotel list (N staying, M people)" button on the Pre-contest tab (managers) and a "🏨 Hotel list" button on the Calls tab's Everyone view (follows the centre filter); logged `hotel_list_downloaded`. No rules change.

**Same numbers on every device; live sync status; offline warning (Dec 2026, real report: "mobile and laptop on the same internet, mobile shows different and fewer numbers than the Contest Dashboard on the laptop ... worried the reg desk and response entry will be affected")**. Root cause: `loadStudentsNow()` reused a copy of the round list saved in localStorage (`pmcqb-students:<roster>`) for as long as `settings/studentSummary_<roster>.updatedAt` was unchanged, and that summary is only rewritten on imports and some edits. A device that opened the dashboard earlier kept showing an old list (missing students added/moved since, old desk status), and `ensureCdStudentsLive()` ran only on the Registration/Students tabs and skipped redrawing on its first snapshot, so Pre-contest never corrected it. Response Entry's `loadReStudents()` had the same saved-copy reuse (`pmcqb-re-students:*`). Fixes: (1) both saved copies are removed (and old ones deleted on read); `loadStudentsNow()` always reads the server. (2) The dashboard's round list is now ALWAYS a live listener (`cdStudentsReady()` → `ensureCdStudentsLive()`, `includeMetadataChanges`), for every tab: a server snapshot replaces the list in full and redraws; a cache-only snapshot is used only when nothing is on screen yet. (3) Response Entry's list is a live `onSnapshot` (`reStudLiveUnsub`, `stopReStudLive()` on tab switch / new load), so a student added on another device appears on the phone's list without reloading. (4) A sync pill next to the dashboard title (`#cd-sync`, `updateSyncPill()`): green "Live — up to date (time)" when the student list, calling list and every results listener last came from the server, amber "Syncing…" while any is from this device's cache only, red "Offline" when the device has no internet. (5) `updateNetBanner()`: a red bar on every screen while offline ("saving won't work until it's back; what you typed stays on screen"), and `toast()` turns any failed save while offline / `unavailable` into a plain "no internet — try again, nothing on screen was lost" message, shown 6 s for errors. Saves on the desk (`rdSave()`) and in Response Entry (`saveReEntry()`) were already server transactions, so they can't save stale or conflicting data; offline they fail visibly instead. Reads: every dashboard open now reads the round list (~600 docs) instead of 1 summary doc. The fake Firestore's `onSnapshot` accepts an options argument, returns `metadata`, and exposes `window.__fakeNotify()`; e2e covers a student added "on another device" appearing without reload and the offline banner (228/228).

## Files in this repo

- `index.html` — the entire app (UI + Firebase config + all logic). Real Firebase config values are already filled in (project `pmc-qb`) — not placeholders.
- `firestore.rules` — security rules, kept in the repo as the source of truth; must match what's actually published in the Firebase console (they can drift — the console is the live copy).
- `SETUP.md` — full click-by-click setup walkthrough (GitHub Pages + Firebase project creation, auth, Firestore, rules, teacher allow-list, auto-deploy). Written for a non-technical project owner, not a developer — verbose and screenshot-oriented in tone.
- `.github/workflows/firebase-deploy.yml`, `firebase.json`, `.firebaserc` (Dec 2026) — **Firebase Hosting is production, GitHub Pages is staging.** `git push` to `main` updates only GitHub Pages (`saffiullahmalik.github.io/pmc_qb`), the testing copy. The workflow runs only on a push to the `production` branch (`git push origin main:production`) or a manual "Run workflow" in the Actions tab (or locally with `npm run deploy` / `deploy:site` / `deploy:rules` from `package.json`, which uses the owner's own `firebase login`, refuses to run with uncommitted changes to the published files/rules, and builds the same whitelisted `_site/`; `package.json` has no dependencies, the app still has no build step): it copies ONLY `index.html`, `backup-viewer.html` and `sundarstem_logo.png` into `_site/`, deploys that to `https://pmc-qb.web.app` (the site everyone uses), THEN publishes `firestore.rules` (website first, so a failed rules step never leaves the site half-updated). `firebase.json` publishes `_site/`, which is gitignored and only ever built in CI, so a local `firebase deploy --only hosting` has nothing to publish and can't leak the untracked student CSV/backup JSON in the working folder. Both sites share ONE Firestore database, so published rules apply to both at once; there is no staging database. The repo's `firestore.rules` is now the live source of truth: a production deploy overwrites any edit made directly in the Firebase console. The service account `firebase init hosting:github` created (`github-action-…@pmc-qb.iam.gserviceaccount.com`) needed the **Firebase Rules Admin** and **Service Usage Consumer** IAM roles added for the rules step. Until the `FIREBASE_SERVICE_ACCOUNT_PMC_QB` secret exists every step is skipped. HTML (including `/`) is served `no-cache` so teachers always get the latest build. (An earlier note described a `deploy-firestore-rules.yml` action; that file never existed.) `.gitignore` also lists `*.csv`, `pmc-qb-backup-*.json` and the upload-instructions file as a guard against committing student data.
- `PMC_Examination_SOP_v2.pdf` — the real official SOP; transcribed into the app's own "SOP" tab and into the difficulty/options-construction callouts in the question editor (`DIFFICULTY_SOP`/`OPTIONS_CONSTRUCTION_NOTE` in `index.html`). If this PDF is ever revised, those transcriptions need updating too — they're not generated from the PDF at runtime.
- `design-reference/` — prototype/source-art files (`pmc_4_v1.html`, a bubble-answer-sheet prototype, the logo's Illustrator source) kept for design reference, not runtime assets. `sundarstem_logo.png` stays at the repo root since `index.html` references it directly.
- `backup-viewer.html` — a standalone, read-only viewer for a backup JSON file (the kind the Admin tab's "Export all data" button produces). Still no Firebase imports and no writes anywhere — open it directly as a local file in any browser if the live site/Firestore is ever unreachable. Deliberately separate from `index.html`. As of Oct 2026 it does load MathJax + html2canvas from the same CDN URLs as `index.html` (the one exception to "no network calls"), gated behind its **Upload status** tab's "Download image…" button — every other tab (Questions, Contests, Assignments, Teachers, Curriculum) still works with zero network access. This exists for the actual real-world failure mode the file is for: Firestore is down, but a locked question in a contest still needs to reach Quilgo for the live exam. Ported from `index.html` (kept in sync manually, not generated): `FONT_LIBRARY`, `renderRichText()`, `commonEquationHtml()`, `optionsLayoutClass()`, `getQuestionOptions()`/`getCorrectOptionId()`, `questionPreviewHtml()` (trimmed -- no `includeAnswer`, and `revealAnswer` isn't exposed as a param at all here since this file has no caller that would ever want it `true`), `flattenMathToImages()`, `downloadQuestionImage()` (adapted to take a plain object instead of touching Firestore), and the MathJax `window.MathJax = {...}` inline-math config that MUST load before the MathJax script tag (easy to forget when porting -- without it, every `$x^2$`-style question silently fails to typeset, since MathJax v3 doesn't recognize single-`$` delimiters without this config). The **Upload status** tab (`renderUploadStatus()`) mirrors `index.html`'s `renderQuilgoBody()`: one card per contest (contests with something still pending float to the top and start expanded), each showing pending-vs-already-uploaded questions cross-referenced against `data.questions` by id, with a status pill per question (via `questionStatusInfo()`, same derived "Reviewed (awaiting lock)" as the live app's 4-way breakdown) and a Download button. There's no "mark uploaded" here -- this file can't write anywhere -- so marking still happens in the live app once it's back; this view is purely "get the image out" in the meantime. As of Oct 2026 the **Questions** tab also has real filters -- level/type/difficulty/status (`STATUS_FILTERS`, same "reviewed" derived option as `BANK_STATUS_FILTERS` in `index.html`)/chapter/skill/author/date-range/sort/search, all driven by `qFilters` + `filteredSortedQuestions()`, deliberately mirroring `filteredQuestions()` in `index.html` -- and every row (not just locked/uploaded ones cross-referenced through a contest) gets a **Preview…** button (`openPreview()`, a centered `.overlay`/`.drawer` modal showing `questionPreviewHtml()` plus status/author/date) and its own unconditional **Download image…** button. This was a deliberate widening from "only questions already in a contest paper can be recovered" to "every question in the backup can be recovered" -- a draft or not-yet-reviewed question is still better than no question if a paper has to go out during an outage. Chapter/skill/author filter options are derived from whatever's actually in `data.questions` (`distinctUnits()`/`distinctSkills()`/`distinctAuthors()`), not from the live app's hardcoded Beast Academy curriculum constant, which this file doesn't carry a copy of -- chapters show by raw unit code (e.g. "B3-C2") rather than "code — title".
- `backupFirestoreToDrive.gs` — a standalone Google Apps Script (paste into script.google.com, not part of the web app itself) that signs in as a dedicated read-only teacher account and writes an hourly JSON backup (same shape as `exportAllData()`/`backup-viewer.html` expects) to a Drive folder, so there's never more than ~1 hour of data to reconstruct if Firestore/the live site goes down, without anyone having to remember to click "Export all data" by hand. Talks to Firebase over plain REST (Identity Toolkit `accounts:signInWithPassword` for an ID token, then the Firestore REST API with that token as a Bearer credential) since Apps Script has no Firebase SDK -- this is the standard no-backend pattern for Apps Script + Firestore, and the signed-in account is bound by the exact same `firestore.rules` `isTeacher()`/role checks it would be through the real app. Full setup walkthrough is a comment block at the top of the file itself (Script Properties needed: `FIREBASE_PROJECT_ID`, `FIREBASE_API_KEY`, `BACKUP_EMAIL`, `BACKUP_PASSWORD`, `DRIVE_FOLDER_ID`, optional `MAX_BACKUPS` default 72); run `testConnection()` once to verify credentials, then `installHourlyTrigger()` once to start it. `pruneOldBackups_()` keeps only the most recent `MAX_BACKUPS` files it created (matched by filename prefix) so the folder doesn't grow unbounded. If `questions`/`contests`/`assignments`/`curriculumExtra`'s shapes ever change in `index.html`, this script needs no changes itself (it just mirrors whatever fields exist in Firestore) -- but if a NEW top-level collection is ever added that should be backed up too, both this script and `exportAllData()` need the same new `firestoreListDocuments_()` call added.
- `PROJECT_GUIDE.md` — the plain-language companion to this file: what the portal does, every tab's purpose, the full question lifecycle including peer review, daily limits, and admin controls. Written for Saffi/teachers/admins, not for an AI or developer picking up the code — update it alongside this file whenever a workflow (not just the data model) changes.

## Status as of this writing (Sept 2026)

**Note:** the section below describes the original MVP handoff and is now out of date — three feature phases have shipped since (rebrand/contests/print engine; QB Lead role/live preview/workload; dynamic options with images/shuffle/full-page editor/drag-and-drop contest ordering/SOP tab). See `git log` for the real history; treat this section as historical context for the *original* build, not current status.

Done and verified working end-to-end by the project owner:
- GitHub Pages live and serving `index.html` at the URL above.
- Firebase project created, Firestore database created, security rules published.
- Email/password auth enabled and working (swapped from an initial Google-sign-in-only build).
- Owner's own account added to `teachers` as `role: admin`.
- Successfully signed in and posted a test question — confirmed visible in the Firestore `questions` collection.

Known open items / things to sanity-check on pickup:
- Confirm whether the GitHub Action's two secrets were ever set up — if not, rules deploys are still manual.
- Only one teacher account exists so far (the owner). The rest of the teaching staff still need to be onboarded (self-signup on the site, then an admin adds their email to `teachers` in the Firebase console).
- No automated tests exist. Changes have been verified manually via the live site + Firestore console.
- The portal has never been used through a full real exam cycle yet — the post-test statistics (p-value/discrimination) feature is built and functional but untested against real data.
- Custom domain, Firebase Blaze upgrade, and Firebase App Hosting were all explicitly considered and rejected/deferred — GitHub Pages + Firebase Spark plan is the deliberate choice for this project's scale. Don't "fix" this unless asked.

## Working conventions

- Keep it a single-file static app unless there's a real reason to add a build step — that's a deliberate simplicity choice for a non-developer owner to be able to understand/edit/redeploy by hand if needed.
- Any change to `firestore.rules` needs to be pasted into the Firebase console manually (or pushed, if the Action's secrets are configured) — editing the file in the repo alone does **not** change what's enforced live.
- When editing `index.html`, keep the design tokens (CSS custom properties at the top) consistent — teal accent (`--accent`), Lexend/Public Sans/IBM Plex Mono type system, light/dark theme support via `prefers-color-scheme`.
