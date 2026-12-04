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

ryntey
---

## Posted upstream

**Claim comment**

[Link to the comment where you claimed the issue. Use the comment's own permalink, not the
issue page on its own. **Then paste the text of that comment underneath the link** — the
pasted text is what this field is graded on, so copy across what you actually posted.]

https://github.com/codepath/pathreview-ai301-fa26-howard/issues/75#issuecomment-6488926549

Hi! I'd like to take this issue for a class I'm in this semester.

My understanding of the gap: README.md tells contributors to put OPENROUTER_API_KEY in .env, but .env.example doesn't list that variable, and its LLM_PROVIDER comment only offers mock and openai, even though core/config.py defines both keys.

Next, I'll set up the repo from a fresh clone, following the README exactly, and record my environment (OS, Python version, commit). I'll compare what the README asks for against .env.example and core/config.py, and check which provider values and keys the app actually reads. I'll post a reproduction report here with the exact steps and what I see before I open a PR to make the two files agree.

I used Claude to help draft this comment; I reviewed and edited it, and I'll do and verify the reproduction myself.

**Reproduction comment**

[Link to the comment where you posted your reproduction. It must record the environment
(OS, relevant versions, code state), steps a stranger could follow, and what you observed.
**Then paste the text of that comment underneath the link** — the pasted text is what this
field is graded on, so copy across what you actually posted.]

https://github.com/codepath/pathreview-ai301-fa26-howard/issues/75#issuecomment-6845260501

From my reproduction (fresh clone at commit 99673c7, following the
README's Quick Start exactly; macOS 15.3.1, Python 3.11.1)

The README's setup block says:
# Configure environment (add your OPENROUTER_API_KEY to .env) then
cp .env.example .env. docs/SETUP.md repeats it:
# Edit .env and set your OPENROUTER_API_KEY (required for AI features).
grep -c OPENROUTER .env.example → 0. The file's LLM block is:
# LLM provider
# Options: "mock" (default, no API key needed), "openai"
LLM_PROVIDER=mock
OPENAI_API_KEY=sk-your-key-here
core/config.py defines both keys plus two OpenRouter settings:
openai_api_key, openrouter_api_key,
openrouter_base_url (default https://openrouter.ai/api/v1),
openrouter_model (default google/gemma-3-27b-it:free).
Real code path: with .env copied from .env.example, loading
core.config.Settings() prints:
llm_provider= 'mock'
openrouter_api_key= ''
openai_api_key= 'sk-your-key-here'
A contributor who follows the README has no OPENROUTER_API_KEY line to
fill in, and the template only offers the OpenAI key.
Expected: .env.example lists the key the README tells you to set, and its
LLM_PROVIDER comment matches the settings core/config.py defines.
Actual: it lists only OPENAI_API_KEY and only mock/openai.

Diagnosis
.env.example was not updated when OpenRouter settings were added to
core/config.py and the README/SETUP docs were pointed at
OPENROUTER_API_KEY. The README and SETUP.md already match the code;
.env.example is the file that is out of date.

Scope
One bounded change: bring .env.example's LLM block in line with
core/config.py.

In scope: .env.example only. Add OPENROUTER_API_KEY, add
OPENROUTER_BASE_URL and OPENROUTER_MODEL commented out with the
defaults from core/config.py, and update the LLM_PROVIDER comment so it
says which key goes with which provider. Keep OPENAI_API_KEY, because
config.py still defines it and ingestion/embeddings/provider.py says it
needs it.
Not in scope: any change to core/config.py; wiring llm_provider into
code; README or SETUP.md (they already say what the code expects); the
unrelated DATABASE_URL port difference (5433 in .env.example, 5432
default in config.py). I'll mention that one in the PR notes as a
separate possible issue, not fix it here.
Files / approach
.env.example, # LLM provider block, change to:
# LLM provider
# Options: "mock" (default, no API key needed), "openai", "openrouter"
# The README's Quick Start uses OpenRouter: set OPENROUTER_API_KEY for AI features.
LLM_PROVIDER=mock
OPENROUTER_API_KEY=sk-or-your-key-here
# OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
# OPENROUTER_MODEL=google/gemma-3-27b-it:free
OPENAI_API_KEY=sk-your-key-here
Branch fix/75-env-example-openrouter-key on my fork; commit as
docs: add OPENROUTER_API_KEY to .env.example (Conventional Commits, per
CONTRIBUTING.md).
Run make check && make test-unit before pushing (CONTRIBUTING.md's PR
step 1); open the PR in week 4 with the PR template filled in.
Test plan
Re-run my repro steps against the branch:

Step 2 again: grep -c OPENROUTER .env.example → before 0,
expected after 3 (one active key line, two commented settings).
Step 4 again (real code path): cp .env.example .env, then load
core.config.Settings(). Before: openrouter_api_key= ''.
Expected after: openrouter_api_key= 'sk-or-your-key-here', with
llm_provider= 'mock' unchanged so the default setup still needs no key.
Following the README's Quick Start word for word, the
OPENROUTER_API_KEY line it tells me to fill in now exists in .env.
make check && make test-unit pass. No test reads .env.example today,
so no test changes are expected.


## Eval iterations

Answer all four sections. Quote source text directly; paraphrase does not satisfy these
fields.

**Run history**

[The agreement score of each run you did, in order. A single run is a complete answer if
only one run occurred. **The last score in your list must match the agreement line in the
`eval-run.txt` you committed** — that file is the record of your final run.]

4a688f1
MacBook-Pro-98:ai301-unit2-starter laurynallotey$ cd /Users/laurynallotey/Documents/GitHub/pathreview-ai301-fa26-howard
MacBook-Pro-98:pathreview-ai301-fa26-howard laurynallotey$ git rev-parse --short HEAD
99673c7
MacBook-Pro-98:pathreview-ai301-fa26-howard laurynallotey$ claude "repro-check: grade my draft claim comment in claim.md and repro report in repro.md for issue https://github.com/codepath/pathreview-ai301-fa26-howard/issues/75"

Resume this session with:
claude --resume cda0e59a-a1fb-482d-aa28-c1f726f3a25d
MacBook-Pro-98:pathreview-ai301-fa26-howard laurynallotey$ cd /Users/laurynallotey/Documents/GitHub/ai301-unit2-starter/eval
MacBook-Pro-98:eval laurynallotey$ python3 run_eval.py --rubric ~/.claude/skills/repro-check/rubric.md --evidence ~/.claude/skills/repro-check/references/evidence-guide.md --save-run eval-run.txt
grading 20 package(s) with rubric.md + evidence-guide.md, model sonnet, 5 worker(s)...
  pkg-04: reject
  pkg-02: reject
  pkg-01: accept
  pkg-03: reject
  pkg-05: reject
  pkg-08: reject
  pkg-06: reject
  pkg-07: accept
  pkg-09: accept
  pkg-10: accept
  pkg-11: accept
  pkg-14: reject
  pkg-13: reject
  pkg-15: reject
  pkg-12: reject
  pkg-16: reject
  pkg-18: reject
  pkg-17: reject
  pkg-20: reject
  pkg-19: reject

item    gold    verdict  agree  note
pkg-01  accept  accept   yes    
pkg-02  reject  reject   yes    
pkg-03  accept  reject   NO     failed: ai-disclosure
pkg-04  reject  reject   yes    
pkg-05  accept  reject   NO     failed: steps-followable
pkg-06  reject  reject   yes    
pkg-07  accept  accept   yes    
pkg-08  reject  reject   yes    
pkg-09  accept  accept   yes    
pkg-10  accept  accept   yes    
pkg-11  accept  accept   yes    
pkg-12  accept  reject   NO     failed: steps-followable
pkg-13  reject  reject   yes    
pkg-14  reject  reject   yes    
pkg-15  reject  reject   yes    
pkg-16  reject  reject   yes    
pkg-17  reject  reject   yes    
pkg-18  reject  reject   yes    
pkg-19  reject  reject   yes    
pkg-20  reject  reject   yes    

categories: clear-accept 5/8  disclosure 1/1  no-evidence 4/4  unfollowable-comms 3/3  wrong-target 4/4
agreement: 17/20 scored items  (bar: 18/20: below the bar)
run written to eval-run.txt


MacBook-Pro-98:eval laurynallotey$ python3 run_eval.py --rubric ~/.claude/skills/repro-check/rubric.md --evidence ~/.claude/skills/repro-check/references/evidence-guide.md --only pkg-03,pkg-05,pkg-12
grading 3 package(s) with rubric.md + evidence-guide.md, model sonnet, 5 worker(s)...
  pkg-05: reject
  pkg-03: accept
  pkg-12: reject

item    gold    verdict  agree  note
pkg-03  accept  accept   yes    
pkg-05  accept  reject   NO     failed: steps-followable
pkg-12  accept  reject   NO     failed: steps-followable

categories: clear-accept 1/3
agreement: 1/3 scored items
partial run: the bar and the category floor are decided only by a full run. A loosened check can flip a package that agreed before; add a canary from each single-package category your change touches to --only before the confirming full run.
MacBook-Pro-98:eval laurynallotey$ python3 run_eval.py --rubric ~/.claude/skills/repro-check/rubric.md --evidence ~/.claude/skills/repro-check/references/evidence-guide.md
grading 20 package(s) with rubric.md + evidence-guide.md, model sonnet, 5 worker(s)...
  pkg-04: reject
  pkg-02: reject
  pkg-03: accept
  pkg-01: accept
  pkg-05: reject
  pkg-06: reject
  pkg-08: reject
  pkg-07: accept
  pkg-10: accept
  pkg-11: accept
  pkg-09: accept
  pkg-13: reject
  pkg-14: reject
  pkg-12: reject
  pkg-17: reject
  pkg-15: reject
  pkg-16: reject
  pkg-18: reject
  pkg-19: reject
  pkg-20: reject

item    gold    verdict  agree  note
pkg-01  accept  accept   yes    
pkg-02  reject  reject   yes    
pkg-03  accept  accept   yes    
pkg-04  reject  reject   yes    
pkg-05  accept  reject   NO     failed: steps-followable
pkg-06  reject  reject   yes    
pkg-07  accept  accept   yes    
pkg-08  reject  reject   yes    
pkg-09  accept  accept   yes    
pkg-10  accept  accept   yes    
pkg-11  accept  accept   yes    
pkg-12  accept  reject   NO     failed: steps-followable
pkg-13  reject  reject   yes    
pkg-14  reject  reject   yes    
pkg-15  reject  reject   yes    
pkg-16  reject  reject   yes    
pkg-17  reject  reject   yes    
pkg-18  reject  reject   yes    
pkg-19  reject  reject   yes    
pkg-20  reject  reject   yes    

categories: clear-accept 6/8  disclosure 1/1  no-evidence 4/4  unfollowable-comms 3/3  wrong-target 4/4
agreement: 18/20 scored items  (bar: 18/20: PASS)
MacBook-Pro-98:eval laurynallotey$ python3 run_eval.py --rubric ~/.claude/skills/repro-check/rubric.md --evidence ~/.claude/skills/repro-check/references/evidence-guide.md --save-run eval-run.txt
grading 20 package(s) with rubric.md + evidence-guide.md, model sonnet, 5 worker(s)...
  pkg-04: reject
  pkg-02: reject
  pkg-05: reject
  pkg-01: accept
  pkg-03: accept
  pkg-06: reject
  pkg-07: accept
  pkg-08: reject
  pkg-10: accept
  pkg-09: accept
  pkg-11: accept
  pkg-13: reject
  pkg-12: reject
  pkg-14: reject
  pkg-15: reject
  pkg-17: reject
  pkg-18: reject
  pkg-16: reject
  pkg-19: reject
  pkg-20: reject

item    gold    verdict  agree  note
pkg-01  accept  accept   yes    
pkg-02  reject  reject   yes    
pkg-03  accept  accept   yes    
pkg-04  reject  reject   yes    
pkg-05  accept  reject   NO     failed: steps-followable
pkg-06  reject  reject   yes    
pkg-07  accept  accept   yes    
pkg-08  reject  reject   yes    
pkg-09  accept  accept   yes    
pkg-10  accept  accept   yes    
pkg-11  accept  accept   yes    
pkg-12  accept  reject   NO     failed: steps-followable
pkg-13  reject  reject   yes    
pkg-14  reject  reject   yes    
pkg-15  reject  reject   yes    
pkg-16  reject  reject   yes    
pkg-17  reject  reject   yes    
pkg-18  reject  reject   yes    
pkg-19  reject  reject   yes    
pkg-20  reject  reject   yes    

categories: clear-accept 6/8  disclosure 1/1  no-evidence 4/4  unfollowable-comms 3/3  wrong-target 4/4
agreement: 18/20 scored items  (bar: 18/20: PASS)
run written to eval-run.txt
MacBook-Pro-98:eval laurynallotey$ 


**Package analysis**

[Pick one scored package (`pkg-01` through `pkg-20` — the four `calib-` packages are never
scored). Name it by id, say what your rubric decided and what the gold label said, and
explain why your rubric read it that way.]

pkg-12 (prettier/prettier#19795, range formatting appends a stray token). My rubric decided reject, and the gold label is accept. This is one of my two disagreements in the final run (pkg-12 accept reject NO failed: steps-followable).

The rubric failed it on steps-followable. The report's only step is "ran the issue's script verbatim in an empty directory: $ node repro.mjs", and it describes repro.mjs as "containing the issue's two prettier.format calls" instead of printing the file. My pass condition says to "fail when any step depends on what the reader cannot access", and my verdict rule says "Anything that comes across unclear counts as a full fail as it is not a certain pass." The grader read the unshown script as something the reader can't access and, being unsure, counted it as a fail. Gold reads it differently: the issue states both inputs, the exact rangeStart/rangeEnd values and parser: "babel", and the report shows both outputs plus the re-parse error. So a stranger can rebuild repro.mjs from public text, and the reproduction (}); becoming };);, }; becoming };; on 3.9.6) is the issue's exact behaviour. My rubric checked whether the steps were written out in full, but it actually should have checked whether a stranger could re-run them in actuality.

**Check rationale**

[Quote one check from the `rubric.md` you uploaded to `tools/repro-check/`, exactly as it reads now.
Then say why it reads that way — what you revised to get there, or what you rejected in
favour of it.]

steps-followable: Evidence: "The repro report's reproduction steps, read against the issue context and the repo-facts block for prerequisites, setup, commands, inputs, and expected starting state." Pass condition: "Pass when a stranger with public access could run steps as written, from the starting state to the final command, fail when any step depends on what the reader cannot access." Weight: required.

I judged the outcome rather than the structure in order to avoid disagreement from graders. "A stranger with public access", specifically, is there so the unfollowable-comms packages fail: steps that leave out a driver, or a config or a private file that can't be re-run without the same access as the original poster. I named the issue context and repo-facts block as evidence so that a step could count as followable when the missing detail is public in the issue.

**Trade-offs**

[Every check gives something up. Any one of these is a complete answer: a package whose
result it changes, a canary you re-ran with `--only`, a case you accept it will miss, or a
stated reason nothing changed elsewhere. "Nothing changed, and here is how I know" earns
the point in full when the reason follows.]

steps-followable, combined with my verdict rule that an unclear counts as a fail, changes the result of two clear-accept packages: pkg-05 and pkg-12 both came back reject with failed: steps-followable, which is why clear-accept scored 6/8. In pkg-05 the report describes env.yml ("a valid dependencies: list plus a category: section) but doesn't print it. In pkg-12, it describes repro.mjs without printing it. In both cases the grader treated a described file that wasn't actually shown as inaccessible.

The check exists for the packages that are genuinely unfollowable, and unfollowable-comms scored 3/3. For example, pkg-06 has steps that omit the driver on a Windows-specific issue. Loosening it to "the reader could probably reconstruct the file" would risk letting those through, and a false accept means a bad package would be posted. A false reject only means a good one is held for one more edit. The final run still met the bar at 18/20.

---

Related paths: `eval-run.txt` in this directory; your skill's files in
`tools/repro-check/`.
