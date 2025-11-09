# DEPLOYMENT-GUIDE — MCP & mcpo Quickstart

This quickstart captures Phase II highlights for a reproducible MCP + mcpo deployment.

Prereqs:
- Python 3.11+ (3.12 recommended)
- HashiCorp Vault access for secrets
- Docker or systemd host for mcpo (container recommended for production)

1) Install mcpo (prototype)
- python -m pip install --user mcpo
- Verify: mcpo --version

2) Example environment variables
- MCPO_PROVIDER_URL=https://api.groq.com/openai/v1
- MCPO_PROVIDER_KEY=vault:secret/data/mcpo#provider_key
- MCPO_DEFAULT_MODEL=llama3-70b
- MCPO_BIND_ADDR=0.0.0.0:8123

3) Run mcpo locally
- mcpo --stdio
- Or run as HTTP proxy:
  - mcpo serve --bind 0.0.0.0:8123 --config /etc/mcpo/config.yaml

4) Example systemd unit (sketch)
```ini
[Unit]
Description=mcpo proxy
After=network.target

[Service]
User=mcpo
ExecStart=/usr/bin/env mcpo serve --bind 0.0.0.0:8123 --config /etc/mcpo/config.yaml
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

5) Monitoring & metrics
- Ensure mcpo exposes /metrics for Prometheus
- Add Grafana dashboards: Proxy latency, Token usage, Fallback rate

6) Workspace config
- Copy .vscode/mcp.json and ~/.gemini/settings.json into developer machines.

Notes:
- Keep secrets in Vault; reference them in systemd via vault-agent/envconsul.
- Validate: curl http://localhost:8123/healthcheck