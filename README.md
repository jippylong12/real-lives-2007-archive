# Real Lives 2007 — Preservation Archive

A preservation archive of the original **Real Lives 2007** game assets and data files. Real Lives is an interactive life simulation created by Educational Simulations, Inc. that allows players to experience life as a randomly selected person anywhere in the world, drawing on real demographic, economic, and cultural data.

This repository contains only the game's data files, map assets, and documentation — no executables are included.

## Internet Archive Sources

- [Real Lives 2007 – Interactive Life Simulation Software (2007)](https://archive.org/details/reallives2007-interactivelifesimulationsoftware2007)
- [Real Lives 2007](https://archive.org/details/real-lives-2007)

## Contents

### Folders

| Folder | Contents |
|--------|----------|
| `Flags/` | 201 country flag images (BMP format), named by ISO 3166-1 alpha-2 country code (e.g., `us.bmp`, `cn.bmp`). Used in the game's UI to display the flag of the player's country. |
| `TileMaps/` | 20 bitmap tile map images used to render the in-game world map. Includes day (`16kmXX.bmp`) and night/border (`16kmXX.b.bmp`) variants at multiple zoom levels. |

### Data Files

| File | Contents |
|------|----------|
| `world.dat` + `world.idx` | Core world database — country-level demographic, economic, health, education, and political data used to drive the simulation. DBISAM table format. |
| `jobs.dat` + `jobs.idx` | Job/occupation definitions including availability, income, and requirements by country. DBISAM table format. |
| `Investments.dat` + `Investments.idx` | Investment options available to the player during gameplay. DBISAM table format. |
| `Loans.dat` + `Loans.idx` | Loan types and terms available to the player. DBISAM table format. |
| `PotentialInvestments.dat` + `PotentialInvestments.idx` | Template/potential investment definitions used to generate available investments. DBISAM table format. |
| `PotentialLoans.dat` + `PotentialLoans.idx` | Template/potential loan definitions used to generate available loans. DBISAM table format. |

### Documentation

| File | Contents |
|------|----------|
| `Real Lives Users Guide.pdf` | The original user guide/manual for Real Lives 2007, covering gameplay instructions, educational use, and lesson plans. |

## Files NOT Included

The following files from the original distribution are intentionally excluded:

- `RealLives.exe` — Game executable
- `UnInstall_21355.exe` — Uninstaller executable
- `Setup.log` — Installation log
- `*.tmp` — Temporary save files
- `*.lck` — Database lock files
- Other executables and runtime files

## Legal Context

Real Lives 2007 is considered abandonware. Educational Simulations, Inc. released subsequent versions (Real Lives 2010, Real Lives 2019) and the 2007 version is no longer sold or distributed by the publisher. The game has been archived on the Internet Archive under their software preservation collections.

This repository is maintained strictly for **preservation, research, and educational purposes** under the following principles:

- **No executables are distributed.** This archive contains only data files, assets, and documentation.
- **Software preservation.** The Internet Archive and similar institutions recognize the cultural and educational value of preserving software that is no longer commercially available. The U.S. Copyright Office has granted DMCA exemptions for preservation of software that is no longer reasonably available in the commercial marketplace.
- **Educational value.** Real Lives was designed as an educational tool used in classrooms worldwide. Preserving its data files allows researchers and educators to study how real-world demographic data was modeled in interactive simulations circa 2007.
- **Fair use.** Archiving data files from abandonware for non-commercial research and preservation purposes is consistent with fair use considerations, particularly where the work is no longer commercially exploited.

If you are the rights holder and have concerns about this archive, please open an issue.
