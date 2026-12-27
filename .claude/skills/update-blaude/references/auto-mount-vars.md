# Auto-Mounted File/Path Variables

Some env vars point to files or directories that must be bind-mounted into the sandbox for Claude Code to access them. Simply passing through the env var is not enough — the file must also exist inside the sandbox.

## Currently auto-mounted

| Variable | Mount type | Condition |
|---|---|---|
| `CLAUDE_ENV_FILE` | `--ro-bind` (read-only) | File exists on host |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | `--ro-bind` (read-only) | Directory exists on host |
| `CLAUDE_CODE_PLUGIN_DIRS` | `--ro-bind` (read-only) | Colon-separated list; each entry an existing directory or `.zip`, absolute or `~/`-prefixed (2.1.280) |
| `ANTHROPIC_CONFIG_DIR` | `--bind` (read-write) | Directory exists on host. Anthropic auth profiles; rw so refreshed tokens persist |
| `CLAUDE_CODE_PLUGIN_CACHE_DIR` | `--bind` (read-write) | Directory exists on host |
| `CLAUDE_CODE_DEBUG_LOGS_DIR` | `--bind` (read-write) on parent dir | Set; value is a **file** path (despite the name) — parent dir bound rw via `_bind_parent_dir` so claude can create the log file; refused for `$HOME`, `/tmp`, runtime dir |
| `CLAUDE_CODE_CLIENT_CERT` | `--ro-bind` (read-only) | File exists on host |
| `CLAUDE_CODE_CLIENT_KEY` | `--ro-bind` (read-only) | File exists on host |
| `CLAUDE_CLIENT_PRESENCE_FILE` | `--ro-bind` (read-only) | File exists on host (Remote Control screen-lock marker, 2.1.181+) |
| `CLAUDE_SKILL_DIR` | `--ro-bind` (read-only) | Directory exists on host |
| `CLAUDE_PLUGIN_DATA`, `CLAUDE_CODE_WORKSPACE_DIR`, `CLAUDE_LOGS_DIR`, `CLAUDE_MCP_STDERR_LOG_DIR`, `CLAUDE_SESSION_METADATA_DIR`, `CLAUDE_CODE_WORKSPACE_STATE_DIR` | `--bind` (read-write) | Directory exists on host (custom overrides; defaults live under the already-mounted `~/.claude`). No longer on the env-vars docs page as of 2.1.206 — kept for back-compat |
| `CLAUDE_CODE_SHELL_PREFIX` | `--ro-bind` (read-only) | Set; value is an argv **prefix**, so only the first whitespace-delimited token (the executable) is bound. Wraps every Bash call, hook, status line, and stdio MCP startup |
| `CLAUDE_CODE_PROCESS_WRAPPER` | `--ro-bind` (read-only) | Same argv-prefix handling (2.1.208). Canonically under `/opt`, which blaude builds as an empty `--dir`. Documented usage sets it via the `processWrapper` settings key or `env` block, not as a shell export; a managed `processWrapper` is bound through the managed-settings jq set |
| `CLAUDE_CODE_SHELL` | `--ro-bind` (read-only) | File exists on host. Names the `bash`/`zsh` binary for the Bash tool; a host path like `/opt/homebrew/bin/bash` would dangle under the empty `/opt` |
| `ANTHROPIC_UNIX_SOCKET` | `--bind` (read-write) on the socket itself | Socket exists. Not the parent dir: it is often `/tmp`, `$HOME` or `/run/user/$UID`, and binding it would undo `--clear-tmp` / the shadows. Undocumented on the env-vars page (2.1.271 changelog) |
| `AWS_WEB_IDENTITY_TOKEN_FILE` | `--ro-bind` (read-only) | File exists on host |
| `NODE_EXTRA_CA_CERTS` | `--ro-bind` (read-only) | File exists on host |
| `SSH_AUTH_SOCK` | `--bind` (read-write) on parent dir | Socket exists, `--ssh` flag (parent dir is bound so the socket survives systemd-tmpfile rotation) |
| `GOOGLE_APPLICATION_CREDENTIALS` | `--ro-bind` (read-only) | File exists |
| `GNUPGHOME` | `--ro-bind` (read-only) | Directory exists, `--git` flag (custom GPG keyring location) |
| `gpgconf --list-dirs socketdir` | `--bind` (read-write) | Directory exists, `--git` flag (GPG agent socket; not an env var, discovered dynamically) |

## How to identify new vars that need mounting

When auditing new official env vars, check if any of them:

1. **Point to a file path** (cert, key, token file, config file)
2. **Point to a directory** (plugin dirs, cache dirs)
3. **Point to a socket** (D-Bus, SSH agent)

These need both:
- Passthrough of the env var value
- A `--ro-bind` or `--bind` mount of the path into the sandbox

### Naming patterns that suggest file/path vars

- `*_FILE` (e.g., `AWS_WEB_IDENTITY_TOKEN_FILE`)
- `*_CERT`, `*_KEY`, `*_CERTIFICATE` (mTLS/TLS files)
- `*_DIR` (directories)
- `*_PATH` (file or directory paths)
- `*_SOCK`, `*_SOCKET` (Unix sockets)
- `*_CREDENTIALS` (credential files like GCP service account JSON)
- `*_SHELL`, `*_WRAPPER`, `*_PREFIX` (an executable, or an argv prefix whose first token is one)
