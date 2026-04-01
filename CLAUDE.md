# CLAUDE.md - G-ADOPT Wiki

## What this is

This is the GitHub wiki for the [g-adopt/g-adopt](https://github.com/g-adopt/g-adopt) repository, cloned as a regular git repo. The remote is `git@github.com:g-adopt/g-adopt.wiki.git`. Pushing to `master` here updates the wiki on GitHub immediately.

## Repository layout

The wiki contains two kinds of content:

1. **Meeting notes** - dated markdown files (e.g. `2026-03-25.md`) recording weekly G-ADOPT team meetings. The index page is `G‐ADOPT-meetings.md`, which lists upcoming and past meetings.

2. **Developer guides** - reference pages for contributors:
   - `Writing-tutorials.md` - jupytext formatting for demos (cell breaks, tags like `active-ipynb`, `exercise`, `skip-execution`)
   - `Demo-tutorial-system.md` - how demos become tests and rendered tutorials on gadopt.org; CI workflows, `meta.py` files, `doit` commands
   - `Creating-new-test-cases-out-of-demos.md` - step-by-step guide for `test_all.py` entries, `meta.py`, custom pytest, `doit` local runs
   - `Adding-citations-to-the-repository.md` - Zenodo releases, CITATION.cff, BibBase, website bib updates
   - `Common-Issues.md` - known issues and workarounds (matplotlib locks on Gadi, checkpoint loading on extruded meshes)
   - `Home.md` - wiki landing page

## Meeting notes conventions

Each meeting is a standalone file named `YYYY-MM-DD.md` with this structure:

```markdown
# G-ADOPT Team Meeting Minutes

**Date:** YYYY-MM-DD

## Attendees
- Name1, Name2, ...

---

## Discussion
- Topic summaries in prose or short bullets

---

## Action Items
- [ ] **Person** - description of action
```

After creating a new meeting file, it should be referenced from `G‐ADOPT-meetings.md` under the appropriate section (Upcoming or Past).

## How to publish changes

```bash
cd ~/Workplace/g-adopt.wiki
git add .
git commit -m "Add meeting notes for YYYY-MM-DD"
git push
```

Changes appear on the GitHub wiki within seconds of pushing.

## Related repositories

- **Main codebase**: `~/Workplace/g-adopt` ([g-adopt/g-adopt](https://github.com/g-adopt/g-adopt))
- **Website**: [g-adopt/g-adopt.github.io](https://github.com/g-adopt/g-adopt.github.io) - tutorials auto-rendered from demos
- **Firedrake env**: `~/Workplace/firedrake-2026-03-03/venv-firedrake/`
