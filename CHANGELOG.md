# Changelog

Release notes for Olef Cloud CLI (`ocloud`). Every release, with its binaries, is on the
[Releases page](https://github.com/olef-dev/ocloud/releases).


## v4.19.0

What a scope allows is now written down when it is created, and you can change it later.

- `ocloud scope allow SCOPE billing:draw` adds a permission to a scope, and `--remove` takes one away. You need `scope:create` in the scope above and your own sign-in. An API token or an agent can't do it. A scope never allows more than the scope above it, and what it loses, the scopes inside it lose too. Each change is in the event log.
- `ocloud scope create` without `--allow` now copies what the parent allows. Before, the new scope allowed nothing. `--allow-nothing` still gives you that. It also copies the parent's dispatchers and always keeps its denies. The command prints what the scope got.
- `ocloud workspace create` says when agents in the workspace can't use AI because its scope doesn't allow `billing:draw`, and how to allow it.
- An older `ocloud` can't read the new `ScopeAllowSet` event when it lists events, so update it.
- `ocloud scope allow` needs an installation that runs the matching Olef version.

## v4.18.0

A cloud Android device can now live in any scope you can use, not only your personal one.

- `ocloud emulator quote --scope SCOPE_ID` prices a device for that scope. `create` uses the scope in the quote. Without `--scope`, the device goes in your personal scope as before.
- The device spends that scope's budget and follows its policy. Only you can see, start or connect to it, and its scope can't change later.
- `ocloud emulator ls` shows each device's scope. `ocloud emulator get` also shows its scope ID.
- You can link a device to a workspace in any of your scopes. If the workspace is outside your personal scope, the approval warns that everyone who can open it can control the device.
- To keep devices out of a scope, deny `emulator:*` on it or in its policy. Leaving it out of the scope's `--allow` list isn't enough, because that list limits credentials inside the scope, not the people who reach it from above.
- The installation must also run the matching Olef version. An older one refuses `--scope`.

## v4.17.2

`ocloud emulator start` now says when the budget is too low to start a device. It used to show only an HTTP 409 and suggest checking the device.

- The message points to Billing in the Olef console and says who can add budget or settle unpaid charges.
- The installation must also run the matching Olef version. An older one still answers with HTTP 409.

## v4.17.1

Creating or starting a workspace no longer fails while a new machine joins.

- `workspace create`, `restore` and `start` wait up to four and a half minutes for Olef to add a machine. They used to stop after 30 seconds with "operation timed out".
- `ocloud ssh`, `forward` and `desktop` give a stopped workspace its full boot time after that wait.

## v4.17.0

Workspaces can use your organization's GitHub repositories without a token or a sign-in.

- `ocloud github` connects an organization's own GitHub App and chooses which scopes may read or push each repository.
- `ocloud commands --guide github` explains cloning, pushing and opening pull requests from a workspace.
- `workspace create` without `--scope` names the scopes that have GitHub repositories when the one it picked has none.
- `workspace sizes` lists only the sizes you may use, on servers that have this update.

## v4.16.1

A small release that makes workspaces easier to use from scripts and agents.

- `ocloud … | head` ends quietly instead of crashing.
- `ocloud commands --guide workspaces` and `--guide preview` explain running commands, idle stop, Docker, GitHub sign-in and preview links.

## v4.16.0

A scope's budget can now refill on a schedule.

- `scope create` sets a refill along with the budget: every 28 days, the budget fills up to that amount again from the scope above. `--refill-days` changes the period and `--no-refill` leaves it out.
- `scope create --workspace small:claude-code` works out the budget from the workspaces you plan, and `scope suggest-budget` only shows it.
- `scope refill` sets, changes or stops the refill of an existing scope. Scopes you already have don't refill until you set one.
- When the scope above is short, the refill takes what is there, and the rest follows once there is money.
- `billing needs` looks ahead to the next refill when a scope has one.

## v4.15.0

Agents now always work inside a workspace, and a scope says when its money runs short.

- The older dedicated agents are gone, with their runs, conversations and schedules: `agent create`, `agent run` and the commands around them are removed. `agent init`, `agent deploy` and the rest of the workspace agent commands stay.
- Olef no longer stores GitHub tokens or adds them to `git` and `gh`: that worked only for the older agents. A token saved earlier can only be revoked. Sign in to GitHub inside the workspace instead.
- `billing needs` shows which scopes don't have enough money for the next 7 days, what costs it, and when the money ends.
- `scope add-money` moves money into a scope from the one above it. Closing the scope gives back what is left.

Upgrade together with the menu bar app: earlier versions of both ask the hosted service for agents that it no longer has.

## v4.14.0

Olef Cloud now has one budget for machines, disks, internet and AI.

- `--model-budget-usd` and `--model-hold-id` are removed: give `agent create`, `agent bindings` and `scope create` one amount with `--budget-usd`.
- A new agent starts with $10 for everything, and each run shows what AI and the machine cost.
- AI on your organization's own provider key costs nothing at Olef; you still see its tokens and the provider's estimated price.
- When money runs low, AI stops first, so running machines and their disks stay paid for longer.
- `agent create` can choose the workspace's image and tier.

Upgrade before you create agents or scopes: the hosted service refuses the two-budget requests of earlier versions.

## v4.13.0

Platform hardening, stdio MCP integration, and improved reliability across CLI, console, and control plane.

- **Stdio MCP & project credentials**: run `olef-mcp` over `--stdio` with workspace `ocloud.json` credential discovery, command aliases, and richer tool annotations.
- **Hardened auth & isolation**: saved code-host credentials are use-only across console, CLI, and workloads; PKCE flows enforce exact redirect URI matching; and worker/connector egress guards block metadata, loopback, and keep-alive bypass paths.
- **Smoother CLI & web console UX**: consistent JSON error envelopes and non-TTY table formatting in `ocloud`, plus error boundaries, updated workspace tier pricing, local fonts, and improved desktop lifecycle handling in the web console.
- **Higher concurrency & cleaner rollouts**: dedicated read/write Postgres pools, readiness probes, and bounded graceful shutdown drains keep control, edge, gateway, relay, and worker VMs responsive under load.

## v4.12.0

Create agents locally and talk to them in your cloud workspaces.

- Use `ocloud agent init`, `commit` and `deploy` to version a template and install it in a running workspace.
- Start and resume conversations, choose a model and thinking effort, and share selected project files with an agent.
- Check `ocloud conversation inbox` for questions, files and folders. Review tool permissions in the signed-in web console.
- Send a reply to a flow and limit how many events another conversation can receive.

Run `ocloud conversation --help` for the available commands. Workspace conversations require a compatible Olef Cloud installation.

On Windows, commit the template first and deploy with `--revision`. Direct deployment from a local folder can exceed the Windows command length limit.

## v4.11.1

Sign in to Livd Olef from the CLI.

- Use `ocloud --url https://api.livd.olef.dev login --web-url https://livd.olef.dev`. The CLI checks that the console and API belong to the same installation.
- On installations that enable managed test accounts, pass `--email` and pipe the password to `--password-stdin`. Specify the installation with `--url` or `OLEF_CONTROL_URL`.

## v4.11.0

Retry a flow emission after a lost response without sending the same event twice.

- Pass `--idempotency-key` to `ocloud flow emit`. Reuse the same key and payload within 24 hours to retrieve the original result. A changed payload with the same key is rejected.
- Browse artifact folders and versions, share files, and inspect job runs.
- Use `ocloud workspace tiers` to check available sizes and capacity. The new `emulator` commands are available to Android pilot participants.

## v4.10.1

A fix for connecting agents to GitHub.

- **Simpler repo binding**: give an agent your token with `ocloud agent bindings <agent> --set repo:<need>=vault:GITHUB_TOKEN` (for example `repo:app`), the same name `ocloud agent show` and the console list. The separate `repo-credential` binding is gone.

## v4.10.0

Agents can now work on your private GitHub repos and open draft pull requests, without your token ever entering the workspace.

- **GitHub credentials**: `ocloud secret set GITHUB_TOKEN --scope ~ --kind credential --host github.com --user <login> --value-stdin` stores a fine-grained GitHub token in your personal Vault (or use the console Vault).
- **Repos for agents**: `ocloud agent bindings <agent> --set repo-credential=vault:GITHUB_TOKEN` lets an agent use it; runs push to their own `olef/agent/<run>` branch and open a draft pull request with the report and cost.
- **Safe by default**: agents can't push to other branches, change `.github/`, create tags or delete branches, and they only comment on their own pull request.
- **Budgets checked up front**: creating an agent with a model budget too small for even one request is refused, with the minimum it needs.

## v4.9.1

Agent runs are more reliable and easier to follow up.

- **Run reports stay available**: `ocloud agent report <run> [--transcript]` shows a finished run's report or transcript; the console's run view keeps them after the run ends.
- **Clear outcomes**: every run ends with a reason you can read, and shows the branch it committed to.
- **Steadier starts**: runs no longer get stuck when a cloud worker is replaced, and a run that can't get its workspace ends with a clear message after a few minutes.

## v4.9.0

Agents: give Claude Code or Codex a task, and it works on it in its own cloud workspace while you watch, answer its questions or stop it.

- **Agents**: `ocloud agent create <name> --harness claude-code|codex` makes an agent with its own workspace and budget; `ocloud agent ls|show|bindings|delete` manage it.
- **Runs**: `ocloud agent run <agent> "<task>" [--repo …]` starts a run; `runs`, `logs --follow`, `say`, `stop` and `answer` follow and steer it. Runs stop cleanly at the agent's budget, time or turn limits and keep their work on a branch.
- **People in the loop**: agents can ask you questions and request approvals; answer them in the console or with `ocloud agent answer`. Approvals for anything that runs code are confirmed in the console.
- **Console**: an Agents page, an agent page (setup, needs, memory, runs) and a live run view; agent questions show in the Inbox.
- **MCP**: tools to list agents and runs, start and stop runs, and answer questions.

## v4.8.0

Cloud workspaces now come with AI coding agents ready to use, with no API key in the workspace.

- **Claude Code and Codex in every new workspace**: `claude` and `codex` work in the terminal and on the desktop as soon as the workspace starts. Choose them with `ocloud workspace create <name> --agents claude-code,codex` (or `none`), and change them on a stopped workspace with `ocloud workspace set <ws> --agents …`.
- **Your own model keys, kept out of the workspace**: model calls go through Olef using your organization's keys from the Vault, metered against the scope's budget. No key or token is ever stored inside the VM.
- **Console**: an Agents section in New workspace and on the workspace page.
- **Fairer limits**: model calls are now limited per workspace and per organization, and API tokens per person.

## v4.7.0

Workspaces now reach the internet through Olef's network controls, and can reach each other and an org's private services safely.

- **Network policy per scope**: `ocloud network get|set|check|presets|log` sets what workspaces may reach (open, allowlist or nothing), with presets for package registries, GitHub and model providers, and dry run before enforcing.
- **Ask for access**: `ocloud network request <workspace> <host>`; admins approve or deny with `ocloud network requests|approve|deny` or in the console Inbox.
- **Workspace links**: from inside a workspace, `ssh olef-<name>` and `olef-link forward` reach other workspaces you're allowed to, with no login in the VM; `ocloud links ls`.
- **Private hosts**: list an org's internal services with `ocloud network private` and run a connector in your network (`ocloud network connector`); workspaces reach only the ones turned on for them.
- **Console**: scope Network and Links settings, a dry-run report, private hosts, internet traffic in Billing.

## v4.6.0

Deployment admins can now add and remove an org's credit without raw API calls.

- **`ocloud admin credit <org> --usd N --reason "..."`** adds compute credit to an org (up to $1000 at a time).
- **`ocloud admin debit <org> --usd N --reason "..."`** takes back credit the org hasn't spent.
- **Console**: Admin › Orgs › **Credit** does the same from app.olef.dev.
- **Open sign-up** now starts a new org with the same starter credit an Alpha invite gives, once per person.

## v4.5.0

Everyone in an org now has a private personal scope, `~<name>`, for their own secrets, keys and workspaces.

- **Personal scope**: one per person in each org, under their team. Only you, and work running inside it, can read what's in it; owners and admins see that it exists and what it spends, can stop its workspaces and set its budget, but can't open its secrets or workspaces. Teammates don't see it.
- **`--scope ~`** means your personal scope: `ocloud secret set GITHUB_TOKEN --scope ~`, `ocloud model-key set --provider anthropic --scope ~`, `ocloud workspace create dev --scope ~`.
- **`ocloud secret set <NAME>`** stores a secret by name.
- **Personal model keys** now live in your personal scope and pay only for work there. `ocloud model-key set --personal` is gone, and keys added with it were removed: add them again with `--scope ~`.
- **Personal budgets**: each personal scope can spend up to $10 by default, drawn from its team as it's used; owners and admins change it per org or per person.
- **Moving or removing someone** moves or closes their personal scope with them; on removal its secrets and keys are deleted.
- Older `ocloud` versions still work, except `model-key set --personal`.

## v4.4.0

People in an org now have roles, and you can be in more than one org.

- **Roles**: every person is an Owner, Admin or Member. Owners and admins sit at the org's root, members in a team below it; only owners manage admins. An org always keeps an owner.
- **`ocloud people`**: `ls`, `invite <email> [--role member|admin] [--scope <team>] [--email-link]`, `move`, `role`, `remove`, `make-owner`. `ocloud invite` is replaced by `ocloud people invite`.
- **`ocloud org ls | use <org>`**: list your orgs and switch this CLI session between them.
- **`ocloud invites ls | revoke`** for pending invites.
- **Sessions**: a change to your role or team signs you out of that org only; your CLI session and API tokens no longer end when you sign out of the browser.
- **Removing someone** ends their access to the org at once, including their API tokens and personal model keys; they keep their account and can be invited again.
- **`ocloud commands --guide people`** explains roles and the verbs.

## v4.3.3

Linked folders work with workspaces on your own machines.

- **`ocloud link` on hosts**: the workspace copy now lives in the host workspace's folder, so `ocloud run` and `ocloud pull` work on Mac and Linux hosts.

## v4.3.2

Workspaces on VM hosts get their built-in tools refreshed too.

- **VM hosts**: `ocloud host setup --runtime vm` installs the guest tools drive, so workspaces on your Linux machine pick up fixes on each cold start; `ocloud host status` shows whether a host has them. Re-run setup on existing VM hosts to get it.

## v4.3.1

VM hosts download their images through Olef, and host workspaces use a post-quantum SSH key exchange.

- **VM hosts**: `ocloud host setup --runtime vm` fetches the signed images through your Olef sign-in; no public download needed.
- **SSH on your own machines**: workspaces on a host negotiate `mlkem768x25519-sha256`, so OpenSSH no longer warns about the key exchange.
- **Older workspaces**: SSH works right after a memory restore, and their built-in tools are refreshed on the next cold start.

## v4.3.0

Workspaces can now run on your own machines, and come with a desktop.

- **Your own machines**: `ocloud host setup` turns a Mac or Linux machine into a host for your org's workspaces; `ocloud host ls | status | set | drain | undrain | remove | uninstall`. Create on it with `ocloud workspace create --place host:<pool>`.
- **VM hosts**: on Linux with KVM, `ocloud host setup --runtime vm` runs each workspace in its own microVM.
- **Desktop**: `ocloud workspace create --image desktop`, then `ocloud desktop <name>` opens it in the browser; `--vnc` forwards it to a local VNC app.
- **Workspace settings**: `ocloud workspace rename`, `ocloud workspace set --size`, and `ocloud preview create | ls | rm`.
- **Your own SSH key**: `ocloud ssh --identity <key>` and `ocloud ssh-config --identity <key>`.

## v4.2.0

Workspaces keep their files on their own disk, with snapshots and undo for deletes.

- **Snapshots**: `ocloud workspace snapshot <name>`, `snapshots`, `snapshot-rm`; daily snapshots are kept for 7 days.
- **Restore and fork**: `ocloud workspace restore <snapshot> --name <new>` makes a new workspace from any snapshot.
- **Undelete**: a deleted workspace can be brought back for 7 days with `ocloud workspace undelete`; `ocloud workspace ls --deleted` lists them.

## v4.1.1

- `ocloud ssh`, `forward` and `run` connect through Olef's edge address (4.1.0 could not reach workspaces).

## v4.1.0

Cloud workspaces: a Linux machine of your own in Olef Cloud, billed per second while it runs.

- **Workspaces**: `ocloud workspace create <name>`, `start`, `stop` (keeps what's running), `delete`, `ls`, `sizes`.
- **SSH**: `ocloud ssh <name>` connects with a short-lived certificate; `ocloud ssh-config` sets up `ssh olef-<name>` for VS Code and JetBrains.
- **Ports and files**: `ocloud forward <name> 3000`, `ocloud run <name> -- <command>`, `ocloud cp`.
- **Linked folders**: `ocloud link <name>` pairs a project folder; `ocloud run` sends your latest edits first and `ocloud pull` brings results back.
- Removed: `ocloud desktop` and the `workspace endpoint-add` / `endpoints` commands.

## v4.0.0

`ocloud` for the new Olef: one standalone CLI for [app.olef.dev](https://app.olef.dev).

- **Sign in once**: `ocloud login` signs you in through the browser and keeps the session for later commands; `ocloud logout` ends it.
- **Run your org from the terminal**: scopes and budgets, approvals in `ocloud inbox`, flows, workspaces (`ocloud ssh`, `ocloud preview`, `ocloud forward`) and artifacts.
- **Blueprints**: `ocloud init`, `ocloud plan` and `ocloud apply` set up a team from one declarative file.
- **Stands alone**: no longer installs or needs the `olef` CLI. Commands from ocloud 3.x are gone, and so is the Olef Cloud they talked to.

## v3.18.1

- **Safer workspace cleanup on your own computer**: the host agent removes only the folders of workspaces Olef Cloud says were deleted, so folders from an earlier registration of the same machine are kept.

## v3.18.0

- **Deterministic `next_actions` across CLI, MCP, and skills**: `ocloud --json` emits structured, shell-quoted `next_actions` hints across every command family (auth, workspaces, sessions, runs, agents, local checkouts, schedules, subscriptions, jobs, tokens, validators, circuit breakers, inbox/threads, builds, devices, and doctor), replacing stale command prefixes and placeholder arguments. `ocloud mcp` now returns standardized MCP-tool-vocabulary `next_actions` in both success payloads and errors, and the `ocloud` Claude Code / Codex plugin skills teach agents how to act on and surface them.
- **Zero-LLM cloud jobs, scoped API tokens, WASM validators, and circuit breakers**: adds `ocloud job` (idempotent runs, concurrency groups, artifact staging, SSE/cursor logs, `--breaker`, `--hold-on-fail` debug holds, and `--` ad-hoc command separation), `ocloud token` (`sdtok_*` scoped API tokens, rotation, IP CIDR allowlists, and keyless OIDC exchange), `ocloud validator` (org-owned WASM validators with dry-run testing and deletion), `ocloud breaker` (environment circuit breakers with bounded TTLs and half-open probes), and `ocloud schedule graduate`.
- **Workspace-first agent workflows and human question waits**: streamlines agent creation, workspace attachment, subscription prompts, and `ocloud inbox` / `ocloud thread` waiting on human questions with answer-version handling.
- **One-command self-update (`ocloud update --apply`)**: verifies SHA-256 checksums, macOS Developer ID signatures, and install receipts before atomically replacing the binary.

## v3.17.2

- A cloud session no longer opens with a spurious `cli_version_substituted` notice. `ocloud` asks a worker for the `olef` release it pairs with, instead of sending its own version into a field that names the `olef` version the worker should run for a client's execs. Since the two now version apart, an `ocloud` 3.17.1 client was asking workers for an `olef` 3.17.1 that never existed, and every session fell back to the newest installed `olef` with a warning.
- The same comparison guards `cloud_client_too_old`, which refuses a session outright. That refusal was latent: once `olef` moved ahead of `ocloud` and worker images stopped carrying old enough `olef` builds, the `ocloud` version would have sorted below the oldest installed release and every session on those images would have failed. Asking for an `olef` version makes the check meaningful again.

## v3.17.1

- `ocloud` now ships on its own independent release train and version cadence from [olef-dev/ocloud](https://github.com/olef-dev/ocloud/releases), separate from `olef` (`olef-dev/olef`).
- `ocloud update` and background update notices now check `olef-dev/ocloud/releases/latest` (overrideable with `OCLOUD_UPDATE_LATEST_URL`) and keep their own cache in `~/.olef/ocloud-update-check.json`.
- Standalone `ocloud-installer.sh` / `ocloud-installer.ps1`, Homebrew (`olef-dev/tap/ocloud`), and Scoop (`ocloud`) now download directly from `olef-dev/ocloud` without coupling updates to `olef` releases.

## Earlier releases

Olef Cloud CLI (`ocloud`) shipped alongside `olef` in v3.17.0 on [olef-dev/olef](https://github.com/olef-dev/olef/releases/tag/v3.17.0) before moving to independent releases here.
