# reproducible-bio

A Claude skill that applies reproducibility standards while you write biology analysis code, and runs a pre-publication audit on request. It is based on:

> Abdill RJ, Talarico E, Grieneisen L (2024). A how-to guide for code sharing in biology. *PLOS Biology* 22(9):e3002815. https://doi.org/10.1371/journal.pbio.3002815

## What it does

- **Working standards (always on while developing):** scripted steps, a clean directory layout, config blocks, no hard-coded paths or secrets, explicit library options, recorded random seeds, saved figure data, defensive checks, git, recorded environments, and README/LICENSE/.gitignore scaffolding.
- **Exploratory mode:** say the work is exploratory and the rules relax to a light touch. The skill offers once to tighten up code that is headed into a figure, report, or manuscript.
- **Pre-publication audit (only when asked):** clean-room rebuild and run, fresh-install tests on Linux, macOS and Windows, generated scripts that inventory a user's computer against the requirements and install whatever is missing (with README instructions), sweep for credentials and absolute paths, a check against every working standard, and archiving advice (repository options chosen by data type, such as Zenodo, Dryad, or SRA/GEO).
- **Deviation flags:** if you ask for something that conflicts with a standard, it flags it once and then follows your decision.

The full instructions are in [`skills/reproducible-bio/SKILL.md`](skills/reproducible-bio/SKILL.md).

## Install

### Claude Code (plugin, recommended)

```
/plugin marketplace add michelletytong/reproducible-bio
/plugin install reproducible-bio@reproducible-bio
```

Update later with `/plugin marketplace update`.

### Claude Code (manual copy)

Copy the skill folder into your skills directory.

For all your projects:

```bash
git clone https://github.com/michelletytong/reproducible-bio.git
cp -r reproducible-bio/skills/reproducible-bio ~/.claude/skills/
```

For a single project (so everyone on it gets the skill):

```bash
cp -r reproducible-bio/skills/reproducible-bio <your-project>/.claude/skills/
```

### Claude app

Download this repo as a zip from GitHub, then zip the `skills/reproducible-bio/` folder (with `SKILL.md` at its top level) as `reproducible-bio.skill` and add it as a skill. You can do this if your organization's settings allow it. A prebuilt `.skill` file may also be attached to this repo's releases.

## Use

Once installed, the skill applies while you write analysis code. To run the audit, ask for a "pre-publication check", an "audit", or a "reproducibility review". To relax the rules, say the work is exploratory.

## License

MIT. See [LICENSE](LICENSE).
