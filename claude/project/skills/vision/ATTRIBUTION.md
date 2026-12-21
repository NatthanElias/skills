# Attribution

This skill adapts **vision** by kunchenguid, from [kunchenguid/vision](https://github.com/kunchenguid/vision) at commit `acf4d65`, licensed under the MIT License below. The author presents the idea in [this video](https://youtu.be/X3bhjQbxnMg).

## What changed

| Upstream | Here |
| --- | --- |
| Root `VISION.md`, or a Vision section of `STRATEGY.md` | Always `docs/VISION.md`, beside `docs/roadmap/`. The `STRATEGY.md` section mode and its consolidation step are not shipped. |
| One author's merged pull requests as evidence | The team's merge or pull request history, plus questions already answered in feature plans, roadmap decisions, and constraint records. |
| Review board on `lavish-axi` from the shipped HTML template | Rounds of up to four hypotheticals through Claude Code's `AskUserQuestion` tool. The HTML assets are not shipped. |
| Delta mode | Refresh mode, run at a phase close or when plans keep asking questions the vision should settle. |
| Approval marker `<!-- vision: author-approved DATE -->` | `<!-- vision: approved DATE by NAMES -->`, because the team owns the vision. |
| No amendment path between runs | An `## Amendments` section in the file, so feature-workflow can amend a line without loading this skill. |

## License

MIT License

Copyright (c) 2026 kunchenguid

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
