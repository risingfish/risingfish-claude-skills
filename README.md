# Claude Code skills

[Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) I find useful. Each skill lives in its own folder under `.claude/skills/`.

| Skill | What it's for |
|---|---|
| [`falsify`](#falsify) | Makes Claude try to **break its own code changes** before calling them done. |
| [`chromium-debug`](#chromium-debug) | Launches a Chromium-based browser in debug mode and gives Claude a command harness to inspect, screenshot, emulate and adjust web pages. |

## falsify

`falsify` is a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that changes how Claude decides a code change is done. Instead of writing an edit, adding tests that show it working, and stopping when they go green, Claude is told to **try to break its own edit** and to report only once the edit has survived that.

### Why

The usual workflow confirms: write the fix, write a test for the scenario you had in mind, watch it pass. Psychologists call this the *positive test strategy*, meaning you check a hypothesis by looking for cases that agree with it. It's how a fix that handles the scenario you pictured, but breaks the one next to it, gets to production.

AI coding agents lean hard on this habit. They're good at producing tests that pass and less good at asking whether those tests could ever have failed. `falsify` turns the habit around and treats every change as a hypothesis to refute, not a result to defend.

### What the skill does

The skill runs a fixed loop (full text in [`SKILL.md`](.claude/skills/falsify/SKILL.md)):

1. **Evaluate**: read the affected code from disk before forming any opinion.
2. **State the problem** in one sentence.
3. **Squeeze** (only if the cause is unknown): shrink a failing high-level test down to the defect.
4. **State the change and its done-metrics**, plus a pre-registered list of disproof attacks with predicted outcomes, all **before writing code**.
5. **Implement.**
6. **Prove the happy path** against the metrics.
7. **Try to disprove the change** by running an attack down every exit from the modified code.
8. **Report** if it held, or **re-hypothesize** if it broke. After three disproven cycles, Claude stops and asks you how to proceed.

#### Applies to

- Fixing bugs, investigating failures, responding to review comments, handling bug reports.
- Refactors and config changes.
- Feature work, but only when aimed at **one refutable statement** ("turning on X never changes Y"), not at "the feature works." If no outcome could prove the statement false, it isn't a claim and the skill doesn't apply.

### Core ideas

#### Disproof outweighs proof

Surviving one real attempt to break the change counts **five times** as much as one more passing proof. A single successful disproof kills the hypothesis as stated. The broad approach can be reused, but the revised hypothesis starts with **no evidence carried forward** and has to pass every earlier attack again.

#### Every exit, executed

The change is accepted only when every exit from the modified code is proven:

- every branch and early return, including ones that already existed
- every caller, including tests and call sites that omit optional arguments
- every response from what the change calls: success, failure, exception, timeout, empty result, lost race
- retries, duplicate delivery, concurrent workers, the next scheduled run
- every downstream reader of state the change writes

An exit counts as proven if an executed test covers it, or if it's unreachable and a test pins the invariant that keeps it unreachable. **Code you only read proves nothing.** Reports keep *executed* and *read* separate. "Works except when X" is a reproducible bug, not a finished change.

#### Guarding against disproof theater

You can satisfy "try to break it" on paper by running attacks that could never have succeeded. The skill uses four guards, ordered from hardest to fake to easiest:

1. **Mutation gate.** Every attack also runs against the **pre-change** code. An attack that passes on both versions scores zero.
2. **Pre-registration.** Attacks are written down before implementation. Attacks added later are allowed but flagged *post-hoc*.
3. **Predict first.** Each outcome is predicted before the run. If every prediction was right, no experiment happened, so the report names the nearest miss.
4. **Describe, don't tally.** "Survived 5 attacks" is gameable. The report describes each attack, what it could have caught, and how it did on the old code, and it lists the exits that were **never run**.

#### Framing beats rigor

None of the guards help when the question is wrong. Getting the right answer to the wrong question is a *Type III error*. After each disproof, Claude first checks whether the problem framing failed along with the hypothesis, and a challenge to the question from outside counts for more than one more attack on the answer.

#### Hit 'em high, hit 'em low

When the cause is unknown, Claude uses the **Saff Squeeze**: inline the code under a failing high-level test and cut whatever can be removed while it still fails, until the bug is obvious. Both tests are kept. The high-level test shows the bug matters and serves as acceptance evidence. The squeezed test pins down where the bug is. Squeezed tests plant state rather than run the code that writes it, so they never count toward exit coverage or as disproof attempts.

#### A bounded loop with a paper trail

Each claim gets one **audit doc** at `tmp/falsify/<ID-or-slug>.md` (git-ignored). Every cycle appends a section (Problem, Investigation, Hypothesis, Test plan, Results, Verdict), and each part is filled in as its step happens, never reconstructed afterward. Earlier cycles are never edited, so you can put cycle 3 next to cycles 1 and 2 and see what changed and what kept breaking.

After **three** disproven cycles, Claude stops, summarizes what the failures have in common, and asks you to choose: stop, try once more, try three more, or a custom count. Three failures usually mean the problem is under-specified or the constraints conflict, and that's a decision for a person.

#### Side findings are recorded, not chased

Other bugs found along the way go in the report's "Other bugs" section and are not fixed. The scope stays on the stated problem.

### The final report

When a change holds, Claude reports in five parts:

1. **The requested work**
2. **The hypothesis and plan**
3. **The testing plan**: which exits were tested, and the outcomes
4. **Gains and gaps**: what the change does, and plainly what it leaves undone
5. **Other bugs** found along the way

The report includes the path to the audit doc.

### Where the ideas come from

The skill combines established ideas; [`SKILL.md`](.claude/skills/falsify/SKILL.md#where-these-ideas-come-from) has the details.

- **Scientific Debugging**: Andreas Zeller, *Why Programs Fail* (2005). Hypothesize, predict, test, refine, keep a log.
- **The Saff Squeeze**: David Saff, popularized by Kent Beck in *"Hit 'em High, Hit 'em Low"* (~2007).
- **Delta Debugging**: Zeller & Hildebrandt (2002), the automated, input-side counterpart to the squeeze.
- **Mutation testing**: DeMillo, Lipton & Sayward (1978), applied here to the disproof attempts, with the original bug as the mutant.
- **Severe testing**: Deborah Mayo (1996, 2018). A passed test is evidence only if it would have caught the error.
- **Pre-registration and HARKing**: clinical-trial methodology; Kerr (1998).
- **Type III errors**: Kimball (1957).
- **Positive test strategy**: Wason's 2-4-6 task (1960); Klayman & Ha (1987).

The combination doesn't seem to have an established name: holding the debugging loop itself to a severity standard, by asking whether the proof of a fix could ever have come out the other way.

## chromium-debug

`chromium-debug` lets Claude open a real Chromium-based browser (Chromium, Google Chrome, Brave, Microsoft Edge, Opera, or any other Chromium build) with remote debugging turned on, then work with the page through one command-line tool. It replaces the one-off scripts that would otherwise get written again and again to check a page's position, CSS, markup or layout.

Full instructions for Claude are in [`SKILL.md`](.claude/skills/chromium-debug/SKILL.md).

### What it can do

| Group | Commands |
|---|---|
| Navigate | `goto`, `reload`, `wait`, `tabs`, `tab`, `newtab` |
| Inspect | `inspect` (position, size, key computed styles, attributes), `html`, `css`, `at` (what's stacked at a point), `overflow` (what causes horizontal scrolling), `eval` |
| Visual | `screenshot` (viewport, full page or one element), `diff` (pixel comparison with changes highlighted in red), `css-inject` / `css-remove` (try CSS without editing source) |
| Emulate | `viewport`, `device` (phones and tablets from Playwright's device list), `media` (dark mode, reduced motion, print), `emulate --reset` |
| Interact | `click`, `type`, `hover`, `scroll` |
| Logs | `console` (console messages and uncaught page errors) |

Every command prints one JSON object, and screenshots are saved as PNG files that Claude opens to look at the page. A typical fine-tuning loop: screenshot, inject trial CSS, screenshot again, diff the two, and only then make the real change in source.

### First run

The first time it's used, Claude:

1. Detects which Chromium-based browsers are installed and asks which ones you want to use. "Other" lets you name any executable, which is checked before it's saved.
2. Asks whether any of them need extra launch arguments.
3. Saves your choices to `.config` in the skill folder (gitignored).

With one browser configured, it always launches that one. With several, Claude asks which to open each time.

### How it works

- `launch` starts a small background process that starts the browser itself and holds the debugging connection. Viewport and device emulation, injected CSS and captured console output therefore last between commands.
- The browser runs with its own debug profile, never your everyday one, and picks a free debug port bound to `127.0.0.1`.
- **No leftover processes.** The session ends and every browser process is cleaned up when you close the browser, it crashes, every tab is closed, or Claude runs `stop`. If the background process itself is killed, the next command cleans up. Tests cover each of these cases on Snap Chromium and Brave.
- New commands are one file each in `commands/`, sharing a common interface. `SKILL.md` has a worked example.

### Requirements

- Linux
- Node.js 22.4 or newer
- At least one Chromium-based browser
- One npm dependency, `playwright-core`, pinned to an exact version with a committed lockfile. Claude installs it with `npm ci` during first-run setup; Playwright's bundled browsers are not downloaded.

### Tests

```bash
cd .claude/skills/chromium-debug
npm test                                   # headless, every detected browser
CDBG_TEST_HEADFUL=1 npm test               # watch the browser windows
CDBG_TEST_BROWSERS=brave npm test          # just one browser
```

Tests use their own config, runtime folder and browser profiles, so they never touch a real session.

## Installation

Copy (or symlink) a skill folder into your personal skills directory or a project's skills directory:

```bash
# Available in every project
cp -r .claude/skills/falsify ~/.claude/skills/
ln -s "$PWD/.claude/skills/chromium-debug" ~/.claude/skills/chromium-debug   # symlink keeps it up to date with this repo

# Or only in one project
cp -r .claude/skills/falsify /path/to/project/.claude/skills/
```

Claude Code picks a skill from its description when it fits the task. You can also invoke one directly with `/falsify` or `/chromium-debug`.

- **falsify:** if you use it in a project, add `tmp/` to that project's `.gitignore` so audit docs aren't committed.
- **chromium-debug:** if you copy it instead of symlinking, leave out `node_modules/`; first-run setup reinstalls it. Screenshots go to `tmp/chromium-debug/` in the project you're working in, so `tmp/` in `.gitignore` covers those too.

## Repository layout

```
.claude/skills/falsify/
├── SKILL.md                 # The loop: steps 1–8, audit doc format, scope, sources
└── references/falsify.md    # Step 6 expanded: exits, fixtures, bite checks,
                             # failure injection, the four guards, honest reporting

.claude/skills/chromium-debug/
├── SKILL.md                 # Setup flow, commands, workflows, adding a command
├── scripts/cdp.mjs          # The CLI: lifecycle commands, forwards the rest
├── scripts/daemon.mjs       # Background process: owns the browser and the connection
├── commands/*.mjs           # One file per command
├── lib/                     # Shared helpers (lifecycle, args, PNG codec, ...)
├── tests/                   # Unit, command and lifecycle tests
└── package.json             # playwright-core pinned exactly, lockfile committed

docs/superpowers/specs/      # Design specs
```

## License

[GNU GPL v3](LICENSE).
