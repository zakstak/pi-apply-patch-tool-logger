# pi-apply-patch-tool-logger

Codex-style `apply_patch` tool extension for the [pi coding agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent), plus JSONL telemetry for all tool executions. It registers a freeform grammar patch tool for OpenAI GPT-family models, swaps out `write` / `edit` while those models are active, and records tool-call starts/results/ends for offline analysis.

## Behavior

The extension registers one LLM-callable tool: `apply_patch`. The tool accepts Codex patch envelopes and applies file additions, updates, deletions, and moves inside the current workspace.

| Case | Result |
|------|--------|
| OpenAI GPT model active | replaces `write` and `edit` with `apply_patch` |
| Non-GPT model active | restores the original `write` and `edit` toolset |
| Raw freeform patch input | accepted and applied |
| JSON `{ "input": "..." }` patch input | accepted and applied |
| Absolute path inside workspace | accepted and applied |
| Parent-escaping path | rejected |
| Tool executions | logged as JSONL to `.pi/tool-calls.jsonl` by default |

## Telemetry

The extension logs tool lifecycle data to JSONL so failures can be analyzed later. By default logs are appended to:

```text
.pi/tool-calls.jsonl
```

Set `PI_TOOL_CALL_LOG_PATH` to override the path. Relative paths are resolved against the current workspace.

Each record includes the timestamp, cwd, session file when available, phase, tool call id, tool name, and the event payload available at that phase:

- `tool_execution_start`: `args`
- `tool_result`: `input`, `content`, `details`, `isError`
- `tool_execution_end`: `result`, `isError`

## Tool

### `apply_patch`

Use this tool to edit files with the Codex patch format.

```text
*** Begin Patch
*** Add File: hello.txt
+Hello world
*** Update File: src/app.py
@@ def greet():
-print("Hi")
+print("Hello, world!")
*** Delete File: obsolete.txt
*** End Patch
```

The OpenAI Responses API receives this as a custom freeform grammar tool, not as a JSON function tool.

## Installation

The package targets the [`pi`](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) coding agent. Pi loads extensions from `~/.pi/agent/extensions/`, project `.pi/extensions/`, or via the `--extension` / `-e` CLI flag.

```bash
# 1. From git
pi install git:github.com/zakstak/pi-apply-patch-tool-logger

# 2. Manual placement
git clone https://github.com/zakstak/pi-apply-patch-tool-logger ~/.pi/agent/extensions/pi-apply-patch-tool-logger
cd ~/.pi/agent/extensions/pi-apply-patch-tool-logger && npm install

# 3. Dev / one-shot test
pi -e /path/to/pi-apply-patch-tool-logger/src/index.ts
```

After installation, restart pi or run `/reload` inside an interactive session.

## Development

```bash
npm install
npm test
npm run typecheck
npm run check
npm pack --dry-run
pi -e ./src/index.ts
```

The test suite uses vitest. TypeScript is strict, Node-only, and uses ESM imports with `.js` suffixes.

## Origin

Ported from `packages/coding-agent/src/core/extensions/builtin/gpt-apply-patch.ts` in `code-yeongyu/senpi-mono`. The patch grammar and tool descriptions mirror Codex.

## License

[MIT](LICENSE).

## Acknowledgements

- **Mario Zechner** ([@badlogic](https://github.com/badlogic)) — author of [pi-mono](https://github.com/badlogic/pi-mono) and the pi-coding-agent extension API this package targets.
- **OpenAI Codex** — reference `apply_patch` tool grammar and patch language.
