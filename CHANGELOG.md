# Changelog

All notable changes to the energycode blog are listed here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The blog
has no version numbers: each entry is what changed on the site.

## [Unreleased]

### Changed

- REUSE 3.3: SPDX headers (MIT) in the source files, `REUSE.toml` for the
  rest, with the licences of the libraries Quarto copies into
  `_site/site_libs/` (MIT, Apache-2.0 for Fuse.js), the citation styles
  (CC-BY-SA-3.0) and the Stack Overflow flair; `make lint` runs
  `reuse lint`.

### Removed

- `assets/img/kaggle/`: unused; the Kaggle icon came from Font Awesome Pro,
  whose licence does not allow it in a public repository.

- Project pages: links, install commands and badges point to the
  MathOpenTools organization (was oeistools) and its documentation sites
  on `mathopentools.github.io`.
- OEIS-Mathematica page: links to its new home in the oeistools
  organization.

### Added

- MathOpenTools project page (`projects/13-mathopentools/`): the
  organization, its three families of projects and how to install them.
- Project page for rpari, PARI/GP from R (`projects/12-rpari`).

- ER2 project page: Python with mathematics built in, with installation,
  examples and the ER2 ecosystem.

### Changed

- it8612-hwmon page: `dkms-install` builds a scratch copy first, and CI
  takes `checkpatch.pl` from a fixed kernel tag.
- Project pages brought up to date (PARI-GP-ENGINE, IT8612, EXPLOCAL,
  oeis-tools for Python and R, OEIS-Mathematica, Lunar Orbiter Atlas,
  MAC.address, marketconf, Holocene volcanic eruptions); oeis-tools for
  Python is published.
- No emoji in the texts: links as links, statuses in words.
- Dark mode: very dark grey menu band and project title banner
  (`styles.css`) instead of the Darkly blue.

- The README shows three badges (publish workflow, licence, website).
- The working notes `_IDEAS.md` and `_TODO.md` are no longer in git.
