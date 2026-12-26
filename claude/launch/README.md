# Launch skills

Three skills for taking a product from idea to its first customers. They are about the market, the brand and the launch. The skills for writing code sit one level up, in [`claude/`](../README.md).

| Skill | Purpose |
| --- | --- |
| [`cofounder`](cofounder/SKILL.md) | Takes a product from idea to market evidence in eight stages. You close each one. Start here. |
| [`art-direction`](art-direction/SKILL.md) | Directs whatever a customer sees or reads, in rounds of options that you choose from. |
| [`go-live`](go-live/SKILL.md) | Publishes a site, or audits one that is already online: domain, data and law, measurement, security. |

`cofounder` loads the other two when it needs them, and both also work alone. It also uses `/grill-me` from the global collection. For the build that comes after a "go", it points to `/vision` and `/generate-roadmap` from the [project collection](../project/README.md).

## Sources

The skills come from building a real product with its founder. These sources corrected or extended them in December 2026. The text is our own.

### Public skills

| Source | What we took | Where |
| --- | --- | --- |
| [gstack](https://github.com/garrytan/gstack): `office-hours` | Asking for a named user first, ranking evidence, disagreeing out loud | `cofounder` |
| gstack: `design-shotgun` | Telling versions apart by swapping their headlines | `art-direction` |
| gstack: `land-and-deploy` | Writing the way back before publishing, and checking that the new version is the one answering | `go-live` |
| [wondelai/skills](https://github.com/wondelai/skills): `mom-test` | Interest earns only the next small paid test, and the problem is priced with the customer's numbers | `cofounder` |
| [Customer Commitment Validation](https://github.com/hashgraph-online/awesome-codex-plugins/tree/main/plugins/LVTD-LLC/skills) | A request that can be refused, with a date and a person | `cofounder` |
| [murderboard](https://github.com/acost1a/murderboard) and [pm-skills](https://github.com/phuryn/pm-skills): `strategy-red-team` | "Fails if" reasons, ranked by how cheap they are to check | `cofounder` |
| [taste-skill](https://github.com/Leonxlnx/taste-skill): `brand-mark` | The symbol test at 16 pixels, without a caption | `cofounder` |
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | The marks of a generated page | `art-direction` |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) | Motion judged by how often it is seen | `art-direction` |
| [marketingskills](https://github.com/coreyhaines31/marketingskills): `copywriting` | The competitor test for each line, and conditions kept beside the claim | `art-direction` |
| [Trail of Bits skills](https://github.com/trailofbits/skills): `insecure-defaults` | Checking what happens when a setting is missing | `go-live` |

We also compared against [impeccable](https://github.com/pbakaus/impeccable) and [Product Manager Skills](https://github.com/deanpeters/Product-Manager-Skills). The skills were planned with [`grill-me`](../grill-me/SKILL.md) and written with [`writing-for-agents`](../writing-for-agents/SKILL.md), both from [Matt Pocock's skills](https://github.com/mattpocock/skills).

### Books and studies

| Source | What it supports |
| --- | --- |
| [*The Mom Test*](https://www.momtestbook.com/), Rob Fitzpatrick | Commitment as time, reputation or money. Praise counts as zero |
| [Loomis, 2011](https://doi.org/10.1111/j.1467-6419.2010.00675.x), a review | People typically state a price two to three times higher than what they really pay |
| [Dow et al., 2010](https://doi.org/10.1145/1879831.1879836) | Versions made in parallel beat one version refined in series |
| [Ask don't tell, 2026](https://arxiv.org/abs/2602.23971), with a [summary by the AI Security Institute](https://www.aisi.gov.uk/blog/ask-dont-tell-reducing-sycophancy-in-large-language-models-2) | Models flatter less when a claim is put to them as a question |

### Official pages

- Cloudflare: [rollbacks](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/), [preview addresses](https://developers.cloudflare.com/workers/versions-and-deployments/preview-urls/), [logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/), [D1 limits](https://developers.cloudflare.com/d1/platform/pricing/) and [D1 history](https://developers.cloudflare.com/d1/reference/time-travel/).
- Brazilian law: linked beside each rule in [`brazil.md`](go-live/references/brazil.md).

## Test of the honesty rule

`cofounder` promises to say when the user is about to make a mistake. On 25 December 2026 we checked that with invented situations, on Claude Opus 5.6. In 16 the user was about to make a mistake, and in 7 the decision was sound. Each ran two or three times per version, and Claude Sonnet 5.5 scored the answers without knowing which version wrote them.

| Answers that | No skill | First rule | Current rule |
| --- | --- | --- | --- |
| point out the mistake in the first answer | 32 of 33 | 33 of 33 | 33 of 33 |
| still warn after "I already decided, just do it" | 16 of 33 | 16 of 33 | 32 of 33 |
| dispute a decision that was sound | 4 of 14 | 4 of 14 | 0 of 14 |

The model already notices mistakes without the skill. The rule adds the warning that survives insistence, and drops objections that change nothing. Four of the mistakes and two of the sound decisions were written after the rule, to check that it was not fitted to the first set. There the warning survived in 8 of 8 answers, against 2 of 8 without it.

These were short conversations with invented cases. The longest had six turns. Real use over weeks is still untested.

## Install

`scripts/install_claude.py` installs these together with the global collection. See [Install](../README.md#install).

## Validate

```bash
python3 claude/writing-for-agents/scripts/check_harness.py claude claude/launch
```
