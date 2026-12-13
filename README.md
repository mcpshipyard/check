# MCP Shipyard check

Scan a remote MCP server for what Claude, ChatGPT, Grok Build (formerly Cursor) and VS Code reject, diff its tools against a baseline, and gate pull requests. This repository is both the GitHub Action and the command-line tool.

The same checks run on [mcpshipyard.com](https://mcpshipyard.com): a free scan, with no account, for any public server.

## GitHub Action

```yaml
- uses: mcpshipyard/check@v1
  with:
    url: https://my-preview.vercel.app/mcp
    baseline: tools.json
    fail-on: blocker
```

Each run writes a job summary and keeps one updated comment on the pull request. Full preview-deploy workflow: [examples/vercel-preview.yml](examples/vercel-preview.yml). Tool-selection gate (does a model still pick your tools): [examples/selection-gate.yml](examples/selection-gate.yml).

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `url` | required | MCP endpoint to check |
| `mode` | `scan` | `scan` runs the rules and the tool diff. `selection` runs the tool-selection gate with a real model |
| `baseline` | none | Tools snapshot (`snapshot <url> > tools.json`). Removed tools or new required parameters fail the check |
| `fail-on` | never | `blocker` or `major`: fail on findings at that severity or worse |
| `header` | none | Request header `Name: value` for protected previews. Pass it from a secret |
| `comment` | `true` | Post or update the PR comment (needs `pull-requests: write`) |
| `pr-number` | auto | From the PR event, or from the commit for `deployment_status` |
| `version` | `bundled` | Runs the CLI shipped in this release. Set an npm version to run that instead |

Selection mode also takes `prompts`, `competitors`, `min-share`, `max-drop`, `trials`, `max-cost` and `anthropic-api-key`. See [action.yml](action.yml).

Output: `exit-code` (0 means pass).

### Behaviour

- The PR comment starts with a hidden marker, so reruns edit the same comment.
- With no PR for the commit (a push to main, for example), the comment is skipped and the job summary still has the report.
- The job exits with the scan's exit code: 1 for an unreachable server, a `fail-on` hit or a breaking tool change.

## Command line

Node 20 or later. No install needed:

```bash
npx -y github:mcpshipyard/check scan https://your-server.example.com/mcp
```

| Command | What it does |
|---|---|
| `scan <url> [--json\|--markdown] [--fail-on blocker\|major]` | Run every rule and protocol check, print findings with fixes |
| `snapshot <url> > tools.json` | Save the tool list as a baseline |
| `diff <url> --baseline tools.json` | Show added, removed and changed tools |
| `presence <url>` | Check listings in 16 MCP directories and registries |
| `launch <url> --namespace io.github.you/name` | Draft a registry `server.json`, a publish workflow and listing copy |
| `eval <url> [--max-cost 0.5]` | Have real models call the server (needs `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`) |

The scan is unauthenticated unless you pass `--header`, and it calls no tools unless you run `eval`.

## MCP server

The same checks as tools your agent can call. The hosted server needs no install: add `https://mcpshipyard.com/api/mcp` to any client that supports remote servers.

To run it locally over stdio (adds `check_listings`, `diff_tools` and `run_evals`, and can reach servers on your own network):

```bash
claude mcp add shipyard -- npx -y -p github:mcpshipyard/check mcpshipyard-mcp
```

## Limits

A clean scan is not an approval: Anthropic and OpenAI review listings themselves. The security checks are heuristics. Servers that keep their tools behind sign-in can only be checked from outside until you pass a header. Rules, severities and sources are listed at [mcpshipyard.com/rules](https://mcpshipyard.com/rules).

## License

MIT. Copyright OWSH Unlimited LLC.
