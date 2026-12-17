# FinalCut Utils

Final Cut Pro utilities collection - video analysis, subtitle conversion, and editing tools.

## Projects

The following projects are included in this repository via `git subtree` (squashed). Their source code lives directly in this repository, so no extra steps are needed after cloning.

| Directory | Description | Upstream | Branch |
|-----------|-------------|----------|--------|
| [gob2json](gob2json) | Video silent/static interval detection and merging tool | [334456777/gob2json](https://github.com/334456777/gob2json) | `main` |
| [gsp](gsp) | AI-powered static video segment analyzer using Google Gemini | [334456777/gsp](https://github.com/334456777/gsp) | `main` |
| [ime](ime) | SRT subtitle correction tool using pinyin similarity matching | [334456777/ime](https://github.com/334456777/ime) | `main` |
| [srt2fcpxml](srt2fcpxml) | SRT to Final Cut Pro FCPXML subtitle converter | [334456777/srt2fcpxml](https://github.com/334456777/srt2fcpxml) | `master` |
| [vcmp](vcmp) | Video static scene detection tool with FCPXML export for Final Cut Pro | [334456777/vcmp](https://github.com/334456777/vcmp) | `main` |

## Cloning

```bash
git clone https://github.com/334456777/finalcut-utiles.git
```

## Updating from upstream

Pull the latest changes of a project from its upstream repository:

```bash
git subtree pull --prefix=gob2json   https://github.com/334456777/gob2json.git   main   --squash
git subtree pull --prefix=gsp        https://github.com/334456777/gsp.git        main   --squash
git subtree pull --prefix=ime        https://github.com/334456777/ime.git        main   --squash
git subtree pull --prefix=srt2fcpxml https://github.com/334456777/srt2fcpxml.git master --squash
git subtree pull --prefix=vcmp       https://github.com/334456777/vcmp.git       main   --squash
```

## Pushing changes back upstream

Changes made inside a project directory can be pushed back to its upstream repository, for example:

```bash
git subtree push --prefix=gob2json https://github.com/334456777/gob2json.git main
```

To see which upstream commit a project was last synced from:

```bash
git log -1 --grep="git-subtree-dir: gob2json"
```
