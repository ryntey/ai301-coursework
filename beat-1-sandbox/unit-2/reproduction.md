# Unit 2 — Claim and Reproduce

Path: `beat-1-sandbox/unit-2/reproduction.md`

Record of your claim and reproduction on the issue you chose in Unit 1, and of the
evaluation runs that produced `eval-run.txt`. This file is graded at the path above; a copy
kept anywhere else in the repository is not read.

Complete every labelled field below. Each is graded on its own; content placed under the wrong
label is not graded.

---

## Your identity upstream

**GitHub username**

[Your GitHub username, exactly as it appears on your profile — no `@`, no profile URL. Your
comments upstream are identified by this name.]

---

## Posted upstream

**Claim comment**

[Link to the comment where you claimed the issue. Use the comment's own permalink, not the
issue page on its own. **Then paste the text of that comment underneath the link** — the
pasted text is what this field is graded on, so copy across what you actually posted.]

**Reproduction comment**

[Link to the comment where you posted your reproduction. It must record the environment
(OS, relevant versions, code state), steps a stranger could follow, and what you observed.
**Then paste the text of that comment underneath the link** — the pasted text is what this
field is graded on, so copy across what you actually posted.]

## Eval iterations

Answer all four sections. Quote source text directly; paraphrase does not satisfy these
fields.

**Run history**

[The agreement score of each run you did, in order. A single run is a complete answer if
only one run occurred. **The last score in your list must match the agreement line in the
`eval-run.txt` you committed** — that file is the record of your final run.]

**Package analysis**

`pkg-12` (prettier/prettier#19795, range formatting appends a stray token). My rubric
decided **reject**; the gold label is **accept**. This is one of my two disagreements in the
final run (`pkg-12  accept  reject   NO     failed: steps-followable`).

The rubric failed it on `steps-followable`. The report's only step is "ran the issue's script
verbatim in an empty directory: `$ node repro.mjs`", and it describes `repro.mjs` as
"containing the issue's two `prettier.format` calls" instead of printing the file. My pass
condition says to "fail when any step depends on what the reader cannot access", and my
verdict rule says "Anything that comes across unclear counts as a full fail as it is not a
certain pass." The grader read the unshown script as something the reader can't access and,
being unsure, counted it as a fail. Gold reads it differently: the issue states both inputs,
the exact `rangeStart`/`rangeEnd` values and `parser: "babel"`, and the report shows both
outputs plus the re-parse error. So a stranger can rebuild `repro.mjs` from public text, and
the reproduction (`});` becoming `};);`, `};` becoming `};;` on 3.9.6) is the issue's exact
behaviour. My rubric checked whether the steps were written out in full, when it should have
checked whether a stranger could actually re-run them.

**Check rationale**

> **steps-followable**: Evidence: "The repro report's reproduction steps, read against the
> issue context and the repo-facts block for prerequisites, setup, commands, inputs, and
> expected starting state." Pass condition: "Pass when a stranger with public access could run
> steps as written, from the starting state to the final command, fail when any step depends
> on what the reader cannot access." Weight: required.

It reads this way because the starter rubric warned that structure-shaped checks make graders
disagree, so I judged the outcome (can a stranger re-run it?) and not the shape (how many
steps, whether a template was used). "A stranger with public access" is there so the
unfollowable-comms packages fail: steps that leave out a driver, a config or a private file
can't be re-run by someone outside the reporter's machine. I named the issue context and
repo-facts block as evidence so a step could count as followable when the missing detail is
public in the issue.

[CONFIRM / EDIT: say what you actually revised to get here, e.g. an earlier wording you
rejected such as "steps are complete" or "lists every command", and why you dropped it. Only
you know your earlier drafts. The repo has one commit of this file.]

**Trade-offs**

`steps-followable`, combined with my verdict rule that unclear counts as a fail, changes the
result of two clear-accept packages: `pkg-05` and `pkg-12` both came back reject with
`failed: steps-followable`, which is why clear-accept scored 6/8. In `pkg-05` the report
describes `env.yml` ("a valid `dependencies:` list plus a `category:` section") without
printing it. In `pkg-12` it describes `repro.mjs` without printing it. In both cases the
grader treated a described-but-not-shown file as inaccessible.

I accept that cost. The check exists for the packages that really are unfollowable, and
unfollowable-comms scored 3/3. `pkg-06`, for example, has steps that omit the driver on a
Windows-specific issue. Loosening it to "the reader could probably reconstruct the file"
would risk letting those through, and a false accept means a bad package gets posted. A
false reject only means a good one is held for one more edit. The final run still met the
bar at 18/20.

---

Related paths: `eval-run.txt` in this directory; your skill's files in
`tools/repro-check/`.
