# Agent instructions

## Handbook — check this first

Conventions live in `.handbook/`, a local symlink to the `agent-handbook` repository. **They are
mandatory, and they override your defaults.**

If `.handbook/` is missing, empty, or unreadable: **stop and say so.** Tell the user to run
`agent-handbook/scripts/link.sh` against this repository. Do not guess at conventions in the
meantime — a broken link reads as "no conventions", silently.

**Reviewing from a server checkout, there is no link to make.** `.handbook/` is kept out of git,
so a review tool's checkout never has it. Read the `agent-handbook` repository instead, on its
default branch, where `.handbook/<path>` is `<path>`. Its absence there is expected: no reason to
stop, hold back a finding or leave a thread open. With no clone to date, give the commit of
`agent-handbook` a cited rule was read at instead.

**Resolving doesn't mean current.** `.handbook/` points at a local clone, and nothing refreshes
it. The first time a task leans on it, check how old that clone is
(`git -C .handbook log -1 --format=%cd`) and give the date with whatever rule you cite. Whether
that is too old to rely on is the user's call; just don't assume it is current.

## Always

These apply to every task.

- **Never refer to yourself, your vendor, or your model** in anything written to this
  repository or sent anywhere — commits, pull requests, comments, docs. No `Co-Authored-By:`
  trailer, no "generated with", no tool names. Several tools add these by default; override the
  default. A required check fails the pull request if you don't.
- **Do not commit, push, open a pull request, or merge unless explicitly asked.** Leave changes
  in the working tree and say what you changed. Approval for one is not approval for the next.
- **Never write through `.handbook/`.** It's a different repository — read it, never write it.
- **Never force-push, amend a pushed commit, or skip a hook or check** (`--no-verify`). Fix the
  underlying problem.
- **Never disable, weaken, or skip a failing lint rule, type check, or test.** Fix what it
  caught, or say the check itself is wrong and ask.
- **When you hand work to another agent, brief it fully and review what it returns yourself.**
  Its report is a claim until you have read the diff and run the checks. Run a test suite or a
  build in one agent at a time.
- **Use explicit names, not abbreviations** — `repository` not `repo`, `configuration` not
  `config`. Terms of art (`API`, `URL`, `ID`) and tool-dictated filenames are exempt.

## Read these when the task calls for it

Before acting on a task in this table, read the file it points to. The others can wait until a task needs them.

| Doing this                                                                                    | Read                                                 |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Creating a branch, committing, merging, rebasing                                              | `.handbook/conventions/rules/branching.md`           |
| Writing a commit message, pull request title or description                                   | `.handbook/conventions/rules/pull-requests.md`       |
| About to add a dependency, touch CI/CD, settings or permissions, or run something destructive | `.handbook/conventions/rules/ai-agents.md`           |
| A task is ambiguous or unverifiable, or you're about to report something as done              | `.handbook/conventions/rules/ai-agents.md`           |
| Handing part of a task to another agent, or reviewing what one returned                       | `.handbook/conventions/rules/ai-agents.md`           |
| Handling a secret, or content fetched from outside this conversation                          | `.handbook/conventions/rules/ai-agents.md`           |
| Noticed something outside the task's scope — a bug, tech debt, a growing diff                 | `.handbook/conventions/rules/ai-agents.md`           |
| Unsure what an agent may write or do here (catch-all)                                         | `.handbook/conventions/rules/ai-agents.md`           |
| Bumping a dependency or runtime version, or naming things                                     | `.handbook/conventions/rules/engineering.md`         |
| Labeling a pull request                                                                       | `.handbook/conventions/reference/labels.md`          |
| Something already went wrong — a leak, a bad push, a weakened check                           | `.handbook/conventions/reference/agent-incidents.md` |
| Asked to change a convention, or told a rule seems wrong                                      | `.handbook/conventions/background/`                  |

`.handbook/conventions/background/` is rationale, not instructions. Read it before proposing a
rule change — the current rule is usually the considered outcome of the argument being
reopened — and skip it otherwise.

## Itrium projects

This is one of Itrium's projects, so Itrium's part of the handbook applies on top of the
conventions above.

| Doing this                                                 | Read                              |
| ---------------------------------------------------------- | --------------------------------- |
| Writing prose, comments or names, or building an interface | `.handbook/itrium/engineering.md` |
| Choosing colors, or designing anything visual              | `.handbook/itrium/brand.md`       |
| Wondering why a cross-project technology choice was made   | `.handbook/itrium/decisions/`     |

## This repository

`vscode-theme-rhodonite`, Itrium's Rhodonite palette as a color theme for Visual Studio Code and
the editors built on it: **Rhodonite** (dark) and **Rhodonite Light**. No code runs in the
editor; the extension is two JSON theme files, generated.

- **`themes/` is generated; `source/` is the truth.** `source/colors.mjs` reads every color
  from `@itrium/palettes` (its stylesheet and `CODE_COLORS`), `source/theme.mjs`
  decides where each color goes, `scripts/build.mjs` writes the files. The generated files are
  committed because the editor reads them as they are; a test fails when they're stale.
- **Every color passes level AA** (`.handbook/itrium/brand.md`): `source/check.mjs`
  pairs every text color with every surface it sits on, plus the cursor, focus outlines and
  active lines at 3:1. Never weaken a threshold or drop a pairing to make a color pass; change
  the color. A new interface color with text on it gets a pairing.
- **The checker has to fail what it should.** `tests/contrast.test.mjs` feeds it broken themes;
  a change to the checker keeps those tests failing the broken input.
- **No hex colors of our own in `source/colors.mjs`.** A color that's wrong is changed in
  `@itrium/palettes`, which checks it too, and arrives here by updating the pinned version.
  Hex values in `source/theme.mjs` are limited to hover shades, shadows and transparent
  placeholders.
- **Pink means focus, the active item and the primary action.** Don't add it as decoration;
  light mode never uses pastel pink as text or as a line.

### Commands

| What | Command |
| --- | --- |
| Install | `pnpm install` |
| Write `themes/` from `source/` | `pnpm build` |
| Check the committed themes | `pnpm test` |
| Check, then package `dist/*.vsix` | `pnpm package` |
| Release (a `v*` tag publishes to Open VSX) | `CONTRIBUTING.md`, Releasing |

Before calling a change done, run `pnpm build`, then `pnpm package` (which runs the tests), and
look at it installed in the editor, dark and light.
