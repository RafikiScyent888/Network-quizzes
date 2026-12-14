# Network+ quizzes — project context

Read with `/root/.claude/CLAUDE.md`, which sets the rules and wins over this
file: push to GitHub after each verified change, AAA contrast on painted
pixels, objectives from the owner's Google Doc, 20+ questions per topic.

## What this is

A static Network+ (N10-009 / V9) practice site: `index.html` (dashboard and
quick quizzes), `custom.html` (the Full Custom Quiz setup), `quiz.html`
(runner and results). The topic list and question bank are in
`assets/questions.js`, three lines long:

1. a comment
2. `window.OBJECTIVES`
3. `window.QUESTION_BANK`

Both are single-line JSON. Question ids are integers. GitHub Pages serves
`main`.

**Never run `tools/build-questions.mjs`.** It rebuilds the bank from the
legacy `Net + Day *.html` files and would wipe out the topic filing, the
answer-key fixes and every question added since.

## Topics (30 September 2026)

- **Source:** the 34 topics come from the owner's "All updated Objectives" doc
  (Network+ V9), numbered in its order. They are not CompTIA's numbers.
- **Filing:** all 670 questions were read and filed one by one. The owner saw
  the preview first and approved it.
- **Removed:** 20 questions tagged "6.1", ids 650–653 and 655–670. They were
  A+ Core 1 hardware questions (printers, RAID, cables, mobile), and the owner
  said "Remove them."
  - 654 (PAT) is kept: it is a genuine Network+ question, now under 2.1.
- **Question format** for new questions:
  - four options, with `correctIndex` varied
  - an `optionExplanations` entry for every option, and an `explanation`
    equal to the correct option's
  - the `domain`, `objectiveId` and `objective` of its topic
  - a `source` note saying it was written for the doc topic
  - stays inside the items the doc names for that topic
- **The floor:** each short topic is topped up to 25 (the 20 floor plus the
  standing five extra scenarios).
  - Topics still short are listed in `PENDING` in `verify/objectives.mjs`.
  - Take a topic off that list in the same commit that fills it; the check
    fails if a PENDING topic has reached 20.
  - The owner set the order: Network security (4.x) first, then the rest.
  - Ids 650–653 and 655–670 are retired; new questions start at 671.
- **Batches written:**
  - 30 Sept 2026, Network security: 145 questions, ids 671–815. 4.1 +15,
    4.2 +25, 4.3 +24, 4.4 +24, 4.5 +24, 4.6 +22, 4.8 +11, so every 4.x topic
    is at 25 (4.7 already had 31).
    - Distractors are near misses.
    - Option lengths are balanced: the right answer is the longest option in
    35 of 145, which is about chance.
  - 30 Sept 2026, Networking concepts: 45 questions, ids 816–860. 1.5 +24,
    1.7 +15, 1.8 +6, so each is at 25.
  - 30 Sept 2026, Network implementation: 13 questions, ids 861–873. 2.2 +6,
    2.4 +7, so each is at 25.
  - 30 Sept 2026, Network operations: 91 questions, ids 874–964. 3.2 +24,
    3.3 +24, 3.4 +23, 3.8 +20, so each is at 25.
  - 30 Sept 2026, Network troubleshooting: 24 questions, ids 965–988. 5.1 +10,
    5.4 +14, so each is at 25.
  - All 34 topics now have 20+ (968 questions). `PENDING` is empty; the plant
    for it carries its own list, so it still proves the rule.

## Score card, question map and filters (31 October 2026)

Built to the owner's decisions in the doc "Test banks: score card, question
map and filters (plan)" (https://claude.ai/artifact/6vcGwyvSsrwfHBWaKp6rq5),
the features the owner approved on Core 1 and Core 2, on this engine. The
owner saw the preview (the 34 colours, a quiz, the filters, Reset, results,
the dashboard, the Full Custom Quiz page, Easier reading, a phone) and
approved it: "Yes push it". Live on `main` the same day. (The CertMaster Learn
address, the one thing left open, was settled 7 November 2026.) Security+ runs
the same engine.
- **`assets/testbank.js`** holds it all: the topic colours, the Missed list,
  Shuffle order, Easier reading, the confirm dialog, the score card, "Study
  these first", the parts bar, the chips and the map. `quiz.js` uses it on the
  quiz and results; `index.html` and `custom.html` use it too.
- **Topic colours:** `TOPIC_COLOR`, 34 deep shades around the rainbow in topic
  order (the owner: "Rainbow colors still"), since light colours vanish on
  this light page. White lettering on each is over 7:1. Neighbouring topics
  are well apart; a few distant ones look alike, so a colour always goes with
  its topic's number. The parts don't brighten on hover (that dropped white
  lettering under 7:1); a white inner ring shows the pointer.
- **Dashboard:** "Study these first" and "Retake all missed" when the Missed
  list has anything on it; Shuffle order under the Quick Quizzes. The Full
  Custom Quiz page has its own Shuffle order box (the same setting) and a dot
  beside each topic.
- **Quiz and results:** the parts bar, chips (All, each topic by number, "New
  for the updated objectives" for the 318 questions whose `source` begins
  "written 30 Sept 2026", Missed), the "Jump to any question" map, the score
  card, "Study these first", "Retake all missed" and "Reset this quiz". The
  results' "Score by Objective" card is replaced by the score card. A square
  on the results map opens that question for review. The answering flow is
  unchanged (pick, Submit Answer, Next).
- **Modes in `nq_config`:** `missed` (the whole Missed list) and `topic`
  ("Practice this topic", up to 25, its missed ones included), beside `quick`
  and `custom`. `buildQuizQuestions(pool, count, mix, prepicked)` honours
  Shuffle order and records each question's answer `order`.
- **Keys:** `nq_missed_v1` (`{id: {n, at}}`; ids are numbers, stored as text),
  `nq_shuffle_v1`, and `cwp-easier-reading`, shared with the other test banks.
- **CertMaster Learn:** `CERTMASTER_URL` is the address the owner gave on 7 November 2026,
  https://www.comptia.org/en-us/resources/certmaster-training/learn/ (the owner: "needs to be the
  hyperlink for Review in CertMaster Learn across all of the quizzes"). It replaced CompTIA's sign-in
  page; `verify/scorecard.mjs` checks the link is exactly this address.
- **"Practice this topic" (7 November 2026):** the owner: "Please fix the to 'Practice this topic' across
  all of the quizzes." The link, the topic quiz's banner ("Practicing ...") and its title use the American
  spelling; `verify/scorecard.mjs` checks the link's words and that no "Practis" is left on the page. The
  internal attribute `data-practise` keeps its name: students never see it.
- **Paused quizzes:** Security+ used to save under the same `nq_paused_state`
  key (both sites share the address). Since 31 October 2026 Security+ has its
  own keys, and `loadPaused()` here ignores a paused quiz whose questions
  aren't all this bank's.
- A quiz still lives in memory until Pause. Reset, leaving a quiz part-way and
  finishing with questions left all ask first. `window.quizState()` is a
  read-only copy for the checks.

## Light or dark (31 October 2026)

The owner asked for a dark/light switch on every test bank ("we need to keep
things easy for my students to read"). Core 1 was previewed first; the owner
approved it and said of the other four: "Push it and do the rest". Decided by
the owner before building:
- **One choice for the whole program:** the key is `cwp:theme` ("light" or
  "dark"), the same key the acronym sites use. Nothing is saved until the
  student presses the button.
- **Until the student chooses, the page follows the device**, live; once
  chosen, the choice wins over the device. (Only Core 1 starts dark.)

How it works:
- Each page's head stamps `data-theme` on `<html>` before it paints.
- `#themeBtn` beside Easier reading, wired by `TB.initTheme()` (index,
  custom, and `quiz.js`). It names where it goes ("Dark mode" on the light
  page), with a moon or sun; its label says both.
- **Dark mode** is the block at the end of `assets/style.css`, every rule
  under `:root[data-theme="dark"]`: the program's dark look, as on Core 1
  (light lettering on deep navy, cyan buttons with dark lettering, a yellow
  focus ring). The ordinary-button rule sits in `:where()` so the ghost and
  top-line buttons keep their outline.
- **Topic colours in dark mode:** `TB.TOPIC_BRIGHT`, a bright shade of each
  of the 34 hues, dark lettering over 7:1, neighbours alternating in
  lightness; as with the deep set, a few distant ones look alike, so the
  number always goes with the colour. `tc(id)` carries both (`--tc`, `--tcb`).
- Three lines had their grey written into the page (`color:#475569`); they
  now use `var(--muted)`, so dark mode can change them.
- **Security+ runs the same engine** and gets the same change.

## AAA on gradients (fixed 31 October 2026)

The contrast check only took a background colour that covered 8% of a text's
box, so on a gradient it found none and passed the text unmeasured. Fixed in
`verify/contrast.mjs`: the darkest and lightest parts of a gradient are now
measured too. It found the tiles' bright glow spots behind their lettering
(white on the green glow 1.6:1, the grey 2.1:1, the yellow 3.7:1), and the
orange, green and yellow ends too light. The glows are gone; each tile keeps
its hue, deeper (fire a deep ember, green a deep green); the small counts sit
on a darker backing; the quiz's header bar and its pills likewise. Over 7:1
(4.5:1 for the large titles), both modes.

## Checks: `verify/` (need Playwright; not needed to run the site)

- `node verify/objectives.mjs`
  - Checks the bank against `verify/objectives-netplus-2026-09-30.md` (the
    doc, verbatim).
  - Drives `custom.html`.
  - Checks that no removed A+ id is reused, and plays a quiz on the newest
    topics, answering right and confirming each one is marked right, and that
    the results screen's per-topic score bars paint.
  - `--plant` runs 18 plants.
- `node verify/retake.mjs`
  - Drives "Retake the ones I missed" end to end.
  - `--plant` runs 7 plants.
- `node verify/scorecard.mjs`
  - Drives the score card, map, chips, parts bar, Missed list, Reset, the
    prompts, Shuffle order, review, Easier reading and light or dark (the
    device followed, live, until chosen; nothing saved until then; the
    button's words; `cwp:theme` on every page; a choice from another site;
    the choice beats the device; the bright shades) across the three pages.
  - `--plant` runs 33 plants (`--only=<name>` runs one).
  - Fixed 31 Oct: the "finish with questions left" step went to the last
    square after a reshuffle, which about one run in ten held the question
    already answered; it now answers it only if it is still open. A failed
    drive now reports the lines it was on.
- `node verify/answers.mjs`
  - Checks that no wrong option carries the explanation, and that the three
    keys fixed on 30 Sept (169, 173, 175) are right on the page.
  - `--plant` runs 4 plants.

## Fixed 30 Sept 2026

- The results screen's per-topic score bars never filled: `.breakdown-fill`
  is an inline `<span>`, so its width was ignored. It is now `display: block`.

## Contrast (fixed 30 September 2026)

Every student-facing screen meets AAA on painted pixels. The owner approved
the before/after preview: "I like all of the changes in all of the quizzes".
- The approved colours are in a block marked "AAA contrast" (at the end of `assets/style.css`).
- Colour changes stay in the royal palette, with no new hues.
- Disabled buttons are no longer faded out. They're solid silver with a dashed
  border and readable text.
- `node verify/contrast.mjs` drives every screen (dashboard, setup, question
  before and after answering, results, paused-quiz banner; since 31 October
  also a chip and a part chosen, every part hovered, the confirm dialog,
  Easier reading on every page, and a phone) and fails on
  anything under 7:1 (4.5:1 for large text). `--plant` puts back the old
  sky-blue buttons and must fail.
- Since 31 October it drives every screen twice, dark then light, each in a
  fresh browser, fails if a sweep finds the page in the other theme, and
  measures text on gradients (above). `--theme=dark` runs one. Calibrated
  with plants: faint dark-only text, an unreadable dark chip, a glow tile put
  back, a hard-coded grey put back, the theme setting ignored; all caught.

Run it after any colour or layout change.

## The accreditation pass (14 December 2026)

The owner said yes to the program footer on every site (13 December 2026), which covers the footer this file had waiting. Every page
was measured as it opens (desk and phone), after every press, with every control reached by Tab and hovered, in both themes and on a
device set to dark, and for footers, covers, overlap, width and outside fetches. Before: 0 of 414 runs under the floor as the pages opened; after presses, one kind (the Full Custom Quiz page's warning, below); the footer was the short one.
- **The program footer**, its own navy band with the program's full wording, from `renderFooter()` in `assets/common.js`, on the dashboard, the Full Custom Quiz page and the quiz (it said "Network+ Practice Hub · For educational purposes only · Not affiliated with CompTIA").
- **The Full Custom Quiz page's warning** when the picked topics hold too few questions ("Only 0 questions available ...",
  after Deselect All): `#991b1b` on its pale red was 6.80:1; same hue, deeper (`#7f1d1d`), 8.2:1.
- Every check here names the browser where the November rebuild put it (`/opt/pw-browsers/chromium`; `CHROME` still comes first).
- **`bash verify/all.sh`** runs the program's tools (see CySA-Sims' and Network-Sims' CLAUDE.md for how each works and was
  calibrated) and then this bank's own checks (objectives, scorecard, retake, contrast, answers). Each own check has its plants (`--plant`, above).
