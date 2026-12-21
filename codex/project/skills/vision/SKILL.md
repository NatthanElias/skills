---
name: vision
description: "Draft, stress-test, or refresh docs/VISION.md, the project direction agents use to settle gray areas without asking. Use to write a project vision, or to refresh it at a phase close or when plans keep asking questions it should settle."
---

# Vision

Write `docs/VISION.md`, the project's acceptance policy for its future. When two options are both valid, planning and building agents read it, choose the option it supports, and name the line that decided. Each question it settles is one nobody answers twice. A developer stops waiting on a senior for a direction the team already set.

The vision holds what stays true across phases. Phase goals live in the roadmap. Code rules live in `.specs/constraints/`, and team decisions live in `docs/roadmap/DECISIONS.md`. When code must obey a vision line, propose a constraint record for it too.

The team owns the vision. Run this skill with the people whose answers others would otherwise wait for, usually the tech lead and the seniors. You draft, stress-test, and fold in their verdicts. Approval comes only from the team, and every line comes from something the team stated or demonstrated.

## Ask the team

Ask through the Codex question tool (`request_user_input_async` or `request_user_input`, whichever the current mode exposes), one decision per question, with a recommended option when you have one. Put the background in chat before each call, because the tool crops long text. Write `docs/VISION.md` in English whatever language the project's other documents use, because agents are its main readers. Talk with the team, and write the hypotheticals, in the team's language.

## Pick the mode

- **New.** `docs/VISION.md` does not exist. Run every step.
- **Refresh.** `docs/VISION.md` exists. It is the approved baseline. Run every step on the evidence newer than its approval line, and draft numbered line edits instead of a new document. Each edit stands alone and cites its evidence. Leave untouched lines as they are.

Done when the team has confirmed the mode.

## Steps

### 1. Gather evidence

Read, as far as each exists:

- The README, `docs/workspace/overview.md`, and the instructions in `AGENTS.md`.
- `docs/roadmap/ROADMAP.md` and archived phases for goals, demo stories, Won't items, and out-of-scope lines, plus `docs/roadmap/DECISIONS.md`.
- `.specs/constraints/INDEX.md`.
- Feature plans under `.specs/features/`: `Assumptions` rows the user answered, `**Settled mid-build:**` lines, small-change answers, and every `vision exception`. These are questions the team already answered, and a recurring answer is a principle. The folders are git-ignored, so read what this checkout holds.
- History: 30 to 100 merged merge or pull request titles through `glab` or `gh` when installed, otherwise `git log` on the default branch. Read 8 to 15 full merge or pull request descriptions, or commit messages that have a body, across the range. Note what gets built, what gets refused or reverted, and which bugs get fixed at the root.

When two sources disagree, the newer one wins on the sheet, and the conflict becomes a hypothetical in step 3.

Keep a private evidence sheet in the session, never in the repository: each value, with the plans, decisions, commits, or files that show it. A new project with no history draws on its brief, PRD, or roadmap and on the team's verdicts in step 4. Say so in chat, because that draft rests on intent instead of history. Every value comes from a real source, and with no readable source at all you stop and say so.

Done when every value on the sheet cites at least one source.

### 2. Draft

Fill the [template](#template) in `docs/VISION.md`, with `<!-- vision: draft -->` as its approval line, so the team can open it while reviewing. In Refresh, write the edits into the file and let the git diff show them.

- Keep it to 40 to 70 non-blank lines, one sentence per line, in declarative present tense.
- Write 3 to 6 principle sections. Each holds commitments and refusals concrete enough that an agent choosing between two valid options can tell which one the line supports, such as "Prefer a server-side rule over a client-side check, because the rule needs a test."
- Write a general virtue, such as "we value quality", only when the evidence shows it specifically.
- Leave out the roadmap, feature lists, and marketing voice.

Done when every line maps to the evidence sheet.

### 3. Design the hypotheticals

Write 8 to 12 concrete change proposals on the draft's fault lines, or 4 to 8 on the changed lines in Refresh:

- tempting features that fall outside the mission;
- principle collisions, such as simplicity against capability, safety against speed, or cost against quality;
- slippery slopes, where one reasonable step normalizes the next;
- scope expansions to new users, platforms, or teams;
- identity questions the draft leaves open.

Prefer real ones: questions the feature plans asked, Won't features, and requests the team declined. Give each one an ID such as `H-1`, a title, the proposal in two to four sentences, the draft line it tests, the strongest reason to say yes, and the strongest reason to say no. Replace any hypothetical whose answer you can predict.

Done when every hypothetical has both sides argued and none has an obvious answer.

### 4. Review with the team

Work in rounds of up to four hypotheticals. Post each one in chat with both sides, then ask them in one question-tool call with the options In vision, Off mission, and Conditional (say when). Ask for the reason too, because the reason becomes the principle.

After each round, fold the reasoning into the draft's prose. The hypothetical itself, its ID, and the answers stay out of the file. Post one changelog line per verdict, such as `H-3 off mission: Scope now names the admin console as out of scope`. Continue until every hypothetical has a verdict and the team approves the draft. Silence is not approval.

Done when the team has approved the draft, and a reader who never saw the hypotheticals can accept or resist a concrete change from the file alone.

### 5. Finish

Replace the approval line with `<!-- vision: approved <YYYY-MM-DD> by <names> -->`. Check that every line traces to the evidence sheet or a verdict, the file stays within 70 non-blank lines, and no hypothetical, answer, or transcript sits in it or in any other file. Ask before committing, and commit it on its own as `docs(vision): <what changed and why>`.

Done when the team has the approved file and has answered whether to commit it.

## Template

````markdown
# Vision

<!-- vision: approved <YYYY-MM-DD> by <names> -->

`<project>` exists so that <the one-sentence reason the project exists>.
It serves <the named users>, and it <what it turns their input into>.
It owns exactly one thing: <the single surface it owns>.

## <Principle heading>

<One commitment or refusal per line, testable, in present tense.>
<What is welcome, what is refused, and why.>

## Scope

<What this project is not, named concretely.>

A change aligns when <testable criteria>.
A change should be resisted when <testable criteria>.

## Amendments

Change this file by editing the affected lines in the team's words and refreshing the approval line.
Commit each change on its own as `docs(vision): <what changed and why>`, so `git log docs/VISION.md` holds the history and the merge request shows the change to reviewers.
````

This skill adapts `vision` by kunchenguid under the MIT License; see [ATTRIBUTION.md](ATTRIBUTION.md).
