# MCP Inspector

Runs the [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
`2.18.0` web UI on port 6274 for testing and debugging Model Context
Protocol servers (tools, resources, prompts).

## Token login — read before deploying

Open `https://<your domain>/?MCP_INSPECTOR_API_TOKEN=<api_token>` with the
generated `api_token` from the stack environment. That URL itself is
the credential — do not share it. This is a developer
tool that can spawn/connect to MCP servers: never expose it publicly
without the token, and keep the domain private where possible. The MCP
Apps sandbox listener (6275) is not proxied by the domain.
