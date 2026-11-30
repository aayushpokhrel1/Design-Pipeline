# Design Pipeline

One command that upgrades a frontend you already built. `/design-pipeline` reads your project,
critiques how it **looks** and how it **feels to use**, asks you a few questions about the
project, recommends how far to go, and then fixes it with the design skills best suited to each
problem.

It doesn't hold design knowledge of its own. It runs specialist skills you already have installed,
in the right order:

| Layer | Skill | What it covers |
| --- | --- | --- |
| How it looks | [impeccable](https://github.com/pbakaus/impeccable) | Layout, hierarchy, type, colour, copy, accessibility, design direction |
| How it moves and feels | [Emil Kowalski's skills](https://github.com/emilkowalski/skills) | Animation, choreography, gestures, sheets, interaction polish, edge cases |
| Reference data | [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | A searchable local database of styles, palettes, font pairings, UX guidelines and stack notes |

## Install

```bash
git clone https://github.com/aayushpokhrel1/Design-Pipeline
cd Design-Pipeline
bash scripts/install.sh        # or, in PowerShell: ./scripts/install.ps1
```

This links `skills/design-pipeline/` into `~/.claude/skills/`, so a `git pull` updates the
installed skill. It then runs a dependency check that lists any design skill that is missing or
switched off, which part of a run that limits, and for a missing one, the repo to install it from.
Then, in Claude Code, from the project you want
to upgrade:

```
/design-pipeline
```

## Status

v1 (one conductor skill). The design is in
[`docs/superpowers/specs/2026-11-24-design-pipeline-design.md`](docs/superpowers/specs/2026-11-24-design-pipeline-design.md).
It has had two real runs, on a static portfolio site and on a React app behind sign-in with its
own written design system, and the skill was revised after each from what the run showed.

## How a run goes

1. **Read** the project: its stack, and whether it already has a design system (`DESIGN.md`,
   tokens). If the repo holds several apps it asks which one this run covers, and if the app needs
   a sign-in it sets up a local test account with realistic content first.
2. **Critique** the look and the feel, in a real browser where possible, so transitions and
   motion get judged, not just screenshots.
3. **Ask** a few questions about the project, starting with whether you like how it looks now.
   That answer decides whether it keeps your direction or helps you find a new one. Then: what it
   should make people feel, what to protect, and who uses it.
4. **Recommend a level**, which you pick:
   - **Polish**: fix the execution and keep `DESIGN.md`.
   - **Refresh**: sharpen `DESIGN.md`'s weak sections, then fix the code.
   - **Overhaul**: a new direction and a rewritten `DESIGN.md`, applied across the pages. Never
     automatic.
5. **Plan**: an ordered list of fixes and the skill behind each one. Nothing is edited until you
   approve it.
6. **Apply** the fixes, structure first and motion second, then check the result.
7. **Leave a `DESIGN.md` behind**, so the next run (or any other session) keeps the direction.

## What it is not

- It doesn't build pages from a brief. You build the page, it makes it look and feel right.
- It doesn't bundle or copy the skills it uses. Copies go stale, and they would compete with the
  originals.
- It never triggers on its own. You invoke it, so it never competes with impeccable for an
  ordinary "review my UI" request.

## Requirements

[Claude Code](https://claude.com/claude-code), with impeccable, Emil Kowalski's skills and
ui-ux-pro-max installed as user-level skills, and Python for the ui-ux-pro-max search script.

Optional: with the [delegation pipeline](https://github.com/aayushpokhrel1/delegation-pipeline)
installed, the pipeline offers to hand the approved edits to a cheaper model. The design skills
still decide every change in your session, and the session reviews each diff.
