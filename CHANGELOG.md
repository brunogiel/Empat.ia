# Changelog

## 3.4.3 - 2026-12-17

A lesson in Spanish.

- **A self-contained lesson in Spanish** in `docs/lesson/es/`: one HTML file with four diagrams (the
  eight pieces, who does what, the chain of evidence, where you are), also as loose SVG files.
  The README links it and shows the phase diagram.

## 3.4.2 - 2026-12-09

Lessons from closing validation rounds.

- **Every decision moment is accounted for.** `7c` lists, per person, each moment where they
  decide (apply, do not apply, drop out); each one reaches the findings with its cause or is
  discarded in writing. A cause that sits in the client's own content is a recommendation for
  the client.
- **A weak or missing quote match never takes the transcript minute.** When `locate_quotes.py`
  gives `weak` or `not_found`, the minute is taken by hand and checked against the video.
- **A headline is rewritten only after the case-by-case table is shown**, because the same row
  can count differently depending on what is measured.
- **Clips are read before they are used:** burned captions against the transcript, the question
  that names what the answer refers to, interruptions cut, three to five frames checked.
- **The report is one piece per round**, readable by the client and by the designer, with each
  adjustment as a card that carries its evidence, its status and its recommendation.
- **Links take their ID from the storage's own API**, and the deliverables folder is built by
  script with a dry run.
- **The owner reviews change by change**, before and after, and the next round brings back only
  what is new.

## 3.4.1 - 2026-11-17

The method's files now agree with each other and with what the installer does.

- **`install.sh` installs `process-interview` next to `discovery-guide`**, and the method's agents
  in `agents/`. Every `agents/`, `templates/`, `scripts/` and `references/` path a step names exists
  after an install, and a test checks it.
- **One name for the method root, `<method-root>`**, defined once in `SKILL.md` for an install and
  for a clone of the repo.
- **Every key under `steps:` in `state.yaml` is a valid `--add`.** `start` and `design_challenge`
  answer like `plan`: nothing to create, and which section of the installed brief to write.
  `SKILL.md` lists the names of the optional files apart from the steps.
- **Each step says where its file comes from**, in line with the eleven-file install, and the steps
  without a gate (`gate: false`) say so in their Gate section, checked by a test.
- **Calibrations are written as rules a new project can apply**: check the first run by hand,
  recalibrate the feedback bands on 8 or more interviews of your own, measure the cost of the
  deictic resolver on your first session.
- The examples in `count_interview.py` and `segment_interview.py` use a generic interviewer label.

## 3.4.0 - 2026-11-17

Lessons from running the whole method, from the guide to the final report, on a real project.
Most of them move a check from "someone should notice" to a script or a gate. Every new column,
field and step is optional: a project installed with 3.3.0 keeps working.

### Added: checks that run as code

- **`verify_quotes.py` flags a quote whose cut may flip the meaning (`CUT?`)**: a negation right
  before the fragment, a "but" right after it, or a cut in the middle of a sentence. Quotes marked
  `vetoed:` in the evidence fail the run (`VETOED`) wherever they reappear (`--scan` for Markdown
  and HTML).
- **The quote parser reads validation sessions**, clock-prefixed lines and unlabelled continuation
  lines.
- **New `check_counts.py`:** compares every "X of N" with the support table of patterns, lists
  universals ("nobody", "most") with counterexamples from the transcripts, refuses a success tick on
  two people or fewer, and lists strong patterns with no insight (`--orphans`).
- **New `check_state.py`:** fails when two marks of `state.yaml` contradict each other or a
  sub-stage closes before the one before it, and warns when `next` points at something already done.
- **New `check_share.py`:** runs the quote, count, internal-mark and code checks on everything in
  `share/` and `8-report/` in one command, so a correction reaches what already went out. Text tagged
  `[not for the report]` cannot appear in a shared piece, internal codes fail the run (with an
  exceptions file), speaker notes stay out by default, and `--titles-from` catches titles that
  drifted from the canonical file. Run it with `--source` on the canonical Markdown as well.

### Added: gates, reviewers and what already went out

- **The verification log tracks "What already went out"**, with a state per file. When a corrected
  finding sits in a piece already shared, the piece is marked `outdated` and resending is decided.
  The devil's advocate's corrections reach the findings in the same step.
- **Sub-stages run one at a time, with one owner per piece.** A number that reaches the researcher
  before its checker is marked preliminary. A silent answer is never an Advance. An optional,
  declared compressed mode lets two sub-stages share a checkpoint.
- **Every model checker, in any phase, is seeded first** and runs on the right model tier. The rule
  and the tier table live in one place in `5a-debrief.md`. The ±6 lines context check covers video
  and audio clips against their caption.
- **`council.md` has a generative mode and a review mode.** Lateral voices generate; reviews go to
  expert roles and a simulated client validator, with a standard seven-reading panel for the report
  and a blind panel before the field. Reviewers receive the closed decisions: they may flag their
  cost, never reopen them, and the synthesis separates fact (fixed) from judgement (asked).
- **`templates/checkpoint.html`:** a self-contained checkpoint page with the four gate buttons, a
  reference per card, an "Already corrected" section and a button that copies the decisions.

### Added: evidence, consent and what the client asked for

- **Evidence rows and case sheets can mark who speaks** (`person` or `trade`) **and how a quote came
  out** (`premise`, `hypothetical`, `moderator`). Validation findings mark every task as reached
  alone, guided or induced.
- **`participant_names` in the project state** sets names, profile or nothing for each audience,
  with who authorized it. A per-person consent record (record, quote, name, clip) is crossed with
  the audience and the client contract before names or clips go out.
- **The brief lists what the client asked for**, and each phase close answers every item or moves
  it to the next round. A focus by profile is filtered when recruiting and asked in the session.
- **Screenshots and clips** use test data, get a three-frame review and blur what is sensitive. The
  recorder's automatic summary is not evidence: work on the whole transcript.

### Added: video and clips

- **The canonical minute of a quote is the video's.** The evidence keeps `t_transcript` and
  `t_video` as optional columns. Screen-shared sessions are processed with their video, sampled
  densely around clicks; anything not seen is declared as deduced. The recording is armed from the
  account of whoever keeps the material.
- **Optional `locate_quotes.py` and `cut_clips.py`**, on request, for any debrief: local
  speech-to-text aligned by words, clips with burned captions, a re-check that each clip says its
  quote (`ok: true`) and a thumbnail for PDF. A clip is chosen against the title it illustrates.
  See `docs/quote-clips.md`.
- **`resolve_deictics.py`** finds the participant's phrases with "this" or "here", pairs each with a
  strip of five frames of the shared screen and builds one sheet per session with the component,
  the element, the confidence and a capture. Only the reading of the frames is judgement. With
  `templates/deictic-glossary.md`, `templates/deictic-prompt.md` and `docs/deictic-resolver.md`.

### Added: the guide and the field

- **The guide is built structure first:** the sections table is approved before any question, and
  the researcher's braindump is saved as input. Twelve rules for writing the questions, and a guide
  template that reads well on a phone.
- **Exercises are piloted, fixed in writing, protected from cuts and counted**; the debrief says
  "not enough" under the declared minimum.
- **`templates/expert-consult.md`:** experts are witnesses, not users; their sample bias is named
  and what they say enters as a hypothesis.
- **New `export_guide.py`:** the client copy of the guide and each session's prep sheet, built from
  the master.
- **New step `1f`, meeting coverage:** what a client meeting said, mapped to the project files and
  approved before anything is edited. `init_project.py --add` errors say what to type.

### Added: validation

- **Bets live in `concepts.md`** with what confirms and what drops each one, even when the ideation
  is external; 7a rewrites them when the validation design changes.
- **7a brings the client's goal down to a behaviour you can watch**, asks for a real case before the
  prototype and orders tasks with a contamination table. Optional 7a.0 exercise menu with
  `build_menu.py`: go / maybe / no buttons that add minutes against the session.
- **7b gains a logistics checklist and `templates/moderator-feedback.html`** for sessions on a screen.
- **7c gains `templates/usability-matrix.md`**, an analysis guide and a cause for every failure: a
  failure of the prototype is not a finding.

### Added: presentation and report

- **New step 5b, presentation of the debrief:** a sample with one slide of each type and real
  content passes a gate before the deck is built, and a coverage table puts the client's questions
  against the deck.
- **The report keeps what the client already accepted as presented**, adds the validation as a new
  layer, orders "what happened" by the tasks of the script and puts temporary adjustments last.
  Counts go to the annex or the project's working notes, never to the speaker notes of the piece; what could not be seen goes to "what is left to measure".
- **Pieces are built by script from a canonical Markdown**, and a text rewritten by another model
  comes back as a table of changes, never as the file.
- **`templates/meeting-claims.md`:** what the researcher said in a client meeting, checked against
  the evidence and against the client's whole voted list.

## 3.3.0 - 2026-10-23

### Added: interviewer feedback describes how the person tells and what came out, per topic

Lessons from comparing two feedback formats on the five interviews of a real round. The format the
interviewer receives now has three parts, each row with a verdict (✅ good · 🟡 to improve · ❌ failed).

- **The exchange is the unit.** `segment_interview.py` cuts a transcript into exchanges: one real
  question plus everything the person says until the next one. An "ok" of three words or fewer does
  not cut. Recorder exports that name the other side with and without "(Name)" are read as one
  speaker. Same flags as the counter for recordings that open with chatter.
- **Three scales of how the person tells**, with every interview of the round on the bar: how much
  they tell (median words per exchange), how much they monologue (share of their words in answers of
  200 words or more) and how much they get to the point (of 10 answers, how many start by answering).
  `feedback_scales.py` draws them as SVG and writes the numbers per interview. Bands are provisional,
  set on five interviews; recalibrate with 8 or more.
- **Depth is read in the answer.** A concrete case, a reason, a tension or a generalisation, counted
  per topic of the project's own guide. `feedback_packs.py` builds the judge's packs from the guide's
  numbered blocks and their intent lines, with an option for logistics and one for "none of the
  topics"; packs ship in English and in Spanish (the wording measured on the round).
- **jev as an optional, experimental judge.** `classify_exchanges.py` and `jev_client.py` ask jev
  (typesafe.ai) one call per exchange, about one US cent per interview, with a cache. Without a key
  they exit with code 2 and the two scales that are plain counts still come out.
- **What is counted by hand, with a sheet for it.** "You asked for a case / a reason, and it came
  out" goes on `<base>-hand-count.md`, with the judge's reading of the answer pre-filled and its
  reading of the question only as candidates. Premise candidates go on the page only after a person
  confirms them.
- **New feedback page template**, with the scales, the per-topic table, the conduct table with four
  fixed biases (an idea of yours to confirm, a question that leads, a hypothetical, your word before
  theirs) and the next session. The markdown file is the internal worksheet behind it.
- **The rubric, the Guide, `process-interview`, the qualitative researcher and the feedback README**
  describe the new flow. `count_interview.py` stays as an internal diagnostic and its parser is
  shared with the new scripts.
- **CI runs every suite**, including the new `tests/test_feedback.py` and the quote checker's.

## 3.2.0 - 2026-10-16

### Added: the debrief runs in stages, with a standard checker

Lessons from a real debrief, applied to the method.

- **`5a-debrief.md` is split into sub-stages with a gate each:** 5a.0 analysis guide (optional, with a
  refuter), 5a.1 evidence (one case sheet per person, run in isolation; card sorting read as
  triangulation), 5a.2 patterns (inductive affinity before mapping to the research questions;
  mandatory axes of divergence; optional lateral guests), 5a.3 insights (one author; laterals and a
  devil's advocate), 5a.4 principles, HMW, coverage matrix and the validation-round guide.
- **A human checkpoint at every gate.** The checker filters; the researcher sees the evidence and
  decides: Advance, Deepen, Question or Council. The Guide no longer advances on the checker's verdict.
- **The standard checker:** `verify_quotes.py` first (deterministic), then ±6 lines of context on
  every quote that leaves, "does the quote support the claim?" with seeded errors as a control,
  qualitative-to-quantitative on everything that leaves, a devil's advocate before sharing, and a
  `verification-log.md`.
- **Fan-out table per sub-stage** (agents, tier, input, isolation) with a serial fallback for
  platforms without subagents.
- **Council variant "lateral guests":** restricted input, isolated, a role with a restriction and a
  quota, they generate and never judge; the orchestrator crosses and keeps only what traces back.
- **The report and anything shared** pass the qualitative-to-quantitative and devil's-advocate
  checks first, and are written in design-thinking language ("suggests", "to test").

## 3.1.0 - 2026-10-15

### Added: interview feedback judges whether the information came out

Lessons from real fieldwork, applied to the method.

- **The talk share is read against how talkative the interviewee was.** `count_interview.py`
  adds `interviewee_verbosity` to its JSON: a label (brief, normal, talkative, very talkative)
  from the mean words per answer, marked `calibrating`, with a note that the interviewer's share
  must be read together with it. The band edges are named constants at the top of the script
  (seed calibration: about 30 words per answer is normal, 55 and up is very talkative). A person of
  normal verbosity is never called brief.
- **Recordings that open with chatter.** `--skip-until-first-interviewee` starts counting at the
  first turn of anyone who is not the interviewer; `--start-line N` starts at a given line.
- **The feedback is judged on the information, not on the guide.** The rubric, the Guide, the
  `process-interview` skill, the feedback templates and the qualitative researcher say the same
  thing: changed wording, double questions and detours are not faults; a follow-up never asked or
  cards left unplaced are. Mean answer length, number of questions, depth probes and anchoring in
  a concrete episode stay.
- **The interviewer receives an HTML page.** New `interview-feedback.html` template (self-contained,
  light and dark, works at phone width) with the verbosity scale, the numbers against the previous
  interview, what worked, information that did not come out and a checklist for the next
  session. Create it with `--add interview-feedback-html --name <base>` (and
  `validation-feedback-html`). The markdown feedback is internal.
- **No codes in reports for people.** Feedback, the final report and the shareable snapshots state
  ideas in words; hypothesis and evidence IDs stay in the internal files.
- **Card sorting leaves a record.** The field process asks for a photo or screenshot of the final
  board before the call ends, pasted into the meeting notes, and treats cards or columns added
  live as a comparison caveat, not an error.
- **A drawer for the weeks in the field.** `4-field/notes.md` is born at install, so install is now
  eleven files, seven of them the user's. It holds the researcher's own emerging ideas, marked as
  readings and never as evidence; the editor empties it at the gate into the debrief.

### Earlier in this release

### Fixed: the interview counter read "why" by the word, and lost the other side's turns

The first real interview run through `count_interview.py` came back with a 89% interviewer
share and 26 "whys". Both were wrong, for two different reasons.

- **Long speaker labels.** Recorder exports name the other side `System audio (Name Surname)`.
  The label limit was 28 characters and 4 words, so every one of their turns folded into the
  interviewer's. The limit is now ~50 characters and 6 words (the frequency check still guards
  against a colon in prose).
- **"Why" was the whole measure.** The list counted `porque`, the conjunction, so the
  interviewee's own answers read as questions, and it ignored every other way of probing. The
  report now has a `probes` block: questions that went deeper in any form (once each, and per
  answer of theirs), split into anchors in a concrete last time, asked for the how or the
  signal, contrast or "anything else", and the direct why, kept on its own with its chains.
  `why_count` and `why_chains` stay in the output, now over questions only.
- **Feedback template and rubric** carry the new rows, with what not to conclude from them.
- `HOW` and `CONTRAST` are new pattern lists. A custom `--patterns` file that does not define
  them keeps working (they count as empty).

### Added: every phase folder says what it is for

An empty folder tells you nothing, and a shared folder reaches people who never read the root
README. Each phase folder now carries a short `0-README.md`: what the folder is for, what will
appear in it, and what to check before putting something in it (`_raw/` holds personal data).

- **Phases 2 to 5** get their README at install, so install is now ten files, six of them the
  user's. The test that counted six counts ten.
- **Phases 6, 7 and 8** keep being born with their first `--add`, so a project that skips them
  never sees them. The README arrives with the first file, and never overwrites one you edited.
- The Guide writes these READMEs in the project's language, in the same turn as the map.

### Added: the brief closes with a plan, and the map grows to eight pieces

No real project followed the five phases in a straight line: some skipped the market, some
entered after the interviews were done, some ran a round of validation, and all of them ended
with something to hand over. The method now matches that.

- **The brief closes with a `## Plan`**: which pieces the project uses, in what order, who does
  each, and when. `state.yaml` mirrors it under `plan:` as an ordered list of
  `{piece, status, owner, note}`, with status `planned`, `skipped`, `external` or `done`. **The
  order is the plan's, not the folder numbers'.** The step is `1e-plan.md` and it can run at any
  moment, including first, for a project that enters in the middle. A skipped or external piece
  is logged as an assumption. The default plan has the eight pieces, with 6 and 7 skipped.
- **Three new pieces**: `6-ideation/` (from the How Might We questions to three to five
  concepts, minimal), `7-validation/` (a task script, sessions `VAL-00X` with evidence
  `VAL-00X-NN`, and its own debrief) and `8-report/` (the final write-up). Phases 6 and 7 are on
  demand; the report is not. Their folders are not created at install: each is born with its
  first `--add`. `--add` takes `ideation`, `validation_guide`, `validation_capture`,
  `validation_debrief` and `report`, plus `validation-note|prep|feedback --name VAL-...`.
- **The ID prefix is checked by type**: `interview-*` needs `INT-`, `observation-*` needs
  `OBS-`, `validation-*` needs `VAL-`.
- `process-interview` also processes validation sessions and keeps a `validations` counter apart
  from `interviews`. `7-validation/tasks.md` is a second hard budget (100 lines), like the
  master guide.
- **One file, one job.** Every template opens with an `Owns:` / `Does not own:` line, and the
  editor routes by it. `profiles.md` keeps only the interview subject: the user vs. customer table
  moves to the brief ("Who is who"), the coverage plan to `knowledge.md` (a "who answers it"
  column) and the sample risks to `recruiting.md`. `--migrate` does not move sections of an
  existing project: the editor proposes it at the next gate.
- **The plan is a contract.** Each row of `plan:` and each row of the brief's `## Plan` table
  carries `owner`, `reviewers` (who validates or helps), `how` (the method in one line) and
  `done_when`. The Guide asks for them when it proposes the plan, checks a piece against its
  `how` and `done_when` before closing its gate (recommending `Deepen` or logging the deviation
  rather than closing in silence), and logs any change of method as a course change in
  `_engine/decisions.md`.
- **Shareable snapshots.** At every gate close and at the end of a session the Guide offers a
  single self-contained HTML in `share/YYYY-MM-DD-<slug>.html`, built only from project files
  (`templates/share.html`, plus a one-pager for the plan close). It never carries assumptions,
  co-pilot readings or quotes without consent. `share/` has no budget and is not routed.
- **`--migrate` leaves an old v3 folder fully upgraded.** It adds to `state.yaml` the `plan` step,
  phases 6-8 with their steps and the `validations:` counter, and to `budgets.yaml` the new
  budgets (the summary's budget is repointed to `8-report/`). Existing statuses and values are
  never changed. If the brief already has a `## Plan`, the default plan is not written: `plan:`
  stays empty and the Guide builds it from the brief, which wins on conflict. User files are not
  touched; the editor proposes the `Owns:` lines at the next gate.
- The plan's `piece` is a phase or a step; progress is `done` over the rows that are not
  `skipped`; the Guide checks `interviews.target` and `validations.target` against the plan.

### Changed

- **The one-page summary moves from `5-debrief/output/summary.md` to `8-report/summary.md`**, and
  now covers every round that ran, field and validation. `--add summary` is now `--add report`.
  **Migration:** run `init_project.py --migrate` on an existing v3 folder. It moves the file,
  repoints it in `state.yaml`, adds the default plan, never overwrites an existing
  `8-report/summary.md` and never deletes. Running it twice changes nothing.
- The Guide's status shows `Step {i}/{pieces in the plan, skipped excluded}`, not "N/10".
- Ideation and testing are no longer "coming": they exist, in minimal form.

### Earlier in this release

First real run of the method, second round of fixes.

### Changed

- Live notes taken during an interview go at the top of its transcript in `4-field/_raw/`, as a comment block. They used to end up at the bottom of the master guide or in a separate file, detached from the conversation they came from. `process-interview` reads them first.
- Every file of an interview shares one base name, `INT-00X-name-surname-company`. The date moves to the index. A reader of `4-field/` sees who each interview was with, not an alias and a date.
- One transcript per interview. A relabeled transcript replaces the raw one instead of sitting next to it; the first real run left three files for one conversation.
- `count_interview.py` skips `#` lines and starts at `# === INTERVIEW START ===` (or `# === INICIO ENTREVISTA ===`), so live notes and small talk live in the same file without being counted.
- The folder can be named `discovery-<project>/`. `init_project.py` takes `--folder`, and finds a single renamed folder without it.
- "What would the ideal platform look like?" joins the questions to avoid: it asks the interviewee to design the product. Ask about their ideal month.
- Step 4a described the v2 folder layout. It now describes `4-field/`.
- **Transcripts are Markdown, not `.txt`.** One file per interview,
  `4-field/_raw/INT-00X-name-surname-company-transcript.md`: a header, `## Live
  notes`, `## Before the interview`, then `## Interview` (or `## Entrevista`),
  one turn per paragraph. `count_interview.py` starts counting after the
  `## Interview` / `## Entrevista` line, never counts a markdown heading or a
  blockquote line, and still keeps a line like `#1 is speed` because it is
  something someone said. The old convention (`#` comments, `# === INTERVIEW
  START ===`) still counts the same way, so nothing written under the old
  rule needs rewriting.
- **Interview feedback is one file per interview**, not one accumulating log.
  `4-field/feedback/0-README.md` explains how to read them (measured vs read,
  coverage reported never scored, one shared Measured table so files compare
  side by side); `4-field/feedback/INT-00X-name-surname-feedback.md` holds
  each interview's entry. The single `0-interview-feedback.md` grew unwieldy
  the moment more than a couple of interviews were in, and made it easy to
  paste one interview's feedback under the wrong heading.
- **Client material now lands where a human can see it.** Briefs, decks,
  canvases, spreadsheets and whiteboards go to `1-desk-research/sources/`.
  `_engine/sources/` is reserved for the assistant's own working material
  (councils, data-reviews, guide-versions); mixing the two made it impossible
  to tell, from the folder alone, what the project had been fed versus what
  the assistant had produced along the way.
- **Evidence IDs are per interview**: `INT-00X-NN` (`OBS-00X-NN` for an
  observation), not a global `EV-NNN` counter. Two interviews can now be
  processed in parallel without their evidence rows colliding on an ID.
  `templates/evidence.md` also says plainly that a quote is copied verbatim
  from the transcript, transcription errors included, and should be checked
  against it.
- **Per-profile interview guides are one whole guide each, never deltas.**
  `3a-guide.md` said the opposite (deltas against a base guide) while
  `templates/guide.md` already said "one guide each, whole. Not deltas."; the
  step file now agrees with the template it ships. `docs/method-architecture.md`
  had the same stale claim and is fixed too.
- `templates/interview-note.md` no longer suggests a filename
  (`YYYY-MM-DD_profile_eXX_notes.md`): the file's name is the interview's base
  name, same as the transcript and the feedback file, and there is nothing to
  choose.
- `count_interview.py`'s `guide_blocks_note` and `interview-rubric.md` now say
  plainly that keyword-based guide coverage both over-reports (a long
  transcript touches a block's title words by chance) and under-reports (a
  block covered in different words never matches). This was already an
  approximation; now the failure mode is documented on both sides, as an open
  issue, not redesigned.
- `patterns_es.py`'s `CONCRETE` anchors only had feminine last-time forms
  ("la última vez"). Added the masculine and other common forms: "el último",
  "el otro día", "ayer", "la semana pasada".
- `templates/interview-prep.md` opens with a reminder to check whether the
  previous interview's retro (its note's "Guide / method learnings" section)
  proposed guide edits that are still not applied, matching the Guide's
  "moment 2" of feedback in `discovery-guide/SKILL.md`.

### Added

- `_engine/skills/`, for project-level wrapper skills (for example, one that
  fetches transcripts from the team's recorder). They belong to the assistant,
  not the human, so they never land in a numbered phase folder.
- `init_project.py --add <item> --name <base>` materialises a per-interview or
  per-observation file (`interview-note`, `interview-prep`,
  `interview-feedback`, `observation-note`) at its real destination
  (`4-field/<base>.md`, `4-field/_prep/<base>-prep.md`,
  `4-field/feedback/<base>-feedback.md`), validated against
  `^(INT|OBS)-\d{3}-[a-z0-9-]+$` and never overwriting an existing file.
  `PER_ITEM` existed since v3 but nothing ever called it; the Guide and
  `process-interview` copied templates by hand instead, with no protection
  against clobbering. `discovery-guide/SKILL.md`, `process-interview/SKILL.md`
  and `4a-interview-capture.md` now point at the command instead.
- `init_project.py --add` on an aggregate step (`interview_capture`,
  `debrief`, whose `file:` in `state.yaml` lists more than one path) now runs
  each concrete step it stands for and reports each one, instead of failing
  with a bare "Unknown step" that sent you back to read `state.yaml` by hand.
  `--add start` / `--add design_challenge` now say plainly that their file,
  `1-desk-research/brief.md`, is created at install, not via `--add`.
- `init_project.py --project-name` sets `project_name` in `state.yaml`
  directly; it used to always fall back to the project root's folder name,
  which is rarely the name the user gave the project.
- `templates/interview-note.md` gets a "Guide / method learnings" section
  (questions left on the table, concrete guide edits proposed not applied,
  whether a part 2 is warranted), matching what `process-interview`'s step 6
  already asked for but the template never had a place to hold.

### Fixed

- `count_interview.py`'s label-learning regex had no turn boundary, so a
  single-line export (the whole call on one line, or two-space-separated
  turns) could learn garbage labels from a colon inside prose, or silently
  fold the interview into one speaker at 0%/100% share. A candidate label now
  only counts at start of line, after a sentence ends (`.?!…` + whitespace),
  or after 2+ spaces, and cannot itself contain `.?!`. If parsing still finds
  only one distinct speaker, the script now exits with the same kind of clear
  error as "no labels found", instead of reporting numbers for one voice.

## 3.0.0 - 2026-09-24

Breaking. `discovery/` is numbered by phase and grows as you go. Existing projects migrate with
`python3 scripts/init_project.py --project-root <path> --migrate`, which moves files and never
deletes them. v1 and v2 folders are both handled.

### Why

The folder installed 21 files and 1,430 lines of blank forms, in English, with no indication of
when each one is used. A real run logged "the texts were moved to Spanish by hand" and "do not
run --force: it overwrites the Spanish". Two of the four problems were of the method's own
making: the language feature was announced in three places and built in none, and every install
carried ~400 lines of generic method text that is identical in every project.

### Added

- `tests/test_init.py`. Twenty checks, standard library only. The repository had no tests and no
  CI, which is how two breaking releases shipped in two days without either one running a clean
  install against itself.
- `scripts/count_interview.py` and `scripts/patterns_es.py`. The numbers behind interview
  feedback come from counting a transcript, so two runs agree. Anything that cannot be counted
  is reported as uncounted; nothing is estimated. Handles both one-turn-per-line transcripts and
  the single-line exports recorders produce.
- `references/interview-rubric.md` and `references/interviewing.md`. Eleven criteria, each
  sourced, plus the generic method text that used to be copied into every project.
- `AGENTS.md` and `CLAUDE.md` inside `discovery/`. Without them the method only worked when the
  skill was installed globally: a fresh session opening the user's project found an unexplained
  folder.
- `--add STEP`, so creating a phase's file is deterministic instead of copied by hand.
- `--overwrite-modified`. `--force` now only re-copies untouched files.
- `detect_version()`, replacing `looks_like_v1()`. The old function answered yes/no, so a v2
  folder read as "not v1" and got the new layout planted beside the old one silently.
- A fourth job for the `editor`: empty `notes.md` at every gate. An item bound for a phase that
  has not started stays put under a heading naming it.
- `4b-observation.md`. `state.yaml` declared eleven steps against ten files; `guide_context` had
  no file and lived buried in the field checklist.
- Interview feedback at three moments, given by the Guide. No new agent: the Guide's own
  contract already describes a coach, and its menu stays at four actions.

### Changed

- Six files install, and two of them are the user's. Everything else is born when its step
  starts, written in the project's language.
- Five numbered phases: desk research, profiling, the guide, the field, the debrief. Recruiting
  moves into phase 2, because it is the only step that takes days rather than hours.
- Observation moves out of the field kit and into the field, where it belongs, with `OBS-` notes
  alongside `INT-` ones feeding the same evidence ledger.
- `guide.md` cut from 125 to 93 lines: questions only, under a hard 100-line cap. It is the file
  that grew to 257 lines on the first external run.
- `principles.md` split four ways. It was five documents stapled together, and `findings.md` —
  added the day before — repeated four of its seven sections.
- Six interview trays collapse into `4-field/_raw/`. The field index goes from 14 columns to 7.
- The per-interview prep sheet replaces the one-page cheatsheet. It carries no line cap but must
  mark every block with a priority and a time box, which is what makes a long sheet usable under
  pressure.
- The README drops "The method won't let you skip", which contradicted the paragraph after it.
  Two named entry points replace it: "I just want the guide" and "I already did the interviews".

### Fixed

- `--force` overwrote hand-translated files with the English templates.
- The init planted v3 beside a v2 folder without a word.
- `state.yaml` declared eleven steps and shipped ten.
- `guide.md` told you to duplicate a section per profile while `modules.md` said that is never
  done. One mechanism now: one guide file per profile.
- `observation.md` was titled `# Context Guide` inside. Name and content never matched.
- The shipped guide template broke the line budget the method shipped alongside it.

### Planned, not in this release

- **Ideation** and **testing** as phases 6 and 7. Phase 5 already names the handoff; the
  method stops at the principles rather than pretending otherwise.

### Removed

- `field-kit/cheatsheet.md`, `field-kit/modules.md` and `interviews/README.md`. Migration
  archives the first two under `_engine/sources/` rather than deleting them.

## 2.0.0 - 2026-09-23

Breaking. The `discovery/` folder is reorganized into three zones. Existing projects migrate with
`python3 scripts/init_project.py --project-root <path> --migrate --lang <lang>`, which moves files
and never deletes them.

### Why

The first external run of the method produced a 257-line interview guide: it had absorbed the field
checklists, the recruiting logistics, the coding definitions and the assumption IDs, while the files
that own that content stayed empty. The guide was unusable in the room it was written for. Nothing
in the method routed the overflow or capped the growth.

### Added

- `field-kit/cheatsheet.md`. One page, hard budget, what the interviewer holds during the interview.
- `field-kit/modules.md`. Per-profile variants as deltas against the base guide.
- `findings.md`. The distilled layer between atomic evidence and design principles.
- `_system/budgets.yaml`. A line budget per zone 1 file.
- `agents/editor.md`. Runs at every gate: distills, routes misplaced content, trims by budget.
  It shows its plan, waits for an OK, and never deletes.
- A canonical path and an application ledger for council output. A council can return thirteen
  recommendations and have twelve applied; the ledger keeps the missing one visible.
- `language` in `state.yaml` and `--lang` on init.
  ⚠ **Corrected in 3.0.0.** This entry claimed the scaffolding was written in the project's
  language. It was not: `--lang` only stamped a string into `state.yaml` while the English
  templates were copied over it. The claim also appeared in `SKILL.md` and in a comment in
  `state.yaml`. Three places said it; no code did it.
- A field signal in `state.yaml`: from stage 07 on, zero interviews past `stale_after_days` is
  reported before anything else.
- `VERSION` and this changelog.

### Changed

- `discovery-document.md` is dissolved. Its summary moved to `challenge.md`, its index to
  `README.md`, its state to `_system/state.yaml`. State now lives in exactly one place.
- Renamed for clarity: `users-and-sample.md` to `who-to-talk-to.md`, `recruitment.md` to
  `recruiting.md`, `synthesis.md` to `principles.md`, `decision-log.md` to `decisions.md`,
  `interview-guides.md` to `field-kit/guide.md`, `field-checklist.md` to `field-kit/checklist.md`,
  `guide-context.md` to `field-kit/observation.md`.
- `evidence-ledger.md` moved from `interviews/` to `_system/`.
- Stage 06 gained a "What does NOT go here" routing table, a rule about renumbering reordered
  blocks, and gate questions about misplaced content.

### Fixed

- `SKILL.md` referenced `_template-notes.md`; the file has always been `_notes-template.md`.
- `inputs/` was created and documented nowhere. Removed; `interviews/incoming/` and `_sources/` cover it.
