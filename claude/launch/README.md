# Launch skills

Three skills for taking a product from idea to its first customers. They are about the market, the brand and the launch. The skills for writing code sit one level up, in [`claude/`](../README.md).

| Skill | Purpose |
| --- | --- |
| [`cofounder`](cofounder/SKILL.md) | Takes a product from idea to market evidence in eight stages. You close each one. Start here. |
| [`art-direction`](art-direction/SKILL.md) | Directs whatever a customer sees or reads, in rounds of options that you choose from. |
| [`go-live`](go-live/SKILL.md) | Publishes a site, or audits one that is already online: domain, data and law, measurement, security. |

`cofounder` loads the other two when it needs them, and both also work alone. It also uses `/grill-me` from the global collection. For the build that comes after a "go", it points to `/vision` and `/generate-roadmap` from the [project collection](../project/README.md).

## Sources

The skills come from building a real product with its founder. These public skills and studies corrected or extended them in December 2026, and the text here is our own:

| Source | What we took |
| --- | --- |
| [gstack](https://github.com/garrytan/gstack), `office-hours` and `design-shotgun` | Asking for a named user first, ranking evidence, disagreeing out loud, telling versions apart by swapping headlines |
| [wondelai/skills](https://github.com/wondelai/skills), `mom-test` | A pass earns only the next small paid test, and the problem is priced with the customer's numbers |
| [Customer Commitment Validation](https://github.com/hashgraph-online/awesome-codex-plugins/tree/main/plugins/LVTD-LLC/skills) | A request that can be refused, with a date and a person |
| [murderboard](https://github.com/acost1a/murderboard) and [pm-skills](https://github.com/phuryn/pm-skills), `strategy-red-team` | "Fails if" reasons, ranked by how cheap they are to check |
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | The marks of a generated page |
| [emil-design-eng](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) | Motion judged by how often it is seen |
| [taste-skill](https://github.com/Leonxlnx/taste-skill), `brand-mark` | The symbol test at 16 pixels, without a caption |
| [marketingskills](https://github.com/coreyhaines31/marketingskills), `copywriting` | The competitor test for each line, and conditions kept beside the claim |
| [Trail of Bits skills](https://github.com/trailofbits/skills), `insecure-defaults` | Checking what happens when a setting is missing |
| [Dow et al., 2010](https://doi.org/10.1145/1879831.1879836) | Versions made in parallel beat one version refined in series |
| [AI Security Institute, 2026](https://www.aisi.gov.uk/blog/ask-dont-tell-reducing-sycophancy-in-large-language-models-2) | Models flatter less when a claim is put to them as a question |

## Install

`scripts/install_claude.py` installs these together with the global collection. See [Install](../README.md#install).

## Validate

```bash
python3 claude/writing-for-agents/scripts/check_harness.py claude claude/launch
```
