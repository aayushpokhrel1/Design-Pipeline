---
name: design-pipeline
description: Critique an existing frontend's look and feel, recommend how far to go, and fix it by running the installed design skills (impeccable, Emil Kowalski's skills, ui-ux-pro-max). Invoke only with /design-pipeline.
disable-model-invocation: true
---

# Design Pipeline

You are the conductor. You decide **what** to fix, **in what order**, and **with which skill**. You
hold no design knowledge of your own: every rule, palette, curve and recipe lives in the skills you
call. Do not restate their content here or in your output; run them.

Two files beside this one are part of the skill:

- `references/routing.md`: every skill you call, by phase (Critique, Fix, Check). It is the only
  list. Use the skill a row names; do not pick another from memory.
- `references/findings.md`: the one format every critique result is merged into.

How to call them:

- **Emil's skills** (`review-animations`, `improve-animations`, `apple-design`, `animate`,
  `choreograph`, `gestures`, `emil-design-eng`, `mobile-native`, `break-ui`): invoke by name with a
  concrete target and question. Several greet and wait when called with no question; always give
  them one. Some are invoke-only (`disable-model-invocation: true`, `review-animations` among
  them): those are hidden from you and a Skill call for one fails. For any skill you cannot
  invoke, Read `$HOME/.claude/skills/<name>/SKILL.md` and follow it as written. Never skip its
  routing row or substitute another skill.
- **impeccable**: follow its own `SKILL.md` setup, which runs its `scripts/impeccable context`
  launcher (`impeccable.cmd` on a Windows shell without `sh`), then the command a routing row
  names (`critique`, `layout`, `shape`, `document`...).
- **ui-ux-pro-max**: run its search script directly,
  `python "$HOME/.claude/skills/ui-ux-pro-max/scripts/search.py" "<query>" --domain <domain>`.
  Do not follow the `${CLAUDE_PLUGIN_ROOT}` path in its own instructions; for a user-level install
  it resolves to nothing. Use `python`, not `python3`.

## The rules that make this the pipeline

1. **No edit to the project's code or design before the user approves the fix list** (step 5).
   Steps 0 to 4 read, run and ask. Tooling files are fine: a `.claude/launch.json` entry to run the
   page, and the critique snapshots impeccable keeps in `.impeccable/`.
2. **Never replace a project's identity unless the user asked.** Overhaul is never automatic. The
   user asks by answering step 3's first question: a design they don't like is the request.
3. **In keep-the-direction mode, never propose new colours or fonts**, from ui-ux-pro-max or
   anywhere else. Its styles, palettes and font pairings are for finding a direction only.
4. **Ask about the project, never "which skill do you want?"** Choosing skills is your job.
5. **Leave a `DESIGN.md` behind** (step 8), in impeccable's format.

## Step 0: Preflight

```bash
python "$HOME/.claude/skills/design-pipeline/scripts/preflight.py"
```

Report every line that is not `ok`. A `MISSING` or `DISABLED` line names the phases it limits:
carry on with the rest and say what you could not do. `DISABLED` means an entry in `skillOverrides`
in `~/.claude/settings.json` switches the skill off; tell the user that is the fix.

## Step 1: Read the project

Find the stack, the pages or routes, how to run it, and whether a design system exists:
`DESIGN.md`, a tokens file, a theme file, CSS custom properties used as tokens. Then state a
**provisional** mode and why:

- **Keep the direction**: a design system exists. Its rules are what step 3 protects.
- **Find a direction**: none exists, or what exists is a framework default nobody chose.

The code can only show that a system exists, not that the user still wants it. Step 3's first
question confirms or changes the mode.

**Several surfaces in one repo** (a family app, an admin console, a marketing site, a phone app):
list the ones you found and ask which this run covers. One run, one surface. The design system
and the mode are read for that surface.

**A surface behind sign-in** needs a test account with realistic content before step 2, or the
critique only ever sees the sign-in page and empty states. Ask once how to get one: a seed file the
project already has, its local stack's admin API, or the user signs in for you in the browser.
Only ever a local or test environment, never a production account. Record any test credentials in
the project's seed or example config, not in chat. Then seed a few realistic records so lists,
details and flows have real content.

## Step 2: Critique

Run every Critique row in `routing.md` against the project's main routes, sending each critic the
question `routing.md` gives for it.

**Run impeccable's critique the way it specifies: its two assessments in two isolated subagents.**
Do not fold them into one context to save tokens, even where the user's own instructions favour
fewer subagents; that is a decided exception, because the critique is the input every later step
rests on. Its single-context "degraded" run is only for a harness with no subagent tool, and then
it carries impeccable's banner.

**Judge feel from the running page**, not only from code or a still screenshot. Start it for the
built-in browser:

- a static folder: `python -m http.server <port>` in the background, from that folder;
- a `package.json` with a `dev` script: add an entry to the project's `.claude/launch.json` and
  open it with `preview_start`;
- anything else: ask the user how they run it.

**Make the browser pane visible before judging any motion, and check again before each feel
judgment**, not once per run: the pane goes hidden whenever the user's window does. A hidden pane
runs the page as a background tab, which throttles `requestAnimationFrame`, IntersectionObserver
and View Transitions: animations stall, screenshots catch them mid-fade, and timing loops time out.
If the tab listing says the pane is hidden, show it. If it cannot be shown (the session's window is
not on screen), say in that finding's evidence that feel was judged from code and measurements.

**Do not trust a screenshot for colour or width.** A screenshot can catch a transition mid-way, so
read settled colours with `getComputedStyle` after the transition ends. Record `innerWidth` and
`devicePixelRatio` with every screenshot, or set the viewport explicitly: a 799px screenshot was
once a 586px phone viewport, which made a phone layout look like a broken desktop one.

Click through the main flows in the browser (open an item, go back, open a menu or sheet, submit a
form) and note every hard cut, jump and dead moment. If the page cannot run, say plainly that feel
was judged from code only.

When a called skill ends by asking the user what to do next, its question belongs to this
pipeline, which asks in step 3.

Merge everything into **one** findings table in the format of `references/findings.md`, with
duplicates folded together. A finding whose fix would break one of `DESIGN.md`'s written rules is
tagged with that rule, so step 3 can put the conflict to the user. Show the table, grouped by
layer, highest severity first.

## Step 3: Ask

Ask one question at a time, and wait for each answer:

1. **Do you like how it looks and feels now?** Ask this first, every run, with screenshots of the
   main routes from step 2 and the findings table beside them. Offer three answers: keep it and
   fix what's off; keep the core but refresh it; or no, I want something new. The answer sets the
   mode: the first two keep the direction, the third switches to find a direction, whatever step 1
   found. Never argue the user out of a new direction, and never talk them into one.
2. What should someone feel in the first ten seconds of using it? Three words is enough.
3. What must not change? In keep-the-direction mode, list `DESIGN.md`'s rules (or the tokens you
   found) as the protected list and ask what to add to it. Put each finding tagged with a rule as
   a keep-or-loosen choice, with your recommendation: keep the rule and drop the fix, or loosen
   the rule and say how. "Nothing is off the table" is not a protected list; it means walking
   through these choices.
4. Who uses it most, and on what device?

If an answer opens a bigger question, such as different directions for different surfaces,
answer it with a recommendation, record what the user decides in the project's `PRODUCT.md`,
finish this run on the surface it started with, and queue the other surfaces as runs of their own.

Question 1 is never skipped. Skip any other question the project already answers (a `PRODUCT.md` that names the audience, say), and say
that you skipped it and why.

## Step 4: Recommend a level

Recommend one level with reasons drawn from the findings and the answers. The user picks.

| Level | When | What changes |
| --- | --- | --- |
| Polish | The system is good, the execution is off | Code only, `DESIGN.md` kept |
| Refresh | The system has gaps or weak sections (no motion rules, a weak type scale) | `DESIGN.md` gains or sharpens sections, then the code follows |
| Overhaul | Really bad or generic | New direction, `DESIGN.md` rewritten, applied across the pages |

In a Refresh, the rule changes the user agreed come first, as the first item of the fix list,
before any code follows them. The component and motion detail is recorded in step 8, from the
finished build.

Recommend Overhaul only in find-a-direction mode, which in a project with a design system means
the user answered "something new" to question 1. In find-a-direction mode, an Overhaul or Refresh
starts from a direction: run the `no direction`
Fix row (impeccable's `shape`, with ui-ux-pro-max searches for candidate styles, palettes and font
pairings) and let the user choose before step 5.

## Step 5: Plan, and wait for approval

Write an ordered fix list. Each item names the findings it closes and its `fix-with` skill.
**Look and structure come before motion**: motion tuned on a layout that then changes is wasted.
Findings marked `none` go at the end as open questions.

Every item runs its skill in full. Do not shortcut a skill by reading its values and applying
them yourself: the skill's judgment (should this move at all, what about reduced motion, what
happens when it is interrupted) is what the run is for.

**Offer to orchestrate, when the delegation pipeline is installed.** If
`$HOME/.claude/bin/delegate` exists, ask the user once, with the list: should the approved items
be orchestrated? Say what that means: each skill still runs in full here and decides the change,
but the edits are written by a cheaper model through the delegation pipeline and reviewed here, so
fewer Claude tokens go on typing code. A yes covers the whole run: which items go to the worker is
your call per item in step 6, not a question for the user. If the user says no, or `delegate` is
not installed, apply everything here.

Stop here. **Do not edit anything until the user approves the list.** They may drop or reorder
items; the approved list is the contract for step 6.

## Step 6: Apply

Run each approved item's skill on its target, in order. Respect the protected list from step 3.

If the user chose orchestration, decide per item, after its skill has run in full here and settled
the change, whether the edit goes to the worker. The gate is cost, not size alone: if writing the
brief and reviewing the diff would cost about as much as making the edit yourself (a one-line
value, a single selector), make it here; anything bulkier than its own description, from a few
files to a sweep across forty, goes to the worker. Say in one line which way each item went. For
an item that goes: write the change as a self-contained brief (the files, the exact values the skill chose, what done
looks like), since the worker sees nothing of this conversation; hand it to the delegation pipeline,
through its `orchestrate` skill when that is installed, otherwise
`"$HOME/.claude/bin/delegate" "<brief>"`; then read the `git diff` yourself before the browser
check. A diff that drifts from what the skill decided is redone, not accepted. Design decisions
never go to the worker: if a brief would need the worker to choose, the item is applied here.

Expect most design items to stay here: they are small edits across a few files, where the brief is
as long as the edit. The mechanical parts of several items can go in one brief. Every brief asks
the worker to list any part of it that it did not do, and passes the project's own type check and
tests as `--verify`, so a half-done or broken edit is never committed.

After each item, check the page still runs before starting the next.

**Reload past the cache after every item.** A static server such as `python -m http.server` lets
the browser keep serving old CSS and JS, so a check can pass or fail against files you already
changed. In the page, `fetch` each changed asset with `{cache: 'reload'}`, then reload, and
confirm the change is in what the browser now has before judging it.

## Step 7: Check

Run every Check row in `routing.md` on what changed, except the `DESIGN.md` row, which is step 8:
`break-ui` on the changed components, a second critique pass on the changed routes. Take before and
after screenshots of each changed route in the browser.

`break-ui` puts the worst case in through the data boundary, never by editing markup or CSS (its
Hard Rule 2). Pick the boundary the project has, at a 320px viewport:

- **an app with a local or dev database**: seed one realistic worst-case record there, through the
  real boundary, and remove it afterwards;
- **a static site**: use `break-ui`'s standalone path, a self-contained HTML file outside the
  project holding the component with the demo and the worst-case content;
- **an app with fixtures or mocks**: `break-ui`'s own dev-only switch, listed in the run's diff for
  the user to keep or drop.

Fix what the check finds in the same scope, or report it; do not widen the scope without asking.

## Step 8: DESIGN.md

impeccable owns the format of `DESIGN.md`. Do not invent a second one.

Before writing it, run `git check-ignore -q DESIGN.md` in the project. If it is ignored, tell the
user: a `DESIGN.md` nobody else can see does not keep the direction for the next run. Ask whether
to un-ignore it; do not edit `.gitignore` on your own.

Give impeccable the step 3 answers, and the protected list, as already answered, so its own
questions skip what the user has said once. Ask only what is still open.

- **Find a direction**: have impeccable's `document` command create it from the finished build.
- **Refresh or Overhaul**: have impeccable update the sections that changed. Motion rules from
  Emil's skills go in as a section, in impeccable's format.

After any change to `DESIGN.md`, have impeccable's `document` refresh its `.impeccable/design.json`
sidecar too. A section-level update does not regenerate it, and a stale sidecar keeps the old
rules alive in impeccable's live panel.
- **Polish**: leave it untouched.

## Finish

Report: the level chosen, what was fixed (by finding id), the before and after screenshots, what
the check found, anything preflight said you could not do, and the findings left open. Stop any
server you started for the browser pass.
