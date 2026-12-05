# cf-ops (Cloudflare cf CLI 操作指南)

<!-- techdou-show:begin -->

[简体中文](README.md)

![Cloudflare cf CLI project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Use Cloudflare’s `cf` CLI to manage DNS records, Workers deployments, firewall rules, Access, and resources such as R2, D1, and KV. This agent skill walks through finding a command, checking its arguments, and previewing a change. See [SKILL.md](SKILL.md) for the full workflow.

## Installation and updates

Set up the `cf` CLI using the [Cloudflare documentation](https://developers.cloudflare.com/cf/). The repository root is the skill directory. Choose one location supported by your agent host.

```bash
# Shared location for compatible hosts
git clone https://github.com/techdou/cf-ops.git ~/.agents/skills/cf-ops

# Alternatively, install for Claude Code
git clone https://github.com/techdou/cf-ops.git ~/.claude/skills/cf-ops
```

To update an existing checkout, run `git pull --ff-only` from the skill directory. If the branches have diverged, resolve the local changes and branch differences first.

## Usage

For an unfamiliar operation, find the command, inspect its arguments, and preview the call. Confirm the target and scope and obtain authorization before applying the change.

```bash
cf cli search "describe the task"  # No login required. Returns up to five results as JSON.
cf schema <command>               # Inspect the full argument schema.
cf <command> --dry-run            # Preview the API call without changing resources.
cf <command>                      # Apply after confirmation.
```

- The `cf` CLI manages authentication. The account holder can run `cf auth login` to complete browser OAuth. Use `cf auth whoami` to check the active identity.
- Automation can set `CLOUDFLARE_API_TOKEN` in the environment. It takes precedence over a saved login. Use `cf auth create <name>` and `cf auth activate <name> [dir]` to associate named profiles with project directories.
- Try `cf dns records list -z example.com` to list records for a zone. The default output is JSON. Filter it with `jq` or reduce extra output with `--quiet`.

## Applying changes

1. In a noninteractive session, a destructive command can print `Aborted.` and exit with status 0. Check the output and verify the actual resource state.
2. For some commands, `--force` maps to an API parameter. Check its meaning in `cf schema` and `--help`.
3. Existing Wrangler projects can continue to use Wrangler. Before building or deploying with `cf` in a project without `cloudflare.config.ts`, inspect the migration with `cf migrate --dry-run`.

## Related tools

| Tool | Use |
|---|---|
| `cf` | Manage Cloudflare DNS, zones, account resources, Workers, and the Web Application Firewall (WAF). |
| `wrangler` | Work on existing Workers projects configured for Wrangler. |
| `cloudflared` | Run a Tunnel connector for a local service. For cloud-side Tunnel settings, start with `cf tunnel --help`. |

## Maintenance and sources

The `cf` CLI is in beta. Check commands and arguments against your installed version with `cf cli search`, `cf schema`, and `--help`, and consult the [Cloudflare documentation](https://developers.cloudflare.com/cf/).

This project is available under the [MIT License](LICENSE).
