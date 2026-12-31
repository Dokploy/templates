# GoCD

GoCD is a continuous delivery server for automating build-test-release pipelines. This template runs the official `gocd/gocd-server` image on HTTP port 8153, plus one official `gocd/gocd-agent-alpine` agent (same version) so pipelines can actually execute jobs. The agent connects to the server over the internal Compose network at `http://gocd:8153/go`; it is not exposed on a domain.

## First Run

On first boot with an empty `/godata` volume, GoCD opens a "Add a New Pipeline" setup wizard at the domain root. Create your first pipeline there (material repository, pipeline/stage/job names, and a task); afterwards the dashboard is available at `/go/pipelines`.

The bundled agent registers with the server but starts out **pending/disabled**: open the **Agents** page in the GoCD UI and click **Enable** for the new agent before running a pipeline, otherwise jobs stay queued with no agent to run them. This one-time approval is required because the template does not preset an agent auto-registration key — the server generates its own key in its configuration (`agentAutoRegisterKey` in `cruise-config.xml`), and there is no official server environment variable to set that key at deploy time, so a template-generated key would not match the server. If you add more agents later, either enable each one the same way or give them the server's auto-registration key via `AGENT_AUTO_REGISTER_KEY` (see the [agent auto-registration docs](https://docs.gocd.org/current/advanced_usage/agent_auto_register.html)).

The bundled agent is Alpine-based and has no Docker socket or Docker-in-Docker, so pipeline tasks run with the tools in that image only. If your builds need a different toolchain, replace the agent image with another official variant (for example `gocd/gocd-agent-debian-13`) at the **same version** as the server.

All server configuration (including `/godata/config/cruise-config.xml`), pipeline history database, artifacts, plugins, and logs are stored in the `gocd-data` named volume at `/godata`; server SSH keys and home-directory data are stored in `gocd-home` at `/home/go`. The agent's configuration, logs, and build working directories are stored in `gocd-agent-data` at `/godata`, with its home directory in `gocd-agent-home` at `/home/go`.

## Auth

GoCD has **no login or authentication enabled by default**; the dashboard and API are open to anyone who can reach the domain (live sessions are shown as `anonymous`), and anyone who can reach it can administer the server and run pipeline tasks on the agent.

Enabling authentication is **not a UI-only step in this template**. The bundled password-file plugin only asks the UI for the *path* to an `htpasswd`-format password file that must already exist on the server container's filesystem (for example `/godata/config/password.properties`, with bcrypt-hashed entries created by `htpasswd -B`); this template does not create that file or any user, and there is no deploy-only setting in the template that creates one. To turn on password-file authentication you would need filesystem access to the `gocd-data` volume (outside what this template sets up), place the password file there, and then add an authorization configuration under **Admin > Security > Authorization Configuration** choosing "Password File Authentication Plugin for GoCD" and that file path. LDAP/AD and OAuth are likewise plugin configurations that need an external identity provider. See the [GoCD authentication docs](https://docs.gocd.org/current/configuration/dev_authentication.html).

Until you have done that, keep the domain private or put the deployment behind external access control before exposing it publicly. Do not expose a fresh install to the internet as-is.

## Credentials

None by default. There is no admin username or password until you configure authentication as described above.

## Excluded services

- `trivy`: upstream CI compose helper that scans container images with Aqua Trivy; excluded because it is not part of the GoCD server. Feature loss: no container image vulnerability scanning from this stack.
- Additional/specialized agents (other OS variants, Docker-in-Docker, elastic agents): not included; this template ships exactly one static Alpine agent. Feature loss: no elastic scaling and no Docker builds inside pipeline jobs unless you add your own agent service.
