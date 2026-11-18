<p align="center"><img src="assets/brand/marketinghub-horizontal-fundo-rosa.png" width="620" alt="Marketing Hub — official logo on solid pink background"></p>

# Brand-voice guidance for social content

Marketing Hub helps organize a voice card from writing samples and use that context for social posts, revisions, short-video scripts and replies.

**[Português](README.md) · [Portable prompt](prompts/marketinghub-universal.md) · [Choose a download](#choose-the-right-download) · [Official release](https://github.com/paulopizzatto-del/marketing-hub/releases/latest)**

## Choose the right download

For the current [official v2.4.2 release](https://github.com/paulopizzatto-del/marketing-hub/releases/tag/v2.4.2), choose:

- **Import the plugin in a compatible environment:** [marketing-hub-plugin.zip](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/marketing-hub-plugin.zip). Import options depend on the platform; this ZIP is not an approval or listing in a plugin directory.
- **Install the skill with the included installer:** [marketing-hub-repository.zip](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/marketing-hub-repository.zip); extract it, then follow the [installation guide](docs/instalacao.md#2-skill-nativa-ambientes-de-agente).
- **Get only the skill files:** [skill.zip](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/skill.zip); it contains a `marketinghub/` folder. See the guide for platform paths.
- **Verify file integrity (optional):** [SHA256SUMS.txt](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/SHA256SUMS.txt).

For a quick trial, no ZIP is needed: copy the [portable prompt](prompts/marketinghub-universal.md). The Studio is a local HTML file, not an online demo; see the [download steps](docs/instalacao.md#studio-local-arquivo-html).

## Language status

This is an English introduction to a **primarily Brazilian-Portuguese instruction set**. The assistant is instructed to use the language of your message and the requested content language. This is not evidence of native English support or evaluated quality in other languages. No Mandarin pack is being released in this correction.

## Start with the prompt

Copy the portable prompt into a text assistant. Describe the brand, audience and task. To calibrate a voice, provide three approved writing samples and request a reusable Markdown voice card. A single caption does not require a profile or JSON.

## What it covers

Voice cards; writing and revision; content planning; short videos; visual briefs; community/profile content; supplied-metrics analysis. Compatible agent clients can use the lean skill package; see [installation](docs/instalacao.md) and [compatibility](docs/compatibilidade.md).

## Evidence and limits

We have not measured whether Marketing Hub improves writing compared with a competent model given the same brief and samples. [The planned pilot](evaluation/pilot-144/PLAN.md) is separate from software tests. Authored fixtures are internal contract tests, not model-generated benchmark results. The toolkit does not automatically publish, access accounts or persist brand context between chats.

## Contributions and assets

Read [CONTRIBUTING](CONTRIBUTING.md), [SECURITY](SECURITY.md) and [the correction map](docs/revisao-2.3.2.md). Software and documentation are MIT; original-method credits are retained in [NOTICE](NOTICE.md).

Project graphics were supplied by the owner, created with AI assistance under the owner's direction, and preserved byte-for-byte during packaging. Earlier promotional graphics have been retired, not redrawn. Brand assets have [separate terms](BRAND-ASSETS-LICENSE.md).


## What changed in 2.4.0

The Portuguese-first v2.4 release introduces strategy-first editorial workflows, evidence/claims review, UX writing, an offline briefing studio (`docs/studio.html`) and a separate 50-brand research laboratory (`evaluation/lab50/`). No real 50-brand benchmark outcomes have been collected, and no editorial superiority claim is supported yet. The release includes a study design, not completed study outcomes.

**Maintenance update 2.4.2:** The public README now explains how to download and open Studio locally; GitHub Pages is not yet enabled. Portuguese copy and validator messages were previously proofread. No experimental results were added.
