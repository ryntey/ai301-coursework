# Toolkit Portfolio

Path: `beat-3-portfolio/toolkit-portfolio.md`

This file is Assignment 6, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. It has been waiting here since I created the repo in unit 1;
unit 9 is when I write it.

**Only this page is read.** my `tools/` folders and my installed skill folders are never
opened, so every piece of evidence I want seen has to live inline here: an output excerpt,
a before/after pair, a dated commit reference.

**Write every sentence myself.** AI may gather diffs, dates and excerpts for I; it does
not draft entries.

**Keep every section header below under its exact name** — Featured Tools, Inventory, The
Arc, and Limitations and What's Next. Feature three or four tools, each in the entry shape
shown below; give every other tool one inventory line.

**Some lines below are labelled, and the label is how they are read.** Three places on this
page use a `Label: my words` shape — the arc's beats, the tool-limits list, and nothing
else. Keep those labels exactly as written, one per line, and never delete a labelled line:
where I have nothing to put after a label, write `none` and move on. A deleted label reads
as a deleted answer.

**Before I finish**, replace every `[bracketed prompt]` with my own words, then delete
the unused `[Tool name]` entry stub, its copy-me sentence, and the prompt sentences under
each header. A leftover bracketed prompt reads as unfilled.

**Student:** Lauryn Allotey


## Featured Tools

Full credit asks the featured set to show real change: **at least two** of my featured
entries should show a tool that visibly moved through use. An honest entry for a tool that
barely changed — saying so, dating what did happen, and giving the reason — earns the solid
middle tier and never fails I.

Each tool's honest limit is not written here. It goes in the tool-limits list at the
bottom of this page, one line per featured tool, so that the limits sit together and can be
read as a set.

 
Copy the entry shape below once per featured tool and fill it there.

Issue-Scout, plan-check, repro-check, pr-precheck

I picked these tools because the initial issue select set the stage for everything else, and the upgrade was the biggest way for me to showcase my own improvement and comfort in working. Repro-check, in that it helped me most clearly place myself in the middle of an open source project. Pr-Precheck was similar, but coming from the previous assignments, the insight was particulatly helpful. Plan-check was one of the most intricate in terms of creating a rubric based on things that feel abstract or so innate that I don't give it as much thought as the assignment asked; specifically,  guiding my tool based on how I would say something, making sure not to overpromise, or doing exactly as I say.

Issue-Scout

What it is, and the judgment hole I wrote:

Started as unit 1's issue-select; in unit 5 it became a scout that searches GitHub itself.
My judgment: the fit profile (senior CS major back after a year off; Python; small bug/docs/test work; beginner-friendly projects), three gh search issues queries, and ranking filters that drop assigned or stale issues and sort by fewest comments.

How it evolved, dated:
Unit 1: issue-select, graded issues I gave it.
2026-11-19 (unit 5): added search queries and ranking filters; first scan graded five issues; changes after the first run logged in scan-notes.md.
2026-11-25 onwards: the issue it surfaced, #8503, turned out to need mostly C++ (Rover firmware), with Python only in the autotest, which doesn't match the Python line in my profile.

Evidence:
"## Direct grade — 2026-11-18 (ArduPilot #25792, #8503)

Hand-fed URLs, no search. #25792 rejected (open PR #30863), #8503 accepted."

#8503 was open, unassigned, labelled good first issue, with no linked PR.

Repro-Check

What it is, and the judgment hole I wrote: 

Grades a reproduction: is the failing behaviour observed, on a named version and environment, with a control?
Judgment: the rubric and my voice guide (rules "No empty promises", "Know vs. Infer!", "Name It!").

How it evolved, dated: 
Unit 2: built and evaluated on the course eval set (beat-1-sandbox/unit-2/eval-run.txt).
2026-11-25: original scoped to Path Review, so I made repro-check-wild (Repo: ArduPilot/ardupilot, ArduPilot house rules), original left unchanged.
It accepted my v2 SITL repro on master dc9c4e2 and flagged that the failsafe was logged as "Radio Failsafe", not "GCS Failsafe".
Missed: <paste lines> placeholders left in my posted repro comment (caught later by plan-check), and that my FS_ACTION=2 run triggered after Mission Complete.

Evidence:
MSG Mission: 4 WP
MSG Radio Failsafe
MODE Mode : 11   (RTL)
Plan-Check

What it is, and the judgment hole I wrote: 

Grades a plan package (plan.md + plan comment) against the issue and repro.
My rubric checks: diagnosis-grounded, scope-bounded, executable, test-decisive, honest-unknowns (preferred), comms-thread-aware, comms-policy-compliant.

How it evolved, dated: 

Unit 3: built on Path Review issue #75 (beat-1-sandbox/unit-3/plan.md).
2026-11-25: the original refused #8503: "Repo: codepath/pathreview-ai301-fa26-howard … Do not grade plan packages for issues in any other repository". I made plan-check-wild.
first wild run: verdict reject. comms-policy-compliant: FAIL, because there was no plan comment, so no AI disclosure. It also flagged the placeholders in my public repro comment, plan.md reading like instructions ("Decide on one of these…"), a cut-off last line, and the unanswered #35315/#35249 question.
It reported its own gap: procedure.md is written for eval bundles and says nothing about gathering live evidence or a missing plan comment.
I rewrote plan.md, wrote and posted the plan comment with an AI disclosure, and it accepted.

Evidence:
before: {"name": "comms-policy-compliant", "grade": "fail", "evidence": "... no candidate plan comment exists ..."}
        "verdict": "reject"

after:  "verdict": "accept"   (plan comment posted: issuecomment-7170178573)

PR-Precheck
What it is, and the judgment hole I wrote:

Pr-Precheck grades a candidate PR against the plan it implements, the issue, and the repo's standards.
My judgment: diff-within-plan, description-matches-diff, repro-rerun-before-after, repo-checks-shown, diff-clean, template-asks-met, ai-disclosure (all required), thread-direction-engaged (preferred).

How it evolved, dated: 
Unit 4: built on the course eval set (beat-1-sandbox/unit-4/eval-run.txt).
2026-11-28: getting the branch ready for it surfaced what diff-clean and repo-checks-shown look for: autotest "Failed to find tests" (test not registered), a tab-indented line in Rover.h, flake8 E303 too many blank lines. All fixed; autotest 4/4 PASSED.
2026-11-29: wild run (ArduPilot scope, diff against master, plan at ~/ardupilot-8503/plan.md), in a separate Claude Code session because my VS Code account was out of credits. Verdict: accept. Fixes flagged: DO_LAND_START "item 4" (really item 5), "GCS failsafe" where the logs say "Radio Failsafe", stale local plan.md ("Deviations: None yet", leftover <…>), two repo checks my plan promised but I hadn't run, the untested from-MANUAL case, and an unfinished sentence in my AI disclosure (voice guide: "Things I never post").

Evidence: 
{"name": "repo-checks-shown", "grade": "pass", "evidence": "'Autotest: FailsafeDoLandStart (new), GCSFailsafe, ThrottleFailsafe: all PASSED'"}
"verdict": "accept"

and one flagged fix, e.g. "mission with DO_LAND_START at item 4" → item 5.


Inventory

issue-select (unit 1): the original selector issue-scout grew from; It graded issues I supplied and did not search for issues itself.


## The Arc 

Beat 1 Date: September–November 2026 (units 1–4, the sandbox; last eval run 2026-11-16) 

Friction: 
Unit 1 (issue-select): eval stuck at 16/20, then 17/20, across repeated runs ("16/20 16/20, 16/20.., 17/20, 17/20, 17/20...").
Unit 2 (repro-check, 2026-11-04): only 18/20, exactly on the bar; pkg-05 and pkg-12 were wrongly accepted, both "failed: steps-followable". 

Change: 
Unit 1: "fixed Claude connection", then re-ran the eval.
Units 2–4: revised each rubric against the eval set before committing the final eval-run.txt. 

Result: 
Unit 1: "agreement: 19/20 scored items (bar: 18/20: PASS)" (2026-10-08); the tool accepted Path Review #64.
Unit 3 (plan-check, 2026-11-13) and unit 4 (pr-precheck, 2026-11-16): "agreement: 20/20".
Unit 4: my own pr-precheck accepted my draft, and I opened Path Review PR #97 (fix/75-env-example-openrouter-key).


Beat 2 Date: November 2026 (units 5–8; 2026-11-19 to 2026-11-25) 

Friction: 
2026-11-19: the scout surfaced ArduPilot#8503, whose fix is mostly C++ firmware, not the Python my profile asked for.
2026-11-19: my first attempt let Claude run ahead (four commits, patches, autotest); writing it up, I couldn't explain the details.
2026-11-25: the original plan-check refused #8503: "Do not grade plan packages for issues in any other repository".
2026-11-25: plan-check-wild's first run rejected the package: comms-policy-compliant: fail (no plan comment, so no AI disclosure), and placeholders were showing in my public repro comment. 

Change: 
Started over and ran every step myself on my own Mac, asking Claude to explain each edit.
Made -wild copies of repro-check and plan-check scoped to ArduPilot/ardupilot, leaving the originals unchanged.
Rewrote plan.md as my own plan, and wrote and posted a plan comment with an AI disclosure (issuecomment-7170178573). 

Result: 
repro-check-wild accepted my v2 reproduction on master dc9c4e2.
plan-check-wild's second run accepted the package.

Submitted my reproduction (https://github.com/ArduPilot/ardupilot/issues/8503#issuecomment-7168370186) and plan comments (https://github.com/ArduPilot/ardupilot/issues/8503#issuecomment-7168305085).

Beat 3 Date: 2026-11-28 to 2026-11-29 (units 9–12) 

Friction: 
Autotest said "Failed to find tests {'FailsafeDoLandStart'}" even though the build passed.
CI's python-cleanliness job failed on my first push: "rover.py:2045:5: E303 too many blank lines (2)"; Rover.h also had a tab-indented line.
my first "after" SITL log had the failsafe trigger after the rover had already passed DO_LAND_START (17:20:50 → 17:21:10), so it proved nothing.
pr-precheck-wild flagged "DO_LAND_START at item 4" (really item 5), "GCS failsafe" (the logs say Radio Failsafe), and a stale local plan.md. 

Change: 
Registered the test in tests(), removed the tab and the extra blank line, and rebased onto master 5b556d3.
Re-ran the after case with the heartbeat cut right after Mission: 2 WP, plus the fallback case.
Updated the PR description and plan.md to correct the differences in code and remove outdated information flagged by PR-Precheck.

Result: 
All four autotest steps PASSED, and both subtests ran (Landing sequence start; No DO_LAND_START in mission).
run_flake8.py passes on the pushed commit 97ccc0d.
The re-run log showed Mission: 2 WP → Radio Failsafe → Mission: 5 LandStart → Landing sequence start → Mission Complete, with no mode change.
pr-precheck-wild: "verdict": "accept". Submitted my PR (https://github.com/ArduPilot/ardupilot/pull/35432)



## Limitations and What's Next

[The honest limits, and what comes next, in my own sentences.]

**Tool limits.** One line per featured tool, in the same order as the entries above, naming
where that tool still stops or what it still gets wrong. A small honest limit is full credit;
"none really" is not a limit. If a tool genuinely has none I can name, write `none` after
its label rather than deleting the line.

issue-scout: it checks labels, activity and assignment, but not the language of the files a fix would touch (#8503 is C++ firmware) 
repro-check: it accepted a repro whose posted comment still had placeholders, and an FS_ACTION=2 run that triggered after the mission had finished
plan-check: procedure.md doesn't say anything about gathering live evidence or what to do when the plan comment is missing 
pr-precheck: its scope and paths are hard-wired to Path Review (unit-3 plan path, main); description-matches-diff checks claims about the change but not factual claims in the test section (it passed while "item 4" was wrong)
