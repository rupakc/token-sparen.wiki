# token-sparen

token-sparen is an open-source Claude Code plugin that can shorten long tool output and learns when that is safe enough to do. This is a **0.x preview**: nothing was trimmed in our first benchmark, and it found no measurable cost difference. Each task ran only once with token-sparen and once without it, so this does not show that cost or quality is the same ([results and limits](https://github.com/rupakc/token-sparen/blob/main/docs/reports/preview-results.md)). It can trim noisy tool output (test runs, build logs, JSON, diffs, searches) before the model sees it, never trims file contents by default, saves the full text of each trim on disk (old files are removed by default limits), blocks a few clearly unbounded commands and shows a live token meter. Everything runs locally; there is no telemetry and no network access.

## Start here

1. [Install](Install) the plugin (and, optionally, the command-line tool).
2. Check the [support matrix](Support-matrix): macOS and Linux, Claude Code only.
3. Run `/token-sparen doctor`, then see the [Claude Code guide](Claude-Code-guide) for what changes in your session.
4. Something not trimmed, or not working? [Troubleshooting](Troubleshooting).
5. Want it off? [Turning it off](Claude-Code-guide#turning-it-off) and [Uninstall](Uninstall).

## What to read

| If you want to know | Read |
|---|---|
| What it does and the vocabulary | [Concepts](Concepts) |
| How the pieces fit | [Architecture](Architecture), [Learning engine](Learning-engine) |
| One mechanism in depth | [Compression](Mechanism-compression), [Guards](Mechanism-guards), [Read de-duplication](Mechanism-read-dedupe), [Governor](Mechanism-governor), [Boundary](Mechanism-boundary), [Subagent brief](Mechanism-subagent), [Facts](Mechanism-facts), [Tool pruning](Mechanism-tool-pruning), [Loop guard](Mechanism-loop-guard), [Statusline](Mechanism-statusline) |
| Every setting | [Configuration](Configuration) |
| What is written to disk and the security model | [Privacy and security](Privacy-security) |
| How results are measured and what may be claimed | [Benchmarks and methodology](Benchmarks-methodology) |
| Writing a compressor or other extension | [Extending](Extending) |
| Upgrading | [Upgrade](Upgrade) |

## Status and roadmap

This is a 0.x preview for Claude Code. Support for other agent hosts and further ideas (an API compression proxy for clients without hooks, shared team priors, more host adapters) are listed as future work in the [design spec](https://github.com/rupakc/token-sparen/blob/400d82db176689205c058ef98c16ae5a7228205e/docs/specs/2026-11-25-token-sparen-design.md), section 15; none of it is promised for a date.

## Licence

MIT. See [LICENSE](https://github.com/rupakc/token-sparen/blob/400d82db176689205c058ef98c16ae5a7228205e/LICENSE) and [NOTICE](https://github.com/rupakc/token-sparen/blob/400d82db176689205c058ef98c16ae5a7228205e/NOTICE); security reports go through [SECURITY.md](https://github.com/rupakc/token-sparen/blob/400d82db176689205c058ef98c16ae5a7228205e/SECURITY.md); contributing is in [CONTRIBUTING.md](https://github.com/rupakc/token-sparen/blob/400d82db176689205c058ef98c16ae5a7228205e/CONTRIBUTING.md); changes are in [CHANGELOG.md](https://github.com/rupakc/token-sparen/blob/400d82db176689205c058ef98c16ae5a7228205e/CHANGELOG.md).
