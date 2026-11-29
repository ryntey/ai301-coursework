# Toolkit Portfolio

Path: `beat-3-portfolio/toolkit-portfolio.md`

This file is Assignment 6, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. It has been waiting here since you created the repo in unit 1;
unit 9 is when you write it.

**Only this page is read.** Your `tools/` folders and your installed skill folders are never
opened, so every piece of evidence you want seen has to live inline here: an output excerpt,
a before/after pair, a dated commit reference.

**Write every sentence yourself.** AI may gather diffs, dates and excerpts for you; it does
not draft entries.

**Keep every section header below under its exact name** — Featured Tools, Inventory, The
Arc, and Limitations and What's Next. Feature three or four tools, each in the entry shape
shown below; give every other tool one inventory line.

**Some lines below are labelled, and the label is how they are read.** Three places on this
page use a `Label: your words` shape — the arc's beats, the tool-limits list, and nothing
else. Keep those labels exactly as written, one per line, and never delete a labelled line:
where you have nothing to put after a label, write `none` and move on. A deleted label reads
as a deleted answer.

**Before you finish**, replace every `[bracketed prompt]` with your own words, then delete
the unused `[Tool name]` entry stub, its copy-me sentence, and the prompt sentences under
each header. A leftover bracketed prompt reads as unfilled.




**Student:** Lauryn Allotey

## Featured Tools

Issue-Scout, plan-check, repro-check

I picked these tools because the initial issue select set the stage for everything else, and the upgrade was the biggest way for me to showcase my own improvement and comfortability in working. Repro-check, in that it helped me most clearly place myself in the middle of an open source project. Pr-Precheck was similar, but coming from the previous assignments, the insight was particulatly helpgul. Plan-check was one of the most intricate in terms of creating a rubric based on things that feel abstract or so innate that you don't give it as much thought as the assignment asked; specifically,  guiding your tool based on how you would say something, making sure not to overpromise, or doing exactly as you say.



Full credit asks the featured set to show real change: **at least two** of your featured
entries should show a tool that visibly moved through use. An honest entry for a tool that
barely changed — saying so, dating what did happen, and giving the reason — earns the solid
middle tier and never fails you.

Each tool's honest limit is not written here. It goes in the tool-limits list at the
bottom of this page, one line per featured tool, so that the limits sit together and can be
read as a set.

 
Copy the entry shape below once per featured tool and fill it there.

**Issue-Scout**


What it is, and the judgment hole I wrote: ✍️ Facts:

Started as unit 1's issue-select; in unit 5 it became a scout that searches GitHub itself.
Your judgment: the fit profile (senior CS major back after a year off; Python; small bug/docs/test work; beginner-friendly projects), three gh search issues queries, and ranking filters that drop assigned or stale issues and sort by fewest comments.
How it evolved, dated: ✍️ Facts:

Unit 1: issue-select, graded issues you gave it.
2026-11-19 (unit 5): added search queries and ranking filters; first scan graded five issues; changes after the first run logged in scan-notes.md.
2026-11-25 onwards: the issue it surfaced, #8503, turned out to need mostly C++ (Rover firmware), with Python only in the autotest, which doesn't match the Python line in your profile.
Evidence: ✍️ pick one short excerpt:

a line from your first scan's verdict on #8503 (from scan-notes.md or the scan output), and/or
the facts it matched on: #8503 was open, unassigned, labelled good first issue, with no linked PR.

Repro-Check

What it is, and the judgment hole I wrote: ✍️ Facts:

Grades a reproduction: is the failing behaviour observed, on a named version and environment, with a control?
Your judgment: the rubric and your voice guide (rules "No empty promises", "Know vs. Infer!", "Name It!").
How it evolved, dated: ✍️ Facts:

Unit 2: built and evaluated on the course eval set (beat-1-sandbox/unit-2/eval-run.txt).
2026-11-25: original scoped to Path Review, so you made repro-check-wild (Repo: ArduPilot/ardupilot, ArduPilot house rules), original left unchanged.
It accepted your v2 SITL repro on master dc9c4e2 and flagged that the failsafe was logged as "Radio Failsafe", not "GCS Failsafe".
Missed: <paste lines> placeholders left in your posted repro comment (caught later by plan-check), and that your FS_ACTION=2 run triggered after Mission Complete.
Evidence: ✍️ a short excerpt, e.g. the log lines it accepted:

MSG Mission: 4 WP
MSG Radio Failsafe
MODE Mode : 11   (RTL)
Plan-Check

What it is, and the judgment hole I wrote: ✍️ Facts:

Grades a plan package (plan.md + plan comment) against the issue and repro.
Your rubric checks: diagnosis-grounded, scope-bounded, executable, test-decisive, honest-unknowns (preferred), comms-thread-aware, comms-policy-compliant.
How it evolved, dated: ✍️ Facts:

Unit 3: built on Path Review issue #75 (beat-1-sandbox/unit-3/plan.md).
2026-11-25: the original refused #8503: "Repo: codepath/pathreview-ai301-fa26-howard … Do not grade plan packages for issues in any other repository". You made plan-check-wild.
First wild run: verdict reject. comms-policy-compliant: FAIL, because there was no plan comment, so no AI disclosure. It also flagged the placeholders in your public repro comment, plan.md reading like instructions ("Decide on one of these…"), a cut-off last line, and the unanswered #35315/#35249 question.
It reported its own gap: procedure.md is written for eval bundles and says nothing about gathering live evidence or a missing plan comment.
You rewrote plan.md, wrote and posted the plan comment with an AI disclosure, and it accepted.
Evidence: ✍️ a before/after pair, e.g.:

before: {"name": "comms-policy-compliant", "grade": "fail", "evidence": "... no candidate plan comment exists ..."}
        "verdict": "reject"
after:  "verdict": "accept"   (plan comment posted: issuecomment-7170178573)
PR-Precheck

What it is, and the judgment hole I wrote: ✍️ Facts:

Grades a candidate PR against the plan it implements, the issue, and the repo's standards.
Your rubric checks: diff-within-plan, description-matches-diff, repro-rerun-before-after, repo-checks-shown, diff-clean, template-asks-met, ai-disclosure (all required), thread-direction-engaged (preferred).
How it evolved, dated: ✍️ Facts:

Unit 4: built on the course eval set (beat-1-sandbox/unit-4/eval-run.txt).
2026-11-28: getting the branch ready for it surfaced what diff-clean and repo-checks-shown look for: autotest "Failed to find tests" (test not registered), a tab-indented line in Rover.h, flake8 E303 too many blank lines. All fixed; autotest 4/4 PASSED.
2026-11-29: wild run (ArduPilot scope, diff against master, plan at ~/ardupilot-8503/plan.md), in a separate Claude Code session because your VS Code account was out of credits. Verdict: accept. Fixes flagged: DO_LAND_START "item 4" (really item 5), "GCS failsafe" where the logs say "Radio Failsafe", stale local plan.md ("Deviations: None yet", leftover <…>), two repo checks your plan promised but you hadn't run, the untested from-MANUAL case, and an unfinished sentence in your AI disclosure (voice guide: "Things I never post").
Evidence: ✍️ e.g.:

{"name": "repo-checks-shown", "grade": "pass", "evidence": "'Autotest: FailsafeDoLandStart (new), GCSFailsafe, ThrottleFailsafe: all PASSED'"}
"verdict": "accept"
and one flagged fix, e.g. "mission with DO_LAND_START at item 4" → item 5.

Inventory
✍️ one line per tool you don't feature. Facts:

issue-select (unit 1): the original selector issue-scout grew from; graded issues you supplied, didn't search.
If you feature only three of the four above, the fourth goes here instead.
Your current line says pr-precheck "passed its first run and didn't require much tweaking". That doesn't match what happened: it needed a -wild copy, and its first real run flagged six fixes. Change it, or feature pr-precheck instead.

## Inventory

- Pr-precheck: It is the tool that, it passed its first run and didn't require much tweaking..



## The Arc

The story of the toolkit in order: friction, change, result, dated.
Your weekly Toolkit entries are the source; read your own record and
tell it oldest first.

Write one block per beat, in the shape below, oldest first. Keep all four labels on every
beat, each on its own line. The `Result:` line is what the beat was for: it says what
happened *after* the change, which is not the same sentence as the change itself. If a beat
never reached a result, write `Result: none` — an honest beat that did not land still counts
fully as a beat.

Full credit asks for **at least two** beats whose `Result:` line names something that
actually happened afterwards. A beat about something that did not work counts fully as a
beat, and when the work happened never moves this score.

**Beat 1**
Date: [a date, or a month and year]
Friction: [what was going wrong, and how you noticed]
Change: [what you changed because of it]
Result: [what happened afterwards, or the word none]

**Beat 2**
Date: [a date, or a month and year]
Friction: [what was going wrong, and how you noticed]
Change: [what you changed because of it]
Result: [what happened afterwards, or the word none]

Copy the beat shape above for as many beats as your term had.

## Limitations and What's Next

[The honest limits, and what comes next, in your own sentences.]

**Tool limits.** One line per featured tool, in the same order as the entries above, naming
where that tool still stops or what it still gets wrong. A small honest limit is full credit;
"none really" is not a limit. If a tool genuinely has none you can name, write `none` after
its label rather than deleting the line.

issue-scout: [where this tool still stops, in plain words, or the word none]
repro-check: could be better in saying exactly how it runs on vomputer[where this tool still stops, in plain words, or the word none]
issue-scout: ✍️ fact: it checks labels, activity and assignment, but not the language of the files a fix would touch (#8503 is C++ firmware) repro-check: ✍️ facts: it accepted a repro whose posted comment still had placeholders, and an FS_ACTION=2 run that triggered after the mission had finished; your current line ("could be better in saying exactly how it runs on computer") is a start — make it specific plan-check: ✍️ fact: procedure.md only covers eval bundles; it says nothing about gathering live evidence or what to do when the plan comment is missing pr-precheck: ✍️ fact: its scope and paths are hard-wired to Path Review (unit-3 plan path, main); description-matches-diff checks claims about the change but not factual claims in the test section (it passed while "item 4" was wrong)
