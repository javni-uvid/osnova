# AGENTS.md

How to work on this repository. It holds what every javni-uvid project shares (`shared/`), and each project
takes a copy (README.md). The rules of work in `shared/work.md` hold here too; this file adds what is only this
repository's.

- **`shared/principles.md` is the maintainer's.** A pull request that changes it is opened with
  `sh shared/tools/posalji.sh <body file> --ne-spajaj` and left for them to merge. Everything else is merged by the
  agent once **test** passes.
- **What goes here:** a rule, a guard or a tool that holds for every project. What only one project needs stays
  in that project, even when it is well made. Before moving something here, read how the other projects do it
  (`projects.txt`): if they differ for a reason, it isn't shared. Data go here when more than one project needs
  the same list (`shared/data/`); a project keeps what only it needs about the same thing, under the same key.
- **`shared/data/municipalities.csv` is changed here only,** by the **sites** workflow (weekly, straight to
  `main`, as a project's data workflows) or by a pull request with the source in the note.
  `uv run --no-project tools/sites.py check` keeps its shape; `look` is what the workflow runs.
- **Javni uvid's own page is here too** (`site/`, published by **pages** at https://javni-uvid.github.io/osnova/):
  what the family is, its sites and the principles in Serbian, in both scripts. Its text of the principles
  follows `shared/principles.md`: a change of one is a change of the other, and the maintainer's.
  `uv run --no-project site/build.py --out _site` builds it.
- **`shared/design/` is the family's look,** copied to every project with the rest of `shared/`: the font, the
  base colours, the scale of letter sizes, the bar and the footer block (`osnova.css`), and the list of the
  family's sites (`sites.json`). A site added there shows on every other site after its next copy and build. A
  change of the look changes every site: look at the built page here, and say in the pull request what a
  project has to do.
- **`shared/` is read by agents at the start of every task in every project:** keep it short. A rule with its
  reason in a sentence; the story of how it was learned belongs in the project it happened in.
- **After a merge that changes `shared/`,** start the copy in each project rather than wait for the night:
  `for p in $(cat projects.txt); do gh workflow run osnova -R "$p"; done`.
- **A project may be stricter, never looser,** unless its AGENTS.md says so with the date of the maintainer's
  decision. A change here that would make a project's own rule wrong is told in the pull request.
- **The tools are run from `shared/tools/` here** (`git config core.hooksPath shared/tools/hooks`); a project runs
  them through its own `tools/`, which only call the copy in its `osnova/tools/`.
- **Tests:** `sh tools/proveri.sh` (the scripts parse, the workflows pass actionlint and zizmor). The **test**
  workflow runs it on every pull request and on `main`.
- **Talk to the maintainer in Serbian** (Latin script), briefly. Code, comments and docs are in English.

## Decisions

- **Projects are repositories of their own, and take a copy** (20 Nov 2026, the maintainer's decision). Not one
  repository for all (each project has its own data runs, pages, domain and secrets), and not submodules (a
  project gets a commit every hour, so a pointer to it is always behind, and worktrees handle submodules badly).
- **The copy is committed by the project's own workflow, straight to `main`** (20 Nov 2026). A push from here
  would need a token that writes to every project; the project's own token needs nothing new. The maintainer
  decided that a change of the rules reaches the projects without another approval, and a change of the
  principles is approved once, here.
- **The principles here are the common core;** each project keeps its own list whole in its AGENTS.md, in its own
  words (20 Nov 2026). Two projects differ on purpose: zailiprotiv names MPs, public officials, by what they do
  in office; izborna-analiza records no person's name at all.
- **Javni uvid's own page lives in this repository** (20 Nov 2026, the maintainer's decision, over a repository
  of its own): it is one page, built from what is already here (the sites' list, the principles), and needs no
  data runs. Until the family has a domain its address is https://javni-uvid.github.io/osnova/, kept in
  `shared/design/sites.json` alone, so a domain later is a change of one file.
- **One look for the family: the same font, base colours and scale of sizes on every site, and every site links
  the others** (20 Nov 2026, the maintainer's decision), so that a reader sees the sites come from one place.
  The base is Za ili Protiv's as it stood (Literata for headings, the system font for text, black on white): it
  is the site most read, mostly on phones, and a system font downloads nothing. A site keeps its own colours
  only where they carry its data. A third site links the others through the bar and the footer block, the same
  markup everywhere (`shared/design/family.html`).
- **The list of municipalities and their sites is the family's, kept here** (22 Nov 2026, the maintainer's
  decision): izborna-analiza made it, ucestvuj brought a copy of it by a workflow of its own, and nabavke will
  need it too.
  The search for a domain that doesn't answer moved here with it, from izborna-analiza's weekly watch, so that
  the list is written in one place only and by this repository's own token. The municipality's code is the key
  every project names a municipality by.
- **A column of the family's look never asks for more than the screen** (28 Nov 2026, the maintainer: "6 može", on
  Za ili Protiv's phone rules): with the reader's browser text at 2x the footer block's list, `minmax(16rem, 1fr)`,
  made every page of every site 528 px wide on a 390 px phone, so the phone zoomed out and the text shrank back.
  A grid's column in rem takes `minmax(min(100%, …), 1fr)`; at the usual size nothing changes.
- **The phone rules and the tool that measures them are the family's** (29 Nov 2026, the maintainer: "2 da", when
  izborna-analiza took Za ili Protiv's): `shared/design/telefon.md` holds the rules, each with its source;
  `shared/tools/telefon_emulacija.py` measures a site's published pages on emulated phones, the pages from the site's
  own `tools/telefon.json`; `template/.github/workflows/telefon.yml` runs it on a runner. What only one site decided
  under them (Za ili Protiv's bottom bar, its colours for and against, the chamber's seats) stays in that site, with
  its measurements. Two fixes came with the move: the reduced-motion run counted a site's own `.01ms` durations as
  motion (now only a millisecond or more), and a page title's ratio is to the body's text, not to 16 px. The footer
  block's "Javni uvid" link is 24 px tall at least (it was 22, under WCAG 2.5.8), and the bar's hover stands under
  `(hover: hover)`.
- **One theme switch for the family** (29 Nov 2026, the maintainer: "Ujednači prekidače"; he named no form, and the
  form is the conductor's choice, so labelled: Za ili Protiv's, which the maintainer chose for that site two days
  before). Three buttons after the footer block, "Tema: Svetla · Tamna · Kao na uređaju" in both scripts
  (`sites.json`), the markup and the head's line in `family.html`, the buttons in `shared/design/tema.js`, the style
  in `osnova.css`. The choice is kept in the browser under `tema`; the head's line applies it before the first paint,
  so the page never flashes the other theme; without the script the switch stays hidden and the device decides.
  izborna-analiza's two-state switch in the header goes; a site that kept the choice under another key moves it once.
