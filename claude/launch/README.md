# Launch skills

Three skills for taking a product from idea to its first customers. They are about the market, the brand and the launch. The skills for writing code sit one level up, in [`claude/`](../README.md).

| Skill | Purpose |
| --- | --- |
| [`cofounder`](cofounder/SKILL.md) | Takes a product from idea to market evidence in eight stages. You close each one. Start here. |
| [`art-direction`](art-direction/SKILL.md) | Directs whatever a customer sees or reads, in rounds of options that you choose from. |
| [`go-live`](go-live/SKILL.md) | Publishes a site, or audits one that is already online: domain, data and law, measurement, security. |

`cofounder` loads the other two when it needs them, and both also work alone. It also uses `/grill-me` from the global collection. For the build that comes after a "go", it points to `/vision` and `/generate-roadmap` from the [project collection](../project/README.md).

## Install

`scripts/install_claude.py` installs these together with the global collection. See [Install](../README.md#install).

## Validate

```bash
python3 claude/writing-for-agents/scripts/check_harness.py claude claude/launch
```
