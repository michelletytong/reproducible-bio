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
2. **Sweep for leftovers:** credentials, API keys, absolute or machine-specific paths, and personal or sensitive data.
3. **Rerun inherited code** (from collaborators or earlier versions) to confirm it still behaves as expected.
4. **Check every Part 1 rule** against the project and the Project files list (README, environment file, LICENSE, .gitignore, saved figure data).
5. **Black boxes.** Confirm any unscriptable step is documented with its inputs and outputs saved.
6. **Suggest a colleague** try to follow the README cold.
7. **Archiving.** Deposit a final snapshot in a permanent repository that mints DOIs (for example Zenodo, which can link to GitHub), and cite the version. Many journals and repositories offer private reviewer access before release.

Report as a short checklist: what passes, what fails, and the concrete fix for each failure, ordered by impact on reproducibility. State plainly anything that could not be checked (for example, no fresh environment available).

## Part 4: Flagging deviations

If the user requests something that conflicts with these standards, briefly flag it (which rule, what it costs in reproducibility, and a simpler compliant alternative if one exists), then proceed as they decide. Don't repeat the flag for the same deviation once acknowledged. Do not flag while exploratory mode is on.