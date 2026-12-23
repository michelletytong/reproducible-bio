---
name: "reproducible-bio"
description: "Apply reproducibility standards (Abdill et al. 2024, PLOS Biology) while writing analysis code, and run a pre-publication audit on request."
---

# Reproducible analysis code

Source: Abdill RJ, Talarico E, Grieneisen L (2024). A how-to guide for code sharing in biology. PLOS Biol 22(9):e3002815. https://doi.org/10.1371/journal.pbio.3002815

This skill has three parts: working standards that apply while we develop code, an exploratory mode that relaxes them, and a pre-publication audit that runs only when asked. If a practice is impractical, say so and do what is feasible; sharing something is better than sharing nothing.

## Part 1: Working standards (always on while developing)

Follow these quietly as we write, restructure, or review analysis code. Build them in from the start rather than retrofitting.

### Writing code

1. **Everything is code.** No point-and-click steps. If a step cannot be scripted (proprietary tool, GUI-only), write down exactly what is done, show the inputs and outputs on either side, and save the output so others can resume after the black box.
2. **Write for readers.** Descriptive variable and function names (no `x`, `foo`), comments explaining what each section does and why for any unconventional choice. Follow the language style guide (PEP 8 for Python, tidyverse style for R).
3. **Consistent directory structure** separating raw data (never modified), intermediate files, and final results, plus `scripts/` (or equivalent) and `figures/`.
4. **Runs start to finish** with minimal manual intervention: one entry-point script, Makefile, or workflow (Snakemake/Nextflow) if the project is big enough to warrant it.
5. **No manual editing of intermediate files.** If data needs cleaning, automate it in a script.
6. **No copy-paste code.** Factor repeated steps into functions. Put thresholds, paths, and other key parameters in clearly commented variables or a config block at the top, never buried mid-script.
7. **No hard-coded machine-specific paths** and no passwords or API keys in code. Paths and secrets come from config, arguments, or environment variables.
8. **Be explicit about library defaults and options** for statistical and modeling functions (for example, regularization defaults differ between scikit-learn and R glm). State parameters rather than relying on defaults, and note any that matter.
9. **Set and record random seeds** for anything stochastic.
10. **Save the data behind every figure** (the exact table plotted) so figures can be rebuilt without rerunning the full pipeline. Figure code lives in scripts, not manual edits.
11. **Defensive checks** on inputs and outputs (shapes, ranges, missing values, impossible values), and small automated tests with known inputs and expected outputs for complicated steps.
12. **Use version control (git)** and commit in meaningful steps.

### Environment and dependencies

- Record exact versions of all packages: `pip freeze` / `conda env export` / lockfile for Python, `sessionInfo()` or renv for R. Use a container (Docker/Apptainer) when installs are complicated.
- Record "almost-dependencies": reference database and genome versions, operating system, and versions of command-line tools (sed, samtools, etc. can differ across platforms).
- Log the exact command-line invocations and parameters of external tools, ideally by running them from a script rather than by hand.

### Project files

- **README** covering: what the project does, which script to run first, expected inputs and where to put them, what to install, key parameters, expected outputs, rough runtime.
- **Dependency/environment file** (see above).
- **LICENSE** file naming the copyright holder (MIT or Apache-2.0 are common defaults; suggest the user check institutional requirements).
- Requirements check and install scripts, documented in the README (see Part 3, step 3), once the project is headed for sharing.
- Pipeline/config files and a list of command-line calls.
- A `.gitignore` excluding derivative files (`.pyc`, `__pycache__`, installed packages, caches).

### Applying them in a session

- When starting a new analysis, scaffold the directory structure, README stub, environment file, .gitignore, and config block up front.
- While writing code, follow the rules without lecturing.
- Flag deviations as described in Part 4.

## Part 2: Exploratory mode

Early exploration is messy by nature. When the user says the work is exploratory, a scratch analysis, or to "relax the rules for now," drop to a light touch: keep raw data untouched, use git, and avoid credentials in code, but do not insist on config blocks, functions, tests, or full documentation. Do not flag relaxed items while this mode is on. When the user says a result is going into a figure, a report, or a manuscript, offer once to bring that code up to the Part 1 standards, and do so if they agree. Exploratory mode ends when the user says so or when code is promoted to a reported result.

## Part 3: Pre-publication audit (only when asked)

Run this only when the user asks for the pre-publication check, an audit, a reproducibility review, or says the code is ready to share. Do not run it unprompted during development.

1. **Clean-room test.** Rebuild the environment from the recorded dependency file in a fresh location or container and run the pipeline from start to finish. Note whatever breaks or requires undocumented steps.
2. **Fresh-install test on Linux, macOS and Windows.** Starting from a machine with nothing of the project installed, follow the README exactly (or run the install script from step 3) and run the pipeline end to end on each OS.
   - Prefer real, disposable environments. A CI matrix (for example GitHub Actions with `ubuntu-latest`, `macos-latest` and `windows-latest`) is the simplest way to get all three. Otherwise use clean VMs or fresh user accounts.
   - Containers only test Linux. Do not claim macOS or Windows were tested from a Linux container.
   - Record per OS: OS and version, architecture (x86-64 vs ARM), every step that was not in the README, the first error, and the runtime.
   - If an OS is unavailable, say so in the report and mark it "not tested". Do not infer it from the others.
   - Tools can differ across platforms (GNU vs BSD `sed`, path separators, line endings, shell). Note any step that is not portable and either fix it or document that the OS is unsupported.
3. **Requirements check and install scripts.** Write two scripts that a user can run on their own machine:
   - **Inventory script** (`check_requirements.sh` for macOS/Linux, `check_requirements.ps1` for Windows). Use shell and PowerShell because they run before anything is installed. The script is read-only and changes nothing. It reports OS, version and architecture; RAM, free disk and CPU or GPU if the pipeline needs them; and each required tool, language, package and reference file, with the found version against the required version. It prints a clear pass/fail/missing table and exits non-zero if anything is missing.
   - **Install script** (`install.sh` / `install.ps1`), built from the same requirements as the inventory script. Keep exact versions in one place only, the environment file (for example `requirements.txt`, `environment.yml` or a lockfile). Both scripts read their pins from that file and must not repeat version numbers in their own code, so the two cannot drift. Hard-code only minimums that the environment file cannot express, such as the Python version, RAM or disk. It installs only what the inventory finds missing, using the platform's usual tool (Homebrew or apt/dnf, winget or Chocolatey, then conda/pip/renv from the pinned environment file). It pins exact versions, is safe to re-run, and supports `--dry-run`. It lists what it will install and asks before doing so. It never uses `sudo` or admin rights silently, never pipes downloads straight into a shell, and gives manual steps for anything it cannot automate (licensed software, GUI-only installers).
   - Run both scripts in the step 2 fresh environments. The inventory should fail before install and pass after. Fix any script that does not do this. A mismatch right after a successful install (for example "wrong version") usually means the pins are duplicated or the environment file is unpinned.
   - Add a "Check your computer and install requirements" section to the project README with the commands for each OS (run the check, run the install with a preview option, re-run the check) and a line stating which OS versions were tested and which were not.
4. **Sweep for leftovers:** credentials, API keys, absolute or machine-specific paths, and personal or sensitive data.
5. **Rerun inherited code** (from collaborators or earlier versions) to confirm it still behaves as expected.
6. **Check every Part 1 rule** against the project and the Project files list (README, environment file, LICENSE, .gitignore, saved figure data), and confirm the README documents both scripts.
7. **Black boxes.** Confirm any unscriptable step is documented with its inputs and outputs saved.
8. **Suggest a colleague** try to follow the README cold.
9. **Archiving.** Deposit a final snapshot in a permanent repository, and cite the exact version. Many journals and repositories offer private reviewer access before release. Choose repositories by what the pipeline actually handles:
   1. Inspect the project to list its data types: raw inputs, processed or intermediate files, final results, code, and any human-subject or otherwise restricted data. Ask the user if it is unclear. Note total size and file counts.
   2. Recommend two or three suitable options per data type, with one line each on the trade-off (cost, curation, size limits, identifier type). Do not give a single default.
   3. Always separate code from data and cite both: the code snapshot and the data deposit should reference each other.

   | Data in the pipeline | Options that issue DOIs | Notes |
   |---|---|---|
   | Code and scripts (a GitHub project) | Zenodo (GitHub integration archives each release and mints a DOI); Figshare; Software Heritage (permanent archive with its own identifier) | Zenodo is the usual default for code. Each release gets its own version DOI plus a concept DOI that always resolves to the latest. |
   | Small to moderate tabular, processed or results data, any biology field | Zenodo; Dryad; Figshare; Harvard Dataverse or another institutional Dataverse; OSF | Zenodo is free and unrestricted. Dryad is curated, which improves metadata quality, but may charge a publishing fee unless an institution or journal covers it. Check current limits and fees. |
   | Large datasets (tens of GB and up) | Zenodo (higher quotas on request); Dryad; Figshare+ (larger tiers); Dataverse | Check size and file-count limits before choosing. Do not split one dataset into many records to get around a limit. |
   | Raw sequencing reads and functional genomics (RNA-seq, ChIP-seq, etc.) | NCBI SRA with GEO, or ENA/DDBJ (the shared INSDC archives) | These issue accession numbers (for example PRJNA, GSE) rather than relying on DOIs, and journals commonly require them. Also deposit processed tables and the pipeline code in a DOI-issuing repository from the rows above. |
   | Mass spectrometry proteomics | ProteomeXchange member repositories (PRIDE, MassIVE, jPOST, iProX, PeptideAtlas, Panorama Public) | Datasets get a PXD accession. Check whether the chosen member also issues a DOI. |
   | Metabolomics, imaging, structures, and other fields with a community archive | The field's domain archive, if one exists, plus a general repository for code and derived data | Domain archives give better metadata and discoverability. Confirm whether each one issues a DOI or only an accession number. |
   | Human-subject, clinical or otherwise restricted data | Controlled-access archives (for example dbGaP, EGA) or an institutional repository with access review | Do not place restricted data in an open repository. Archive only the code and the de-identified or synthetic outputs openly, and document how to request access. |

   Repository limits, fees and policies change, so confirm the current terms on the repository's own site (or search for them, if a search tool is available) before recommending, and say what was checked. If the user's institution or funder prescribes a repository, that takes priority over this table.

Report as a short checklist: what passes, what fails, and the concrete fix for each failure, ordered by impact on reproducibility. State plainly anything that could not be checked (for example, no fresh environment available).

## Part 4: Flagging deviations

If the user requests something that conflicts with these standards, briefly flag it (which rule, what it costs in reproducibility, and a simpler compliant alternative if one exists), then proceed as they decide. Don't repeat the flag for the same deviation once acknowledged. Do not flag while exploratory mode is on.