# agent-trace-lint

Checks recorded AI agent traces for broken tool-call protocol, loops, slow tools, leaked secrets, and risky shell commands.

It works offline on JSON or JSONL traces and does not call a model.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/agent-trace-lint.git
cd agent-trace-lint
python -m pip install .
```

## Example

```bash
agent-trace-lint examples/broken-trace.json
```

```text
WARNING ATL302 refund-agent-42:message[2]:call[call_1] tool latency 12840 ms exceeds 10000 ms
ERROR   ATL005 refund-agent-42:message[5]:call[call_3] tool call 'lookup_order' has no result
WARNING ATL301 refund-agent-42:message[5]:call[call_3] identical tool call repeated 3 times; possible agent loop

3 finding(s): 1 error(s), 2 warning(s)
```

## Details

- `--allow-tool NAME` defines an allowlist of tools; repeat it for each tool.
- `--repeat-limit` sets how many identical calls count as a possible loop (default: 3).
- `--max-tool-latency-ms` sets the slow-tool threshold.
- `--ignore RULE` skips a rule. All rules are in [rules.py](src/agent_trace_lint/rules.py).
- `--format sarif` writes output that code-scanning tools can read; `json` is also available.
- `--fail-on error|warning|never` decides when the exit code is non-zero (default: `error`).

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
