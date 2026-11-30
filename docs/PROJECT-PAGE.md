# Dell Harness Plugins: project page

Dell Harness Plugins is a set of MCP-based plugins that connect AI assistants to Dell products and services.

## Plugins

| Directory | Plugin |
| --- | --- |
| `dell-ai-factory-agentic-workspace/` | Dell AI Factory Agentic Workspace |
| `dell-data-analytics-engine/` | Dell Data Analytics Engine |
| `dell-data-search-engine/` | Dell Data Search Engine |
| `dell-data-orchestration-engine/` | Dell Data Orchestration Engine (Dataloop) |

Shared evaluation cases live in `evals/`, repository-wide tests in `tests/`, and the Codex marketplace catalog in `.agents/plugins/marketplace.json`.

## Run the tests

Python 3.11 or newer is required. Each plugin pins different dependencies, so test them in separate environments:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest tests -q

python -m venv .venv-devspaces
.venv-devspaces/bin/python -m pytest dell-ai-factory-agentic-workspace/tests -q

python -m venv .venv-doe
.venv-doe/bin/pip install -e "dell-data-orchestration-engine/mcp-server[dev]"
(cd dell-data-orchestration-engine/mcp-server && ../../.venv-doe/bin/python -m pytest -q)
```

## Contribute

See [CONTRIBUTING.md](../CONTRIBUTING.md). Every commit needs a DCO sign-off (`git commit -s`), and changes go through a pull request with green CI and a maintainer approval.

## Maintainers

Owner: Dell AIDP PdM Team. See [MAINTAINERS.md](../MAINTAINERS.md) for contacts. Kirankumar Bhusanurmath is the primary contributor and a maintainer.

## Security

Report vulnerabilities privately, following [SECURITY.md](../SECURITY.md).

## License

Apache License 2.0. See [LICENSE](../LICENSE).