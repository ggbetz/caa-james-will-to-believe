<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: William James, "The Will to Believe"

[![ci](https://github.com/ggbetz/caa-james-will-to-believe/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-james-will-to-believe/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-james-will-to-believe)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/ggbetz-caa-james-will-to-believe-showcase-1/)

</div>

## About this repository

A comprehensive argumentation analysis of William James's essay **"The Will to Believe"** (1896), produced with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

**Source.** [`corpus/james_will-to-believe.md`](corpus/james_will-to-believe.md): the full text of the essay (about 9,000 words, sections I–X, with James's five footnotes), as printed in *The Will to Believe and Other Essays in Popular Philosophy* (1897); text from [Project Gutenberg](https://www.gutenberg.org/ebooks/26659). <!-- TODO: verify source link -->

**What's in the essay.** Delivered as an address to the Philosophical Clubs of Yale and Brown, the essay is "a defence of our right to adopt a believing attitude in religious matters, in spite of the fact that our merely logical intellect may not have been coerced." James distinguishes options that are live or dead, forced or avoidable, momentous or trivial, and defends the thesis that "our passional nature not only lawfully may, but must, decide an option between propositions, whenever it is a genuine option that cannot by its nature be decided on intellectual grounds." Along the way he criticizes Pascal's wager, takes on the evidentialism of W. K. Clifford ("it is wrong always, everywhere, and for every one, to believe anything upon insufficient evidence") and T. H. Huxley, contrasts the two duties "we must know the truth; and we must avoid error", argues that in moral and social questions faith in a fact can help create the fact, and applies all this to the religious hypothesis. Unlike a debate synopsis, the text is a single continuous argument with its opponents' positions embedded in it, so the agents have to separate James's own reasoning from the views he reports and rejects.

**Setup.** Template defaults: the *systematic* profile in [`work/spec.md`](work/spec.md), with model configuration in `models.local.yaml` (gitignored). Results go to [`work/`](work/) as described under [Check the results](#7-check-the-results) below.

**Results.** Complete: `just all-validate` passes (13 checks, 0 errors) and all milestones M0–M7 in [`work/plan.md`](work/plan.md) are closed. The essay is [annotated](work/annotations/james_will-to-believe.yml) in 12 sections with 43 spans (22 arguments, 21 claims; 79% of the text covered). The [argument map](work/reconstructions/map.argdown) has 26 arguments and 40 claims. Its main component organizes James's case around `[James's Thesis]` and its application, `[Right to believe]`, against `[Clifford's Evidentialism]`: sceptical abstention is itself a passional option of risk, Clifford's preference for avoiding error is itself passional, moral questions and self-verifying personal faith cannot wait for evidence, and the religious hypothesis is a genuine option. 23 of the 26 arguments are [reconstructed](work/reconstructions/arguments/) as premise–conclusion structures grounding every map edge. Two of them, the thesis argument (Leaving open is a passional decision) and its application to the religious case (Right to believe on live options), are formalized and checked for validity with Z3. Four RFCs record the interpretive decisions: the role of the §V–VI anti-absolutism material ([RFC 0001](work/rfcs/0001-positioning-status-of-the-v-vi-anti-absolutism-material.md)), Pascal's wager mapped but not reconstructed ([RFC 0002](work/rfcs/0002-pascal-s-wager-mapped-but-not-reconstructed.md)), the reading of "forced option" ([RFC 0003](work/rfcs/0003-reading-of-forced-option-logical-taxonomy-vs-stake-cost.md)) and implicit normative bridge premises ([RFC 0004](work/rfcs/0004-implicit-normative-bridge-premises-and-the-deontic-conflict-attack.md)). The run took one unattended session (56 agent sessions, 2.5 hours, GLM Flash via the Hugging Face router); logs are in [`runs/`](runs/). Known weaknesses: the map is not fully connected. Four clusters stand apart from the core (Pascal's wager and liveness, §I–II; the impotence of the will, §II; the anti-absolutism argument, §VI; the empiricist theory of knowledge, §VI), along with five isolated positioning nodes; only two arguments are formalized; and half of the map's claims are not anchored in the annotations.

[![Argument map of "The Will to Believe"](docs/assets/argument-map.png)](docs/assets/argument-map.png)

*Argument map rendered from [`work/reconstructions/map.argdown`](work/reconstructions/map.argdown) alone, not merged with the reconstructions in `main.argdown`. Dark nodes are arguments, white nodes claims; green arrows are supports, red arrows attacks. Click to enlarge.*

**Licence note.** The essay (first published 1896) is in the public domain; the corpus text is not covered by this repository's AGPL-3.0 licence.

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
