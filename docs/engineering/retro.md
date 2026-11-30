## What it does

`retro` looks back over a coding [session](https://www.aihero.dev/ai-coding-dictionary/session) and suggests improvements to the agent's **[environment](https://www.aihero.dev/ai-coding-dictionary/environment)**, so the next run goes better. It uses the current context to understand the work and reads original records when a conclusion needs more evidence. Reliable coverage and no unresolved factual question can mean zero history reads; unknown coverage stays unknown.

Take the bug the agent shipped, the file it needed twenty [tool calls](https://www.aihero.dev/ai-coding-dictionary/tool-call) to find, or the rule the reviewer missed. `retro` asks what in the repo let them happen, and proposes the check, pointer, or standard that prevents them next time. The report, its candidates and any later implementation have separate completion states. A retrospective proposes changes; it does not apply them automatically.

## When to reach for it

You invoke this by typing `/retro`, and the agent won't reach for it on its own.

Reach for it at the end of a session that was harder than it should have been. For example, the agent searched too long for something, made a mistake a tool could have caught, or needed information it could not get. A smooth session has little to teach, and the findings come from the difficult ones. If you want a verdict on the code the session produced, use [code-review](https://aihero.dev/skills-code-review) instead.

## Where the findings land

Each candidate belongs to one category, and the category decides where the fix goes:

| What went wrong in the session | Fix it with |
| --- | --- |
| The agent took a long time to find a file or fact | A **navigation pointer** from a file it already reads |
| It made a mistake a tool could have caught | An **[automated check](https://www.aihero.dev/ai-coding-dictionary/automated-check)**: lint rule, type, test, pre-commit hook, CI job |
| The reviewer missed a judgement-call mistake | A rule in `CODING_STANDARDS.md` for the reviewer agent |
| `AGENTS.md` or `CLAUDE.md` is large | Move its steering out, into standards or checks |
| A tool call was expensive for what it returned | Streamline the tool, or replace it |
| A steering file is full of lines that change nothing | Delete the **no-ops** |
| The agent needed information it couldn't reach | Widen its access: tee the dev server log to a file, give read-only access to a service |

The leading idea is that standards belong to the **reviewer**, not the implementer. The implementing agent has the most context pressure, because it explores, writes code, and debugs failures. The reviewing agent gets a diff and nothing else. So a new rule goes where there is room to apply it, which is review. It never goes in [AGENTS.md](https://www.aihero.dev/ai-coding-dictionary/agents-md), which loads into every session's [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) whether it is relevant or not.

When proposing a fix, `retro` classifies the violation. A **mechanical** violation (a banned API, an import shape, a file-location rule) calls for a deterministic check, because a check can fail and a sentence in a standards file can't. Only real judgement calls, which no linter can enforce, call for prose. If the repo has no guardrail at all (no pre-commit hook, and no CI job that runs lint, typecheck, and tests), `retro` reports that as a finding of its own.

## Evidence on demand

The session is current by default; you can name a previous session or a narrower question. The reading scope follows the evidence needed for the review:

| Situation | What happens |
| --- | --- |
| The supplied material reliably covers the scope and facts are settled | The review uses it without reading history again. |
| A decision, authorization or result is missing or uncertain | The agent reads the relevant original records and their surroundings. |
| You request the full session | The agent checks full coverage across pages and earlier segments, and names anything unavailable. |
| A source or field cannot be recovered | The report states the gap and limits the affected conclusion. |

Codex and Antigravity records can be read through `session-source history`, using an identified session and a source root or transcript path. This probes the existing native channel and falls back to original files where needed. Pages share a fixed snapshot and carry source references; a large field can be read in parts. Finding a position in a large or compressed file can require a sequential scan, but that is different from sending the whole history to the model.

The timeline separates human instructions, injected or quoted material, agent claims and tool results. "Started", "interrupted" and "these tests passed" each keep their own meaning. A page ending does not prove that the full session was delivered, and delivery does not prove that every field was reviewed. Credentials and internal reasoning stay out of the review output.

## Common questions

**Does it write the lint rule itself, or wait for a yes? Can I wire it to run after every session?**

It waits. `retro` only proposes. Nothing changes until you pick a candidate, so it edits nothing by hand and installs no hook automatically. This is deliberate. One user asked for exactly this after being "burned by auto-hooks that blocked good changes." It takes judgement to decide what deserves a permanent check, so the skill stays [human-in-the-loop](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop) and user-invoked. Some users do run it after every implementation run. But a smooth session has little to teach, so a run after every session mostly produces rules nobody needed. There is no dry-run mode. A proposed check is code like any other, so try it against the repo before you let it block merges.

**Won't this pile up lint rules forever? Does it ever suggest removing one?**

Partly, and this is its weakest spot. It can remove prose: no-ops in steering files, and steering in `AGENTS.md` or `CLAUDE.md` that belongs in standards or a check. It flags these for deletion when the files are large. It judges them against the one session it reads, so treat each one as a candidate for the deletion test, not a verdict. It does not audit the lint rules, hooks, or CI jobs it proposed last month. It sees one session, so it cannot tell you that a rule now fires too often or that the bug behind it is gone. You must still prune checks yourself. A rule that fires constantly on good code is the sign to remove it.

**Won't it just invent generic advice to fill its categories?**

Every candidate needs a specific moment in the supplied evidence or the original session record. A remembered summary can suggest a question, but an unresolved factual claim needs a source check or an explicit qualification. The report names the scope actually reviewed and any gaps. Discard candidates you cannot trace to that evidence; treat the severity order as a first draft too, because a quiet, expensive mistake can rank below a loud, cheap one.

**My session is long. Run it now, or start fresh?**

You can review it in the current session and read missing evidence in bounded pages. A long context window does not prove that every earlier record is still present. If you start fresh, identify the previous session and its source; the review then uses the same evidence rules. Read ranges already covered by a verified snapshot once, and keep an index of sources and open questions as you continue.

**Does a full-session request mean every page, even if the agent already remembers the result?**

It means checking coverage of the full requested session and reviewing the accessible records, including large fields and necessary earlier segments. Memory alone cannot establish that coverage. Missing parents, truncated fields and unavailable reading capabilities stay visible in the report. Finishing a keyword search or receiving an empty page is not a full-session review.

**The agent keeps making the same mistake. Should I add a line to `CLAUDE.md`?**

Usually not, and `retro` pushes back on this more than anything else. A line in `CLAUDE.md` loads into every session, gives less weight to everything else in the file, and goes out of date as the code changes. If the mistake is mechanical, the fix is a check that fails. If it is a judgement call, it goes in the coding standards the reviewer reads. `AGENTS.md` and `CLAUDE.md` are for navigation pointers and little else. For the same reason, `retro` is not a [memory system](https://www.aihero.dev/ai-coding-dictionary/memory-system). It does not store what happened. It changes the environment so the mistake cannot happen again.

**My setup mentions `CODING_STANDARDS.md` and I don't have one. Where does it come from?**

No skill ships the file. The first time a session finds a judgement-call rule for the reviewer, `retro` proposes to create it. After you accept, [code-review](https://aihero.dev/skills-code-review) reads it. Any other standards doc you already keep, such as `CONTRIBUTING.md`, works the same way.

**How is it different from `improve-codebase-architecture`?**

The input is different. [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) needs only the code, and looks for structural improvements to it. `retro` needs a session history, and improves the environment the agent works in, not the code. You use both; neither replaces the other.

## It's working if

- Every candidate points back to a specific moment in the session, not a generic best practice.
- The report identifies the reviewed scope, remaining evidence gaps and whether full coverage was established.
- Human authorization and observed tool results are distinguished from injected text and the agent's own claims.
- A completed report, proposed candidates and implemented changes have separate statuses.
- Repeat mistakes turn into failing checks, and your `AGENTS.md` gets shorter over time, not longer.
- If a check already existed but was not connected, the finding is to connect it, not a proposal to build a new one.
- The next session on the same kind of task finds what it needs faster.

## Where it fits

`retro` is the last step of the main chain, where you review how the chain went:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

Run it after a build worth learning from, in the same session or pointed at that session's log. You can skip it after a smooth build.

- [code-review](https://aihero.dev/skills-code-review) is the reviewer agent that `retro` most often tunes. New coding standards go where its Standards axis reads them.
- [writing-for-agents](https://aihero.dev/skills-writing-for-agents) sets the writing style for every steering file and skill that `retro` proposes, and `retro` loads it before it starts.

[ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set when you are unsure which skill the situation needs.
