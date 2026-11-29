# Contribution: Rover : Forward to waypoint # when failsafe triggered(opens in new tab)

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Lauryn Allotey
**GitHub Username:** ryntey
**Issue:** [ArduPilot/ardupilot#8503](https://github.com/ArduPilot/ardupilot/issues/8503)
**Pull Request:** https://github.com/ArduPilot/ardupilot/pull/35432#issue-6673157407

One repository, built across units 9 to 12, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 9: Turned my issue selector into a scout with specifically Python search queries and ranking filters based on recent activity within the comments of the repo**

I installed the issue-scout skill, expanded my fit profile to name Python, small bug/docs/test work, and beginner-friendly projects, and wrote three gh search issues queries plus ranking filters that drop assigned or stale issues and sort by fewest comments. My first scan graded five issues; I checked them against the live pages and they mostly held up. Running it with Claude suggested a few changes to clear up confusing parts, which I reviewed, approved, and logged in scan-notes.md. What fell short: it surfaced ArduPilot#8503, whose fix is mostly C++ (only the autotest is Python), so the language filter in my profile didn't hold on the issue I picked.

Unit 10: repro-check → repro-check-wild, scoped to ArduPilot

The original repro-check is scoped to the course's Path Review repo, so I made a repro-check-wild copy with Repo: ArduPilot/ardupilot and the ArduPilot house rules, leaving the original unchanged. I didn't add anything else to the tool. It accepted my v2 SITL reproduction on master dc9c4e2 and flagged that the failsafe was logged as "Radio Failsafe" rather than "GCS Failsafe". What it missed: my posted repro comment still had  placeholders, which plan-check caught a unit later.
I used repro-check as it was on my computer. to check my reproduction on my computer. 

Unit 11: plan-check → plan-check-wild; first run rejected, second accepted

Running the original plan-check on #8503 was refused because its scope still names the Path Review repo, so I made plan-check-wild. Its first run rejected my package: there was no plan comment yet, so comms-policy-compliant failed on the missing AI disclosure, and it flagged the placeholders in my repro comment and a plan.md that read like instructions. I rewrote plan.md, wrote and posted the plan comment with a disclosure line, and it accepted. It also reported a gap in its own procedure.md: it is written for eval bundles and says nothing about gathering live evidence or a missing comment. I kept that plan-check tool as it was originally. 

Unit 12: pr-precheck → pr-precheck-wild; accepted with fixes

Before the check, getting the branch ready turned up real problems: the new autotest was defined but never registered (autotest said "Failed to find tests"), Rover.h had a tab-indented line, and flake8 failed with E303 too many blank lines. I fixed all three, rebased onto master 5b556d3, and the autotest passed. pr-precheck ran on 2026-11-29 (in a Claude Code session on a different account, because my VS Code account was out of credits): every required check passed, but it flagged factual errors in my PR description (DO_LAND_START "item 4" instead of 5, "GCS failsafe" where the logs say Radio Failsafe), a stale local plan.md, and two repo checks my plan promised but I hadn't run.


---

## Why I Chose This Issue

I chose this issue based on what my issue-scout deemed appropriate. I specifically curated my issue-scout on my scope of being a senior computer science major and needing to be eased into things as I had taken a year off, looking specifically for a Python issue as it is my strongest language. The scout surfaced #8503 (labelled good first issue at the time, unassigned, no linked PR). The fix turned out to be mostly C++ (Rover firmware), with Python only in the autotest, and ArduPilot builds slowly on a Mac. That's where the scout's verdict and my profile didn't line up. On 2026-11-25, after my claim, a maintainer removed the good first issue label, and I haven't gotten a response on anything. I think I may have ultimately trusted it a bit too much, as it wasn't completely aligned with all I wanted. The issue ended up being dead without much activity aide from the label removal, and I experienced more friction than I initially expected.

https://github.com/ArduPilot/ardupilot/issues/8503#issuecomment-7168305085 

**Toolkit

Tool: issue-scout (my search strategy and rubric), run against GitHub with three gh search issues queries and my ranking filters
What it produced: a scan grading five issues; #8503 came out as a fit (open, unassigned, good first issue, no linked PR)
Difficulties: it matched on labels and activity but didn't check what language the fix would be in; #8503's change is C++ firmware, not Python
What changed: As the initial assignment required, I updated the tool to search over a wider scope, as opposed to choosing a few and seeing if it was suitable by running the tool against it. 
---

## Understanding the Issue

Problem Description

When a failsafe triggers (for example, the ground station link is lost), Rover can only Hold, RTL, SmartRTL, Loiter, or Terminate. There is no option to carry on with the mission from a chosen point, such as a planned return path.

Expected Behavior

The issue asks for a failsafe option that sends the rover to a chosen point in its mission instead of only RTL or Hold. IamPete1 pointed out that Copter and Plane already do this with a DO_LAND_START marker in the mission.

Current Behavior

On master (dc9c4e2), the FS_ACTION values are 0:Nothing, 1:RTL, 2:Hold, 3:SmartRTL or RTL, 4:SmartRTL or Hold, 5:Terminate, 6:Loiter or Hold. None of them continues the mission. In my SITL run, a failsafe while the rover was heading to WP 4 with FS_ACTION=1 switched AUTO → RTL and the rover never reached the DO_LAND_START item.

Affected Components

Rover/Rover.h: the FailsafeAction enum
Rover/failsafe.cpp: Rover::failsafe_trigger() (radio/GCS failsafe) and Rover::handle_battery_failsafe()
Rover/fence.cpp: Rover::fence_check(), which also switches on FailsafeAction
Rover/mode.h, Rover/mode_auto.cpp: ModeAuto
Rover/Parameters.cpp: the FS_ACTION parameter docs
libraries/AP_Mission: AP_Mission::jump_to_landing_sequence(), already used by Copter and Plane
Toolkit

Tool: Claude Code, used to read the issue thread and walk the Rover failsafe code with me
What it produced: the list of components above and the pointer to AP_Mission::jump_to_landing_sequence()
Difficulties: ✍️ e.g. ArduPilot is a very large codebase and it was hard to tell what mattered at first
What changed: ✍️

---

## Reproduction Process

**Environment Setup**

Environment
ProductName: macOS
ProductVersion: 15.3.1
BuildVersion: 24D70
arm64
Python 3.10.18, MAVProxy 1.8.75
ArduPilot master at dc9c4e2 Sat Nov 21 09:03:57 2026 +1100, Rover SITL

I felt that the tool ran somewhat awkwardly on my computer. I had trouble deciphering what everything I was looking at meant on my own, and the project felt much bigger than me at first, so I used Claude to help me figure out all that was being said so that I could move forward. 


**Steps to Reproduce**

1. sim_vehicle.py -v Rover --console --map -w
2. At the MAVProxy prompt:
wp load rover-8503.txt (items 1–4 outbound waypoints, item 5 DO_LAND_START, items 6–7 return path)
param set FS_GCS_ENABLE 1
param set FS_TIMEOUT 5
param set FS_ACTION 1 (then repeat with 2)
arm throttle
mode auto
3. While the rover is mid-mission, set heartbeat 0 to stop GCS heartbeats; wait ~10 s, then set heartbeat 1.
4. Switch back to mode auto before the next run; the failsafe does not act while already in HOLD unless FS_OPTIONS bit 0 is set.

Observed
FS_ACTION=1: failsafe while heading to WP 4 (Mission: 4 WP), mode changed AUTO → RTL and the rover drove back towards home. Item 5 (DO_LAND_START) was never reached.
FS_ACTION=2: mode changed AUTO → HOLD, but in this run the failsafe triggered after Mission Complete, so it does not show the rover leaving the mission.
Both failsafes were logged as Radio Failsafe: stopping MAVProxy's heartbeats tripped the radio failsafe first.
The FS_ACTION values on this commit are 0:Nothing,1:RTL,2:Hold,3:SmartRTL or RTL,4:SmartRTL or Hold,5:Terminate,6:Loiter or Hold (Rover/Parameters.cpp). None of them continues to a mission item.


**Reproduction Evidence**

Commit showing reproduction: reproduced on unmodified ArduPilot master dc9c4e2; no repro commit of my own, since the reproduction is a SITL run, not a code change.
Repro comment: https://github.com/ArduPilot/ardupilot/issues/8503#issuecomment-7168370186
Screenshots/logs: repro-before.BIN (SITL log), key lines:

MSG Mission: 4 WP
MSG Radio Failsafe
MODE Mode : 11   (RTL)

My findings: ✍️ your words. Facts: no FS_ACTION value continues the mission; Skipping invalid cmd #189 already appears on master when a Rover mission reaches a DO_LAND_START item; your FS_ACTION=2 run triggered too late to count, so the FS_ACTION=1 run is your before case.

Toolkit
Tool: repro-check-wild (my repro-check copy, scoped to ArduPilot/ardupilot)
What it produced: an accept on my v2 reproduction, with a note that the failsafe was logged as "Radio Failsafe" rather than "GCS Failsafe"
Difficulties: it didn't catch the unfilled <paste lines> placeholders in my posted repro comment, or that my FS_ACTION=2 run triggered after the mission had finished
What changed: made the -wild copy instead of editing the original; ✍️ what you'd add (e.g. a rule that every quoted log line must be filled in, and the trigger must happen mid-mission)
---

## Solution Approach

**Analysis**

- `Rover/Rover.h`: `enum class FailsafeAction` only has None, RTL,
  Hold, SmartRTL, SmartRTL_Hold, Terminate and Loiter_Hold. None of them
  continues the mission from a chosen point.
- `Rover/failsafe.cpp`: `Rover::failsafe_trigger()` (RC/GCS failsafe) and
  `Rover::handle_battery_failsafe()` switch on that enum, and so does
  `Rover::fence_check()` in `Rover/fence.cpp`.
- `Rover/mode_auto.cpp`: `ModeAuto::start_command()` and
  `verify_command()` have no case for `MAV_CMD_DO_LAND_START`, so a mission
  holding one prints "Skipping invalid cmd".
- The building blocks already exist in shared code:
  `AP_Mission::jump_to_landing_sequence(loc)` (in
  `libraries/AP_Mission/AP_Mission.cpp`) finds the nearest
  `DO_LAND_START` and makes it the current item. Copter and Plane already
  use it from their failsafes.

**Proposed Solution**

dd failsafe action `7: Auto DO_LAND_START or RTL` to Rover. On failsafe,
jump to the nearest `DO_LAND_START` in the mission and continue in Auto.
If the mission has none, fall back to RTL, then Hold. The user marks the
waypoint the issue asks for with `DO_LAND_START` in the mission, which is
what IamPete1 suggested on the issue. This matches Copter's
`FS_ACTION=6` and Plane's `DO_LAND_START` handling.

Attempt #1, Adjusted

Deliberately NOT changed:
- no new parameter holding a waypoint number (the mission marker does
  this job and can't go stale when the mission is edited);
- no new flight mode and no "Auto RTL" pseudo-mode like Copter has;
- no handling of the `MAV_CMD_DO_LAND_START` command sent from a ground
  station, which would be a separate follow-up;
- no change to `Loiter_Hold` being missing from the battery failsafe
  priority list (an existing gap, out of scope).

Attempt #2, Actual

Deliberately NOT changed:
no new parameter holding a waypoint number (the mission marker does this job and can't go stale when the mission is edited);
no new flight mode and no "Auto RTL" mode like Copter has;
no rally points (rmackay9: the rally point code doesn't handle this) and no DO_RETURN_PATH_START;
no jump for battery or fence failsafes: value 7 behaves like RTL there;
no DO_LAND_START no-op case in mode_auto.cpp;
no Copter or Plane changes.


**Implementation Plan**

Attempt #1, Scrapped
1. `Rover/Rover.h`: add `Auto_DoLandStart_RTL = 7` to `FailsafeAction`
   and to `_failsafe_priorities` (after RTL, the same place as Copter).
2. `Rover/mode.h`, `Rover/mode_auto.cpp`: add
   `ModeAuto::jump_to_landing_sequence(ModeReason)` (jump, then switch to
   Auto) and accept `DO_LAND_START` as a no-op marker command.
3. `Rover/failsafe.cpp`, `Rover/fence.cpp`: handle the new action in all
   three switches: try the jump, else RTL, else Hold.
4. Parameter docs: `FS_ACTION` (`Rover/Parameters.cpp`), `BATT_FS_LOW_ACT`
   and `BATT_FS_CRT_ACT` (`AP_BattMonitor_Params.cpp`), `FENCE_ACTION`
   (`AC_Fence.cpp`).
5. `Tools/autotest/rover.py`: the `FailsafeDoLandStart` test.
   
Deviations recorded during the build:
- `Rover/Rover.cpp` also had to change: it defines
  `_failsafe_priorities[7]` with a hard-coded size, so adding an entry was
  a compile error ("conflicting declaration"). Changed it to `[8]`.
- First version of the jump set `mission.set_force_resume(true)` only when
  the mission "was not running". The new third subtest (failsafe from
  Manual with `MIS_RESTART=1`) failed: the rover jumped to item 4 and then
  went back to WP1. Cause: `AP_Mission::jump_to_landing_sequence()` itself
  calls `resume()`, so the mission is always running by the time of the
  check, and entering Auto then restarted the mission from the beginning.
  Fixed by setting the flag whenever Auto is about to start the mission
  (not in Auto yet, or Auto still waiting to start).

Attempt #2 Implementation Plan, Actual

Rover/Rover.h: add Auto_DO_LAND_START_RTL = 7 to FailsafeAction.
Rover/mode.h, Rover/mode_auto.cpp: add ModeAuto::jump_to_landing_sequence(ModeReason). It calls mission.jump_to_landing_sequence(rover.current_loc); if there is no DO_LAND_START it warns "No DO_LAND_START in mission" and returns false, otherwise it switches to AUTO.
Rover/failsafe.cpp, failsafe_trigger(): new case: try the jump, else RTL, else Hold.
Rover/failsafe.cpp (handle_battery_failsafe()) and Rover/fence.cpp: the compiler requires a case for every enum value; for these, 7 behaves like RTL, then Hold.
Rover/Parameters.cpp: add 7:Auto DO_LAND_START or RTL to the FS_ACTION @Values.
Tools/autotest/rover.py: new FailsafeDoLandStart test with two subtests (jump stays in AUTO; no DO_LAND_START falls back to RTL), registered in tests().
Two commits, one subsystem each: Rover: add Auto DO_LAND_START or RTL failsafe action and autotest: add Rover DO_LAND_START failsafe test, on fix/8503-rover-fs-do-land-start, rebased onto master 5b556d3.

Deviations recorded during the build:

Failsafe case written out in full, not with FALLTHROUGH. In failsafe_trigger() the SmartRTL case already falls through into RTL, so slotting the new case into that chain would have made SmartRTL fall into the jump. The new case calls the jump, then RTL, then Hold explicitly.
Battery and fence: value 7 behaves like RTL. The plan left this open; I chose RTL then Hold for both, since battery support would also need BATT_FS action values and _failsafe_priorities.
No DO_LAND_START no-op. The plan made it conditional on SITL. SITL prints Skipping invalid cmd #189 at the DO_LAND_START item but the mission continues, and the same warning appears on master. I left it out to keep the change bounded and say so in the PR.
Before evidence is the FS_ACTION=1 run. The plan named FS_ACTION=2 after WP2, but that run's failsafe triggered after Mission Complete.
Manual runs logged "Radio Failsafe". Stopping MAVProxy heartbeats tripped the radio failsafe first, in both before and after runs. The autotest covers the GCS failsafe on its own (FS_THR_ENABLE 0).
Build errors along the way: a missing ; after break in fence.cpp when pasting the new case; the autotest function was defined but not registered in tests(); a tab-indented enum line in Rover.h; flake8 E303 from an extra blank line. All fixed before the PR.
Rebased onto master 5b556d3 before opening the PR.
Toolkit

Tool: plan-check-wild (my plan-check copy, scoped to ArduPilot/ardupilot)
What it produced: a reject on the first run (comms-policy-compliant failed: no plan comment, so no AI disclosure; also flagged placeholders in my repro comment and a plan.md that read like instructions), then an accept after I rewrote plan.md and wrote the plan comment
Difficulties: the original plan-check refused the issue because of its Path Review scope; its procedure.md is written for eval bundles and doesn't say how to gather live evidence or what to do when the plan comment is missing
What changed: made the -wild copy; ✍️ what you changed or would change in procedure.md

---

## Testing Strategy

Attempt #1, Scrapped:

   ```
   AP: Mission: 4 LandStart
   AP: Mission: 5 WP
   AP: Landing sequence start
   AP: Reached waypoint #5
   ```
   (`logs/after-fix-excerpt.log`)
2. **Three behaviours, each asserted:** (a) in Auto, the failsafe jumps to
   WP5 and stays in AUTO; (b) from Manual with `MIS_RESTART=1`, the rover
   switches to AUTO and starts at WP5, not WP1; (c) with no
   `DO_LAND_START`, it prints `Unable to start landing sequence` and
   switches to RTL.
3. **Regression, the repo's own autotests:** ThrottleFailsafe,
   GCSFailsafe, DriveMission, Rally, SmartRTL, PolyFence and
   MAV_CMD_DO_FENCE_ENABLE all PASSED alongside the new test (8/8,
   `logs/regression-summary.log`). These cover the failsafe, mission and
   fence code paths the change touches.
4. **Repo checks:** `./waf rover` builds clean (no warnings);
   `flake8 Tools/autotest/rover.py` reports nothing;
   `param_parse.py --vehicle Rover` accepts the new `@Values`;
   `Tools/scripts/check_branch_conventions.py` reports "All checks passed".
5. **Not done:** no hardware test, and no full `test.Rover` suite run
   (only the related tests). ArduPilot's CI on the fork/PR runs the full
   suite.

Testing Strategy for Attempt #2 ACTUAL, rperesented in PR

Before/after re-run of my repro (SITL, same mission, failsafe by stopping MAVProxy heartbeats, logged as Radio Failsafe):
Before (master, FS_ACTION=1, failsafe while heading to WP 4): AUTO → RTL; the rover left the mission before item 5.
After (branch, FS_ACTION=7, failsafe while heading to WP 2): stayed in AUTO, jumped to item 5, skipping WP 3–4, and finished the mission:

AP: Mission: 2 WP
AP: Radio Failsafe
AP: Mission: 5 LandStart
AP: Mission: 6 WP
AP: Landing sequence start
AP: Mission Complete

Fallback (branch, FS_ACTION=7, mission without item 5):

AP: Radio Failsafe
AP: Unable to start landing sequence
AP: No DO_LAND_START in mission
Mode RTL

Unchanged behaviour (branch): FS_ACTION=2 at WP 2 → HOLD; FS_ACTION=1 at WP 4 → RTL.
Autotest: Tools/autotest/autotest.py build.Rover test.Rover.FailsafeDoLandStart test.Rover.GCSFailsafe test.Rover.ThrottleFailsafe, all four steps PASSED (2026-11-28). Both subtests of the new test ran ("DO_LAND_START present: stay in AUTO and jump", "No DO_LAND_START: fall back to RTL").
Repo checks: flake8 Tools/autotest/rover.py, no errors. ✍️ add check_branch_conventions.py and astyle results here once you run them, or say why not.
Not tested: a failsafe that starts in a mode other than AUTO (e.g. MANUAL) and has to enter AUTO; no hardware test; no full test.Rover suite run (CI runs it).
Toolkit

Tool: ArduPilot's own autotest and flake8, plus SITL with MAVProxy; Claude Code helped me read the logs with mavlogdump.py
What it produced: four PASSED steps; before/after/fallback log lines above
Difficulties: my first "after" run triggered the failsafe after the rover had already passed item 5, so it proved nothing and I re-ran it; the new test showed "Failed to find tests" until I registered it; my disk filled up mid-testing
What changed: re-ran the after case triggering right after WP 2; registered the test; ✍️

---

## Implementation Notes

Issue-Scout: 11/19/2026

**2026-11-19: First attempt, reproduce, build, fix (Claude Code session)**

- Cloned ArduPilot master (`5cdd616`). Confirmed the issue is still open,
  unassigned, labelled `good first issue`, with no linked PRs, and that no
  open PR covers it. The closest, #35171, changes Copter/Plane fence
  actions only.
- Read `AGENTS.md`, ArduPilot's rules for AI-assisted contributions:
  disclose AI use in the PR, the human submitter must understand and
  defend every line, one subsystem per commit.
- Got SITL building (empy and lwip problems, see Environment Setup).
- Wrote the autotest first; it failed on master (reproduction).
- Implemented action 7. The first build failed on the hard-coded
  `_failsafe_priorities[7]` size in `Rover.cpp`.
- Added a third subtest for the non-Auto path, which caught the
  force-resume bug; fixed it (see Deviations).
- 8/8 related autotests pass. Committed as four subsystem commits on
  branch `rover-fs-do-land-start`. Saved them as patches in
  `beat-2-contribution/ardupilot-8503/patches/` because no
  `ryntey/ardupilot` fork exists yet to push to.
- Next: fork, `git am` the patches, push, check CI in the fork's Actions
  tab, review the diff line by line, post the claim comment, open the PR.
Cloned ArduPilot master (5cdd616). Confirmed the issue was still open, unassigned, labelled good first issue, with no linked PRs, and that no open PR covered it. The closest, #35171, changes Copter/Plane fence actions only.
Read AGENTS.md, ArduPilot's rules for AI-assisted contributions: disclose AI use in the PR, the human submitter must understand and defend every line, one subsystem per commit.
Claude got SITL building, wrote and ran an autotest, implemented a version of action 7, and saved four commits as patches.
I asked Claude for help with the steps, and I understood and thought it had gone well and was able to give a presentation I felt confident in, but I realized when I went to create this document, it kind of took over and ran without me seeing the intricacies I needed to answer these questions. I had no idea how to move forward at first, but I eventually settled on needing to start over. 


2026-11-25: claim, reproduction, plan, and build on my own computer

Posted my claim comment and my reproduction (master dc9c4e2, Rover SITL on macOS).
repro-check-wild accepted my v2 reproduction; plan-check-wild first rejected my package (no plan comment), then accepted after I wrote and posted the plan comment.
Built the change step by step. The first build failed in fence.cpp: a missing ; after break. My disk filled up while saving logs, and I had to clear caches before continuing.
✍️ anything else from that day

2026-11-28: making the branch ready

The autotest said "Failed to find tests": the test function was in rover.py but not registered in tests(). Fixed, along with a tab-indented line in Rover.h and a flake8 E303 error.
Rebased onto master 5b556d3; autotest: all four steps PASSED.
Re-ran the SITL after case (my first after run had triggered too late to prove anything) and the fallback case.
Decided not to add the DO_LAND_START no-op (see Deviations).
2026-11-28: pr-precheck

pr-precheck accepted with fixes to the PR description: item 4 → item 5, "GCS failsafe" → "Radio Failsafe" as logged, the stale local plan.md, two promised repo checks, and the untested from-MANUAL case.
✍️ what you fixed, then the push and PR
Toolkit

Tool: Claude Code (in the terminal and the claude.ai app), git, SITL
What it produced: the step-by-step build, the fixes above, and help reading build errors and logs
Difficulties: my first attempt let Claude run ahead of my understanding; mid-way, my VS Code Claude account ran out of credits
What changed: I started over and ran every step myself, asking Claude to explain each edit; ✍️

---

## Pull Request

**PR Link:** (https://github.com/ArduPilot/ardupilot/pull/35432#issue-6673157407)
PR Description: "Rover: add FS_ACTION option to continue mission from DO_LAND_START", following ArduPilot's PR template (Summary / Classification & Testing / Description). It adds FS_ACTION value 7, which jumps to the mission's DO_LAND_START item on a radio/GCS failsafe and falls back to RTL, then Hold; gives before/after/fallback SITL evidence and the autotest results; notes the pre-existing Skipping invalid cmd #189 warning and the untested from-MANUAL case; and discloses AI assistance as ArduPilot's AGENTS.md requires. Fixes #8503.

Maintainer Feedback:

2026-11-25: No reply to my claim or plan comments yet. rmackay9 removed the good first issue label from the issue the same day, which is maybe not a positive sign, but I went ahead with the fix. 
[date]: N/A, None Yet
Status: Awaitiing Review 

Toolkit

Tool: pr-precheck-wild (my pr-precheck copy, scoped to ArduPilot/ardupilot, diffing against master)
What it produced: accept, with every required check passing; fixes flagged: DO_LAND_START "item 4" → 5, "GCS failsafe" vs the logged "Radio Failsafe", stale local plan.md, two promised repo checks, the untested from-MANUAL case, and an unfinished sentence in my AI disclosure
Difficulties: the original pr-precheck is scoped to Path Review and reads the unit 3 plan path and main; my VS Code Claude account was out of credits, so it ran in a separate Claude Code session
What changed: ✍️ the fixes you made to the description and plan.md

---

## Learnings and Reflections

**Technical Skills Gained**

I was completely unfamiliar with the idea of open-source contributions prior to this class, let alone the process. I also had never created a tool made for search that I didn't manually plug a database or file into. With this particular repo, I specifically dipped my toes into building and running this repo's SITL, reading .BIN logs with mavlogdump.py, git rebasing, C++ enum/switch handling, writing autotests, and more. This semester and class have expanded my understanding of the process and I feel 10x more capable than I did when starting, even if not 100%.

**Challenges Overcome**

ArduPilot builds on Linux, and is pretty slow to set up on Mac. I also ran out of storage space on my computer right in the middle of testing. I had to stop, delete miscellaneous items, and then continue. That was really frustrating as I was already having some difficulty with the project. I also ran out of Claude credits mid testing, so I had to switch gears and continue on a separate account to check my pull request against my tool. My first attempt at the fix did not leave me very involved with the process, so I redid it. Due to that, many of the fields I filled out have an Attempt #1 and an Attempt #2, #2 being my actual final results. I included Attempt #1 to create a complete Contribution Story. 

**What I'd Do Differently Next Time**

For the specific issue, I may have went in a different direction. I was glad to challenge myself, but I think was far enough away for what my intention was that I believe I should've second guessed issue scout a bit more before going full steam ahead. In a general sense, I would prioritize reaching out for help and starting earlier. I got really caught up in my lack of understanding in the first few weeks and found it difficult to get back on m feet from there. During the middle of the semester, I spoke to my professor to open a line of communication about where I was struggling and figure out a path forward and I think that's where things started shifting for the better for me. I'd also use Claude to help me break down the steps from assignment one. Those two things reframed the grip I had on the material, especially with the very tools I ended up using for this contribution, and I would implement them sooner. 

---

## Resources Used

[What actually helped, not a reading list. List things this story
already shows you using: the doc you followed to set the environment
up, the thread that explained the bug, the person who answered you.
One real entry beats ten plausible ones.]

- The related open PR that deals with a similar base issue (https://github.com/ArduPilot/ardupilot/pull/35171), being that when something goes wrong/a failsafe is triggered, the mission is supposed to be resume from a particular marker as opposed to returning home. It's not the same exact thing, but it help provide context into what my specific issue was and why it was a problem in the first place.
- [ArduPilot/ardupilot#8503](https://github.com/ArduPilot/ardupilot/issues/8503):
  IamPete1's comment pointing at `DO_LAND_START` set the design.
- `AGENTS.md` in the ArduPilot repo: commit and PR rules for AI-assisted work.
- [Building ArduPilot / SITL](https://ardupilot.org/dev/docs/building-setup-linux.html)
  and the build section of `AGENTS.md` (`./waf configure --board sitl`).
- Existing code used as the model: `ArduCopter/mode_auto.cpp`
  (`jump_to_landing_sequence_auto_RTL`, `enter_auto_rtl`) and
  `ArduPlane/GCS_MAVLink_Plane.cpp` (the `set_force_resume` pattern).
