# DeepSeek Harness

English | [中文](README.zh.md)

DeepSeek Harness (`dsh`) is an open-source agent harness developed by [DeepSeek AI](https://deepseek.com).

It is built on an **everything-is-a-plugin** architecture and powered by [Cordis](https://github.com/cordiverse/cordis), whose design is described in [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512).

Documentation: [https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

# Important Patch(zenzawa)

- to push without triggering pre push `git push --no-verify origin master`

## minimal mode

minimal mode is enabled check `packages/bundle/web-app/presets/minimal.patch.yml`

## time-context

time-context plugin is disabled in standard/agent mode check `packages/bundle/web-app/presets/standard.patch.yml`

it fixes cache hit in muse glimmer 1.5

there is a backup file of og config `packages/bundle/web-app/presets/standard.patch.yml.backup`


## headroom patch

for headroomToken check files `packages/bundle/web-app/cordis.patch.yml` and `packages/bundle/web-app/presets/*.patch.yml`

### the og github discussion 
https://github.com/deepseek-ai/deepseek-harness/discussions/8079

## Summary

In 0.1.7 the compaction trigger in `@deepseek-ai/dsh-compaction-basic` became a two-term minimum:

```js
// 0.1.5-rc.3 — ratio only
function resolveCompactSpec(policy, contextWindow) {
  const thresholdTokens = Math.floor(contextWindow * policy.thresholdRatio);
}

// 0.1.7-alpha.2 — adds an absolute 65536 headroom term
const headroomTokens = config.headroomTokens ?? 65536;              // :63
function resolveCompactSpec(policy, contextWindow, reservedCompletionTokens) {   // :124
  const messageBudgetTokens  = contextWindow - reservedCompletionTokens;
  const pressureBudgetTokens = messageBudgetTokens - policy.headroomTokens;      // :130
  const thresholdTokens = Math.floor(Math.min(
    contextWindow * policy.thresholdRatio,
    pressureBudgetTokens));                                                      // :132
}
```

`headroomTokens` defaults to **65536 and is an absolute number that does not scale with the
window**. That default is harmless for a 1M-token cloud route but very costly for a local
route: the second term wins, so `thresholdRatio: 0.8` stops having any effect at all.

## Environment

- DSH `0.1.7-alpha.2`, Windows + WSL2, npm-global install
- Local route: `contextWindow: 150000`, request `maxTokens: 32000` (reserved completion)
- Other local route: `contextWindow: 126976`, request `maxTokens: 32000`

## Impact

| Scenario | Window W | Reserve O | 0.1.5 trigger | 0.1.7 stock trigger | % of window |
|---|---|---|---|---|---|
| Cloud (official) | 1,000,000 | 256,000 | 800,000 | 678,464 | 67.8% |
| Local, 256K window | 262,144 | 16,384 | 209,715 | 180,224 | 68.8% |
| **Local, 150K window** | **150,000** | **32,000** | 120,000 | **52,464** | **35.0%** |
| **Local, 128K window** | **126,976** | **32,000** | 101,580 | **29,440** | **23.2%** |
| Small window | 40,960 | 8,192 | 32,768 | *no pressure trigger at all* | — |

Once the harness's own fixed overhead is counted (`@deepseek-ai/dsh-token-meter` folds the
tool schemas into the measurement — ~18K tokens with a plugin-heavy tool set here), a 150K
route leaves only **~34K tokens of actual conversation** before compaction fires. The same
65536 costs a 1M route only ~6.6 percentage points.

At 40K the pressure budget goes negative, `resolveCompactSpec` throws
`TargetPressureConfigError`, the `agent/pre-step` listener catches it and warns once — so
there is no pressure trigger on that route at all, which is the opposite failure mode.

## Measured evidence (session logs)

Decoding `~/.dsh/sessions/**/session.v4.jsonl.zstd` (one zstd frame per append) and counting
`compaction/*` against `step/*`:

| `compaction/start` | `compaction/prune` | `step/start` | Route |
|---|---|---|---|
| **32** | 8 | **49** | local 150K route |
| 17 | 19 | 643 | local 128K route |
| 5 | 12 | 223 | mixed |

One 49-step session compacted 32 times — roughly once every 1.5 steps.

## Secondary effect: the pruner then throws away what was just read

Every `compaction/prune` event in those runs has `shadowedRange.start == end`, i.e. a single
event is pruned, and `shadowedTokenCount` for them is 2,246–10,145 tokens (whole-file reads).
Because `compactIfNeeded` prunes **before** it re-measures, an entry can lose its freshly read
content without producing a summary:

```js
if (measurement.totalTokens < spec.thresholdTokens) return null;  // below: no prune
if (prune !== void 0) { prune.pruneSession(agent.session); … }     // above: prune first
if (measurement.totalTokens < spec.thresholdTokens) return null;  // now below: no summary, content is gone
```

That produced a self-sustaining "read file → get pruned → read the same file again" loop
(same file read 20+ times in one session).

## Suggested fix

Any one of these would address it:

1. **Scale the headroom with the window** — e.g. `Math.min(65536, Math.floor(contextWindow * 0.1))`,
   or make the second term `messageBudgetTokens * (1 - thresholdRatio)` so the ratio term keeps
   meaning. (This is what we ended up configuring locally: `headroomTokens: 8192`, which puts a
   150K route back at `min(120000, 150000-32000-8192) = 109,808` ≈ 73%.)
2. **Default `headroomTokens` to 0** and let `thresholdRatio` be the only knob, documenting the
   absolute-headroom option for users who want it.
3. If the intent is "leave room for the summary request", derive it from the summary model's own
   `maxTokens` rather than a fixed 65536.

Also worth documenting on the `compaction-basic` reference page: the trigger is
`min(W × ratio, W − reserved − headroom)`, the fixed tool-schema overhead is counted, and on a
128K route the usable conversation budget is roughly `W − reserved − headroom − tools`.

## Workaround

Through 0.1.7 the value has to be set in the **preset** that defines the live composition
(`dsh-web-app/presets/standard.patch.yml`, `ptc.patch.yml`, `cordis.patch.yml`):

```yaml
- id: compaction-basic
  name: '@deepseek-ai/dsh-compaction-basic'
  config:
    headroomTokens: 8192
    maxTokens: 8192      # must be explicit: its default is taken from headroomTokens
```

Note that a profile `cordis.patch.yml` override targeting `- id: compaction-basic` **has no
effect** — the dsh-base top-level row is `disabled: true` under a preset, so the override lands
on the disabled row while the preset's own copy stays at the default. Worth a note in the
preset/profile patch documentation.

# Continue og readme

## Developer preview

DeepSeek Harness is in _developer preview_ and iterating rapidly. **THERE WILL BE COMPATIBILITY-BREAKING CHANGES.**

Review the [safety notice](SAFETY.md) before running the project.

## Run

### Run from `npm`

Install `Node.js`, then run:

```sh
npx @deepseek-ai/dsh web
```

The command starts the Web UI at `http://127.0.0.1:3080` by default and opens it in the default browser for a local launch. An SSH launch only prints the host URL because the SSH client or editor owns the local forwarded address. Pass `--no-open` to run the server without opening a browser. See [Web UI guide](docs/user/guide/index.md).

### Run from source

To run from a repository checkout:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` prepares the repository artifacts. `pnpm dsh web` uses those built artifacts without rebuilding.

## Community and support

- Submit feedback or bug reports through [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Add the [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic to your plugin repository for discoverability.
- Join <a href="https://discord.gg/4MrtZUhpxg">DeepSeek Harness Discord community</a>.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

Start with the [development guide](docs/development.md) and [architecture documentation](docs/architecture.md).

`pnpm run dev:web` builds, serves, and rebuilds client bundles on source edits in one terminal, and `make help` lists the matching Make targets for Web and Desktop; the guide's application commands section owns the full table.

For agents, follow [AGENTS.md](AGENTS.md).

## Citation

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

## License

[MIT](LICENSE)

Third-party dependencies and their licenses are disclosed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
