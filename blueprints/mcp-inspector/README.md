# MCP Inspector

Runs the [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
`2.18.0` web UI on port 6274 for testing and debugging Model Context
Protocol servers (tools, resources, prompts).

## Login — read before deploying

The inspector serves its API token to anyone who loads the page, and it can
spawn stdio MCP servers (that is, run commands in the container), so the
token alone is not access control. The template puts a small Caddy proxy with
HTTP basic auth in front of it: log in with `inspector_username` /
`inspector_password` from the stack environment, then open
`https://<your domain>/?MCP_INSPECTOR_API_TOKEN=<api_token>`. The MCP Apps
sandbox listener (6275) is not proxied by the domain.
