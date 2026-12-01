# FAQ

## Does it send my code or prompts anywhere?

No. There is no telemetry and no network access; everything runs locally. See [Privacy and security](Privacy-security).

## Could trimming hide something I need?

Error messages, failing tests and stack-trace edges are kept (a section heading such as `=== FAILURES ===` can be dropped), file contents are not trimmed by default, and the full text of every trim is on disk with its id and a `show` command in the marker (`token-sparen show <id>`, or the plugin's bundled CLI on a plugin-only install). See [Recovering trimmed output](Claude-Code-guide#recovering-trimmed-output).

## How much will it save me?

This documentation makes no savings claims outside the Evidence block on the [benchmarks page](Benchmarks-methodology). Measure your own sessions with `/token-sparen` (net, including recovery reads) or [replay your own transcripts](Benchmarks-methodology#measuring-it-on-your-own-sessions-offline-private).

## Why did nothing get trimmed?

Usually Python below 3.11, an old Claude Code, a content type that is not offered for trimming, or an output below 2000 tokens. See [Troubleshooting](Troubleshooting#nothing-gets-trimmed).

## Does it work in the claude.ai chat, Cowork or other agents?

No. This version supports Claude Code only ([support matrix](Support-matrix)).

## Does it work on Windows?

Hooks, where a Python 3.11 or newer is found; the statusline is not supported ([support matrix](Support-matrix)).

## Does it change my commands?

Never. A command you or the model typed is never rewritten; a guard may block a clearly unbounded call with a reason ([Guards](Mechanism-guards)).

## Which files does it write outside its own folders?

Only if you opt in: the statusline writes Claude Code's `settings.json` (with a backup and an exact restore), tool pruning writes the checkout's `.claude/settings.local.json` under strict conditions. See [Privacy and security](Privacy-security#what-it-writes-to-disk).

## Can a repository change how token-sparen behaves?

Only to make it intervene less. A project's `token-sparen.toml` is deny-by-default and environment variables can only narrow ([Configuration](Configuration#precedence)).

## Why does the learner trim less at first?

A new project starts with the lightest level and unlocks stronger ones only after the previous one has been observed enough with low regret ([Learning engine](Learning-engine)).

## How do I turn it off, or remove it?

[Turning it off](Claude-Code-guide#turning-it-off) and [Uninstall](Uninstall).

## Can I write my own compressor?

Yes: [Extending](Extending).
