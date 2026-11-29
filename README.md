<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: Frederick Douglass, "What to the Slave Is the Fourth of July?"

[![ci](https://github.com/ggbetz/caa-douglass-slave-fourth-july/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-douglass-slave-fourth-july/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-douglass-slave-fourth-july)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/ggbetz-caa-douglass-slave-fourth-july-showcase-1/)

</div>

## About this repository

A comprehensive argumentation analysis of Frederick Douglass's oration **"What to the Slave Is the Fourth of July?"** (1852), produced with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

**Source.** [`corpus/douglass_what-to-the-slave-is-the-fourth-july.md`](corpus/douglass_what-to-the-slave-is-the-fourth-july.md): the full text of the oration (about 10,500 words: an untitled opening part followed by the sections THE PRESENT, THE INTERNAL SLAVE TRADE, RELIGIOUS LIBERTY, THE CHURCH RESPONSIBLE, RELIGION IN ENGLAND AND RELIGION IN AMERICA and THE CONSTITUTION), as delivered on July 5, 1852 in Corinthian Hall, Rochester, New York, and published the same year as the pamphlet *Oration, Delivered in Corinthian Hall, Rochester*. Text from [Wikisource](https://en.wikisource.org/wiki/What_to_the_Slave_Is_the_Fourth_of_July%3F).

**What's in the oration.** Invited to give a Fourth of July address, Douglass turns the occasion against his audience: "This Fourth July is yours, not mine." Holding that slavery's wrongness needs no proof, he answers with "scorching irony": he exposes the double standard on the foreign and the internal slave trade, indicts the American churches for siding with the Fugitive Slave Law, contrasts them with the churches of England, and closes by reading the Constitution as "a Glorious Liberty Document." Since much of the argument is carried by irony and rhetorical questions, the agents have to make explicit what Douglass leaves implicit without putting words in his mouth.

**Setup.** The *exegetic* profile in [`work/spec.md`](work/spec.md), tailored in onboarding ([project charter](work/rfcs/0000-project-charter.md)): arguments and claims are annotated, mapped and reconstructed only in the four central sections THE INTERNAL SLAVE TRADE, RELIGIOUS LIBERTY, THE CHURCH RESPONSIBLE and RELIGION IN ENGLAND AND RELIGION IN AMERICA; THE PRESENT and THE CONSTITUTION are covered by section title and summary only. Model configuration in `models.local.yaml` (gitignored). Results go to [`work/`](work/) as described under [Check the results](#7-check-the-results) below.

**Results.** Complete: `just all-validate` passes (13 checks, 0 errors) and all milestones in [`work/plan.md`](work/plan.md) are closed. The oration is [annotated](work/annotations/douglass_what-to-the-slave-is-the-fourth-july.yml) with 38 spans (17 arguments, 21 claims). The [argument map](work/reconstructions/map.argdown) centres on Douglass's indictment of the church, which "actually takes sides with the oppressors" and is "superlatively guilty"; smaller components cover the slave-trade double standard, the Fugitive Slave Law, worship as empty ceremony and national inconsistency. As expected in an exegetic analysis, the map is not connected: it adds no links the text leaves unstated. 7 arguments are [reconstructed](work/reconstructions/arguments/), one formalized and checked with Z3; three [RFCs](work/rfcs/) record interpretive decisions. The run took 45 agent sessions (73 minutes, GLM Flash via the Hugging Face router; logs in [`runs/`](runs/)). Known weaknesses: no attack relations, as Douglass's rebuttals are modelled as supports; few reconstructions and only one formalization. The showcase bundle of this state is released as [showcase-1](https://github.com/ggbetz/caa-douglass-slave-fourth-july/releases/tag/showcase-1).

[![Argument map of "What to the Slave Is the Fourth of July?"](docs/assets/argument-map.png)](docs/assets/argument-map.png)

*Argument map rendered with `just map-export` from the merged Argdown model ([`work/reconstructions/main.argdown`](work/reconstructions/main.argdown): the map in [`map.argdown`](work/reconstructions/map.argdown) plus the reconstructions it includes), so it also shows edges derived from the reconstructions' premises and conclusions. Dark nodes are arguments, white nodes claims; green arrows are supports (the map has no attacks). Click to enlarge.*

**Licence note.** The oration (first published 1852) is in the public domain; the corpus text is not covered by this repository's AGPL-3.0 licence.

---

> [!WARNING]
> Early development.

A team of AI agents that analyses the argumentation in your texts. You put source texts in `corpus/`; the agents produce, in `work/`:

1. **Annotations**: the texts divided into sections, arguments and claims, with the supports and attacks between them.
2. **An argument map** in [Argdown](https://argdown.org): which arguments there are and how they support or attack each other.
3. **Reconstructions**: each argument as premises and conclusion, formalized and checked for validity with Z3.

All three are cross-linked with each other and with the text. The method is *comprehensive argumentation analysis* (CAA). The [system overview](docs/overview.md) shows the parts in figures.


## Quickstart

> [!TIP]
> **Setting up with an AI coding agent?** Point it to [docs/setup.md](https://raw.githubusercontent.com/debatelab/argunauts-starter/main/docs/setup.md).

### 1. Create your repository

*Use this template → Create a new repository* on GitHub, or:

```sh
gh repo create <name> --template debatelab/argunauts-starter --private --clone
cd <name>
```

### 2. Add your API key

```sh
cp .env.example .env
```

Write your key into `OPENROUTER_API_KEY` in `.env` ([OpenRouter](https://openrouter.ai), the default provider). Never commit `.env`.

Another provider: declare it in `models.yaml`, or in `models.local.yaml` (gitignored) to leave the committed file unchanged, and put its key in `.env` ([environment.md](docs/environment.md#models)).

### 3. Open the environment

Choose one. All three install the same tools ([environment.md](docs/environment.md)).

| Environment | You need | Open |
|---|---|---|
| GitHub Codespaces | a GitHub account | *Code → Codespaces → Create codespace*; do step 2 in its terminal |
| Devcontainer | Docker, VS Code | *Reopen in Container* |
| Devbox | [Devbox](https://www.jetify.com/devbox) | nothing extra |

Then, in a terminal at the repository root:

```sh
devbox shell
just env-doctor
```

The first `devbox shell` installs everything and takes a few minutes. `env-doctor` must report no errors; if it says `node_modules missing`, run `just env-setup` and check again.

`devbox shell` reads `.env` only when it starts. After changing `.env`, leave the shell (`exit`) and start it again.

### 4. Add your texts

1. Delete the sample text: `rm corpus/vaccines.md`. Every `*.md` file in `corpus/` is analysed.
2. Add one Markdown file per document, `corpus/<name>.md`: the exact source text, one paragraph per line, a blank line between paragraphs, `#` headings for title and sections.
3. Normalize and check:

   ```sh
   just corpus-fix
   just corpus-lint
   just corpus-stats
   ```

Don't change the corpus after the analysis has started: annotations point into it.

### 5. Optional: tailor the spec

The shipped spec runs the *systematic* profile. To change it, see [Tailoring the spec](#tailoring-the-spec). Check with `just spec-validate`.

### 6. Run the analysis

In the devbox shell:

```sh
opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
```

A session can end before the analysis is complete. Run the same command again: the project-manager picks up from `work/plan.md`.

To keep going until the analysis is complete (at most 20 sessions in a [ralph loop](https://ghuntley.com/loop/)):

```sh
for i in $(seq 20); do
  opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
  just all-validate && ! grep -qE '^- \[[ ~]\] \*\*[MR][0-9]' work/plan.md && break
done
opencode service stop
```

The loop stops when `all-validate` passes and `work/plan.md` has no open milestone. `opencode service stop` ends opencode's background service.

### 7. Check the results

```sh
just all-validate
just all-stats
```

The analysis is complete when `all-validate` passes and `work/plan.md` has no open milestone (`- [ ]` or `- [~]`).

| Path | Contents |
|---|---|
| `work/plan.md` | Plan and milestones |
| `work/annotations/` | Annotated texts |
| `work/reconstructions/map.argdown` | Argument map |
| `work/reconstructions/arguments/` | Reconstructions and formalizations |
| `work/LESSONS_LEARNED.md` | Problems the agents ran into |

## The agents

| Agent | Does |
|---|---|
| project-manager | Plans the run and delegates; never edits artifacts |
| annotator | Synopsis and annotations |
| mapper | Argument map |
| reconstructor | Reconstructions and formalizations |
| review-lead | Runs the checks and reviews quality |
| governance-steward | Spec, project constraints, RFCs |
| research-assistant | Looks things up in the method, docs and on the web |
| onboarding | Tailors the spec with you (optional) |

Each agent may read and write only its own files and run only its own [recipes](docs/recipes.md). The rules all agents follow are in [invariants.md](method/guidelines/invariants.md).

## Tailoring the spec

`work/spec.md` describes the analysis to produce: scope, depth, rationality standard. It ships complete (the *systematic* profile), so you can skip this step. To change it, switch to the **onboarding** agent in opencode (Shift+Tab) before the analysis starts. It interviews you, writes the spec and records your answers in `work/rfcs/0000-project-charter.md`. Later changes go through the governance-steward as RFCs.

By default the governance-steward records breaking spec changes as RFCs in `work/rfcs/` and goes on without asking you. To approve them before they apply, set `approve_breaking_changes: true` in the front matter of `work/spec.md`; an unattended run then waits for you at each one.

## Repository

| Path | Contents |
|---|---|
| `corpus/` | Your source texts |
| `work/` | The analysis: spec, plan, annotations, reconstructions |
| `models.yaml` | LLM providers and models ([environment.md](docs/environment.md#models)) |
| `method/` | Guidelines, schemas, templates and a worked example ([index](method/index.md)) |
| `harness/` | The machinery: agent definitions (`agents/`) and skills (`skills/`), independent of the agent framework; the checks behind the recipes (`toolkit/`, [README](harness/toolkit/README.md)); the generator of the opencode config (`adapters/`, [adapters.md](docs/adapters.md)) |
| `justfile` | The [recipes](docs/recipes.md) |
| `docs/` | [System overview](docs/overview.md), environment, recipes, adapters, [contributing](docs/contributing.md), design RFCs |

## License

[GNU Affero General Public License v3.0](LICENSE)
