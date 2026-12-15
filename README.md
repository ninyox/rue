# Rue

Rue is a desktop application for managing remote Linux servers over SSH. It runs on your computer, stores its configuration and history locally, and connects to servers using the SSH client built into the application. Nothing needs to be installed on the servers it manages.

The project is built with Go and Wails 3. The interface is a React and TypeScript frontend bundled into the desktop binary.

## Introduction

Most server management platforms are installed on the servers they manage. That works, but it means every managed machine also hosts a copy of the platform: a web server, an application runtime, a database, background workers, and an exposed management interface. Those components need updates, backups, monitoring, and access control of their own.

Rue takes a different approach. The management logic runs locally on the developer's machine. Remote servers keep running their applications and infrastructure, and Rue talks to them through the SSH service they already run. From one window you can inspect system state, open shells, browse files, manage systemd services, deploy applications, edit the Caddyfile, inspect UFW rules, run backups with restic, and check server health.

Rue is desktop software, not a hosted service. There is no account, control plane, or subscription, and the application does not call home.

## Why Rue

A self hosted management platform can be a good fit for some teams, but it adds a second application stack to every server. The usual costs are:

- Additional services and background processes running on production machines.
- More software to patch and keep compatible with the host distribution.
- A management interface and API that must be protected alongside the applications themselves.
- Extra disk, memory, and network overhead on machines that exist to serve users.

Rue moves those costs to the computer where you work:

- Rue runs as a desktop application on macOS, Windows, or Linux.
- Remote servers only need SSH access. No agent, daemon, dashboard, or Rue-specific package is installed on them.
- Management operations run over SSH when you trigger them. There is no resident component polling your servers.
- Local state such as server profiles, saved commands, deployments, metrics, and history is stored in a local SQLite database.
- Prerequisites on the server are ordinary tools that are often already present: systemd, `git`, `curl`, `ufw`, `caddy`, `restic`, and the native database clients for the database features you use.

Rue does not claim that SSH is a complete security model by itself. It changes where the management software runs and what has to be installed on production servers.

## Features

Rue is at version 0.1.0. The features below are present in the repository. Features that are partial or experimental are called out explicitly.

### Server profiles and connections

- Add, edit, and delete server profiles with name, host, port, username, group, and optional notes.
- Authentication methods:
  - Password authentication.
  - Private key file authentication, with optional key passphrase. The key path must be an absolute path on the machine running Rue.
  - SSH agent authentication using `SSH_AUTH_SOCK`.
- Optional jump host (`user@host:port`). Jump host connections currently authenticate with the local SSH agent only.
- Timeout and keepalive settings.
- Host key verification on first connection with a fingerprint prompt:
  - Reject.
  - Trust once.
  - Trust and remember the fingerprint in the server profile.
- Existing `~/.ssh/known_hosts` entries are also consulted. A changed trusted fingerprint produces a warning prompt instead of being accepted silently.
- Import plain `Host` entries from `~/.ssh/config` (hostname, user, port, and identity file). Wildcard patterns are skipped.
- Test a connection before saving.
- Connect and disconnect from the server card or the top bar.

### Overview

- Hostname, distribution, kernel, architecture, init system, package manager, and available update count.
- CPU load, memory usage, swap, disk usage per filesystem, and uptime.
- Top 15 processes ordered by CPU usage.
- Trigger a package update using the detected package manager (`apt`, `dnf`, `apk`, or `pacman`).
- The backend also exposes process termination, reboot, shutdown, and hostname changes. In the current interface only package update is wired to a button; reboot is visible but disabled.

### Terminal

- Interactive PTY sessions over SSH with multiple tabs, built on xterm.js.
- Sessions remain open while navigating between pages and while the server stays connected.
- Terminal resizing is sent back to the remote PTY.
- Saved command library stored in SQLite: add and delete snippets, then click a snippet to paste it into the active terminal without executing it. If no terminal session is open, one is created first.

### Files

- Browse remote directories over SFTP with owner, group, permissions, size, and modification time.
- Upload and download files using native file dialogs.
- Create files and folders, rename, and delete.
- Edit text files in a Monaco editor. Binary files are rejected.
- Files larger than 5 MiB are not opened for editing.
- Saving an edited file renames the existing file to `<name>.bak.<timestamp>` before writing the new content.

### Services

- List systemd service units with load state, active state, substate, and enabled state.
- Start, stop, and restart services.
- View recent journal logs and follow live log output.
- Create and write a systemd unit file under `/etc/systemd/system/` and reload the systemd daemon.
- The backend supports additional actions (`reload`, `enable`, `disable`, `mask`, `unmask`) and reading unit files.

### Deployments

- Store deployment configurations for Go, Bun, Node.js, Next.js, and static (React/Vite) applications, with suggested build and start commands per type.
- Deploy from a Git repository and branch by cloning into `<deployDir>/releases/<timestamp>`.
- Run a build command, write environment variables to `.env`, write a systemd unit when a service name is configured, switch the `<deployDir>/current` symlink, restart the service, and optionally run an HTTP health check.
- Stream deployment output into the interface as a job.
- Keep deployment records with success state and version.
- Roll back by pointing the `current` symlink at a previous successful release and restarting the service.
- The management server must have `git` and the relevant application toolchains installed, plus `curl` when a health URL is configured.

### Monitoring

- A metrics collector starts automatically when a server connects and samples resource usage every 10 seconds.
- Snapshots are stored in local SQLite and include CPU, memory, swap, disk, load average, network counters, process count, and uptime.
- Charts for CPU, memory, load average, and disk usage over the last hour, 6 hours, 24 hours, or 7 days.
- Manual "Collect now" action.
- Manage alert rules for CPU, memory, disk, unreachable server, and stopped service.
- Alert rules are stored and editable, but the alert evaluation and notification loop is not implemented yet. Alert events table and listing exist, but nothing evaluates rules.

Metric history begins when Rue starts collecting it. There is no historical import.

### Databases

- Store database connections for MySQL/MariaDB, PostgreSQL, and Redis with the password held in the local secret store.
- Run the native client tools on the remote server through SSH: `mysql`, `psql`, and `redis-cli`.
- MySQL/MariaDB and PostgreSQL: list databases, list tables, and run SQL queries in a tabular result view.
- Redis: run commands through the query box (for example `GET key`).
- The remote server must have the appropriate native client installed. The saved `useTunnel` field is not implemented.

### Networking

- Inspect UFW installation and active state and list rules.
- Add and delete UFW rules, and enable or disable UFW with confirmation prompts.
- List listening TCP and UDP ports using `ss` or `netstat`.
- Test TCP connectivity to a host and port from the server.
- Run a DNS lookup from the server.

UFW operations use `sudo -n` and require UFW on the server.

### Caddy

- Detect whether Caddy is installed, show its version and service state, and locate the Caddyfile.
- View and edit the Caddyfile in the Monaco editor.
- Validate configuration with `caddy validate`.
- Save the Caddyfile using `sudo -n`, creating a timestamped `.bak` copy first, validate the written file, and reload the Caddy service.
- Reload Caddy manually.

### Backups

- Configure restic backup jobs with repository, paths, excludes, and retention text.
- Run a backup as a streamed job and store success or failure records with output.
- View backup history per configuration.
- Snapshot listing and restore methods exist in the backend, but the current interface exposes backup runs and history only.
- The retention, schedule, includes, and enabled fields are stored but are not applied by the backup runner. There is no scheduler.

The server must have `restic` installed and access to the configured repository. Repository credentials are not managed by Rue; restic runs as the SSH user with the server's environment.

### Users and SSH

- List local user accounts (UID 1000 or higher, plus root).
- Create a user with `/bin/bash` and delete a user.
- View and edit a user's `authorized_keys` file.
- View `/etc/ssh/sshd_config` and validate it with `sudo -n sshd -t`.
- Group listing exists in the backend, but group management is not exposed in the current interface.

### Settings and activity

- Dark, light, and system themes persisted in local preferences.
- Activity history for the selected server or all servers, populated by backend operations such as connections, service actions, firewall changes, file edits, deployments, and backups.
- In app toast notifications for results and connection state.

### Command palette

- Open with `Cmd+K` on macOS or `Ctrl+K` elsewhere.
- Navigate to application pages.
- Connect to a server or open the terminal page for a server.
- Search saved commands. Selecting a saved command in the palette currently does nothing; use the Terminal page sidebar to paste commands.

### Diagnostics and history (experimental)

The repository includes a newer diagnostics and history module. The backend is implemented, but frontend integration for some of these screens is incomplete and should be treated as experimental.

- **Port Detective**: discovers listening ports with `ss` or `netstat`, maps PIDs to processes and systemd services, correlates deployments by configured application port, and parses Caddy upstream routes. Results are cached for 30 seconds. It classifies exposure as localhost, private, or public. Firewall rule correlation is a placeholder. The frontend discovery call does not yet match the current backend signature.
- **Server Doctor**: runs deterministic checks for disk thresholds, memory, swap, load, failed systemd services, DNS resolution, root SSH login, firewall presence and state, and deployment service and health state. Results are stored in `diagnostics_runs` and recorded as history events. The database check is a placeholder, and remediation actions are displayed as labels only; Rue does not execute them. The severity filter and healthy findings are supported in the interface.
- **Rue History**: backend support for an event timeline, config versions, snapshots, snapshot comparison, drift detection, and incidents. The interface has tabs for these views, but several calls do not yet match the generated bindings, and there is no automatic config capture wired into other services.

## Architecture

Rue is a desktop application with three layers:

- **Go backend**: application services bound to the frontend through Wails, SSH connection management, SFTP, terminal sessions, metrics collection, SQLite storage, secret storage, and remote operations.
- **Wails 3 runtime**: hosts the native webview, exposes bound Go methods to the frontend, emits events, embeds the built frontend assets, and packages the desktop application.
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS v4, Zustand for state, xterm.js for the terminal, Monaco for text editing, and Recharts for metric charts. Wails bindings are generated into `frontend/bindings`.

### Project layout

```
main.go                     Wails application entry point, embeds frontend/dist
internal/app/               Wails bound services and core application logic
internal/models/            Shared data models
internal/sshx/              SSH client pool, authentication, host key handling, SFTP, PTY
internal/storage/           SQLite database, repositories, and schema migrations
internal/secretstore/       OS keychain or encrypted file secret store
frontend/src/               React pages, components, stores, and API helpers
frontend/bindings/          Generated Wails bindings (do not edit)
frontend/public/            Static frontend assets
build/                      Wails platform build tasks, icons, and packaging assets
Taskfile.yml                Root Wails task definitions
```

### Local persistence

Rue stores its local data in a platform specific application data directory:

- macOS: `~/Library/Application Support/Rue`
- Linux: `$XDG_DATA_HOME/rue`, or `~/.local/share/rue`
- Windows: `%APPDATA%\Rue`

The SQLite database is `rue.db` inside that directory. It stores server profiles, saved commands, deployment configurations and records, metric snapshots, alert rules and events, database connection metadata, backup configurations and records, preferences, activity, and the tables used by the history and diagnostics features. SQLite is provided by `modernc.org/sqlite`, a pure Go driver.

Secrets are not written to SQLite. On macOS, passwords and key passphrases are stored in the login Keychain through the `security` command. On other platforms, Rue uses an encrypted file fallback using XSalsa20-Poly1305 (`nacl/secretbox`). The encrypted secrets file lives in the application data directory, and its key file is stored in the user config directory under `rue/secret.key` with mode `0600`.

### SSH communication

All remote interaction goes through `golang.org/x/crypto/ssh` and `github.com/pkg/sftp`.

- Connections are pooled per server while connected.
- The target host key is checked against the fingerprint remembered in the server profile and against `~/.ssh/known_hosts`. Unrecognized keys trigger a prompt event to the frontend.
- Commands are executed over SSH sessions. Some long-running tasks stream output back to the UI as job events.
- SFTP is used for file browsing, transfers, editing, deployment environment files, and deployment systemd units.
- Terminals use SSH PTY sessions.
- Many administrative commands use `sudo -n`, which requires non-interactive sudo permission for the SSH account.
- Deployments write systemd unit files through SFTP to `/etc/systemd/system/<service>.service`, so the SSH account must have permission to write that path.

### Diagram

```mermaid
flowchart LR
  subgraph Local["Your computer"]
    UI["Rue desktop UI<br/>React + TypeScript"]
    Core["Rue Go backend<br/>services, SSH pool, jobs"]
    DB[("SQLite<br/>rue.db")]
    Secrets[("OS keychain or<br/>encrypted secret file")]
    UI <--> Core
    Core <--> DB
    Core <--> Secrets
  end

  subgraph Remote["Remote Linux server"]
    SSHD["SSH server"]
    Shell["Shell, systemd, UFW, Caddy,<br/>git, restic, database clients"]
    Files["Filesystem / SFTP"]
    SSHD --> Shell
    SSHD --> Files
  end

  Core -- "SSH, SFTP, PTY over port 22 or custom port" --> SSHD
```

Rue has no server side component. The remote server is a normal Linux host with SSH enabled.

## Installation

Rue is currently built from source. There are no published binary releases, package repositories, or installer downloads in this repository.

### Prerequisites

- Go 1.26 or newer. The module declares `go 1.26.0`.
- Node.js 20 or newer and npm. The repository includes `frontend/package-lock.json`.
- Wails 3 CLI, version matching the `github.com/wailsapp/wails/v3` module at v3.0.0. See the Wails v3 documentation for installing `wails3`.
- Git, for fetching the source and for deployment features on remote servers.

Platform requirements for building the desktop application:

- **macOS**: macOS 12 or newer, Xcode command line tools (for the C compiler), and CGO enabled. The macOS build task sets `CGO_ENABLED=1` and a minimum macOS version of 12.0.
- **Linux**: a C compiler (`gcc` or `clang`) and the GTK4 and WebKitGTK 6.0 development packages for native builds. The Linux packages declare runtime dependencies on `libgtk-4-1` and `libwebkitgtk-6.0-4` for Debian/Ubuntu 24.04+, with equivalent packages for RPM and Arch. If no local C compiler or toolchain is available, the Linux build task can cross compile through Docker.
- **Windows**: WebView2 runtime for running the app, and NSIS (`makensis`) for the default installer package. The native Windows build uses `CGO_ENABLED=0`, so a C compiler is not required by default.

Docker is optional. It is used by the Wails build tasks for cross compilation when building a platform from another host, or when a Linux C toolchain is unavailable. Build the cross compilation image once with:

```bash
wails3 task setup:docker
```

Development and testing in this repository have been exercised on macOS. Linux and Windows build and packaging scaffolds are present, and the secret store has a non-macOS file fallback, but those platforms have not been verified end to end.

### Obtain the source

Clone the repository, or copy the source tree to your machine, then enter the project directory.

### Install dependencies

Go dependencies:

```bash
go mod download
```

Frontend dependencies:

```bash
cd frontend
npm install
cd ..
```

Wails tasks also install frontend dependencies automatically when building.

### Development mode

Run the application with hot reload for Go changes:

```bash
wails3 dev
```

This uses `build/config.yml`. It rebuilds the Go application, starts the Vite dev server on `127.0.0.1:9245`, and launches the desktop window. Go files are watched and rebuilt; frontend source changes are handled by Vite.

The root task definition also provides:

```bash
wails3 task dev
```

### Build the desktop application

```bash
wails3 build
```

The build task generates Wails bindings into `frontend/bindings`, builds the frontend into `frontend/dist`, generates icons, and builds the Go binary with production tags. The result is `bin/rue` on macOS and Linux, or `bin/rue.exe` on Windows. `frontend/dist` is embedded into the Go binary, so the frontend must be built before a standalone `go build`.

If you want to build the frontend manually first:

```bash
cd frontend
npm install
npm run build
cd ..
wails3 build
```

The frontend scripts are:

- `npm run dev`: Vite development server.
- `npm run build`: TypeScript check and production Vite build.
- `npm run build:dev`: TypeScript project build and development Vite build.
- `npm run preview`: preview the built frontend.

### Package the application

Package tasks are defined per platform and dispatched by the root `package` task:

```bash
wails3 task package
```

What this produces depends on the host platform:

- **macOS**: creates `bin/rue.app` and ad-hoc signs it. A DMG can be created with:

  ```bash
  wails3 task darwin:package:dmg
  ```

- **Linux**: creates AppImage, `.deb`, `.rpm`, and Arch Linux package outputs using the templates in `build/linux`.
- **Windows**: creates an NSIS installer by default. An MSIX package can be requested with:

  ```bash
  wails3 task windows:package FORMAT=msix
  ```

These packaging tasks come from the Wails 3 project scaffold. Signing and notarization are not configured. The repository also contains Wails scaffold tasks for server mode and Docker builds (`build:server`, `build:docker`, `run:docker`), but Rue is currently a desktop application and those tasks are not a supported or tested deployment path.

## Connecting to a server

Rue connects from the machine running the desktop app to an SSH server. No Rue component is installed on the remote machine.

### Requirements on the server

- An SSH daemon reachable from your computer.
- A Linux distribution for most administration features. Systemd is required for services, deployments with service wiring, and several diagnostics. Other init systems are shown as detected, but systemd-specific actions will fail.
- An account for Rue to use. Read-only pages such as Overview, Files, Terminal, and Monitoring only need the privileges of that SSH account.
- Passwordless sudo (`sudo -n`) for features that require root: service actions, writing systemd units, UFW changes, Caddy writes and reloads, user management, package updates, sshd validation, and some history restore actions.
- Optional tools on the server depending on the features you use: `caddy`, `restic`, `git`, `curl`, `ss` or `netstat`, `ufw`, and the native database clients `mysql`, `psql`, or `redis-cli`.

If the server does not allow interactive sudo prompts, the SSH account needs an appropriate `NOPASSWD` entry in sudoers. Grant only the commands you are comfortable allowing. A dedicated administrator account with broad sudo rights is the simplest setup:

```
deploy ALL=(ALL) NOPASSWD: ALL
```

Tighten this for production use according to your policy.

Note that deployment unit files are written through SFTP to `/etc/systemd/system`, not through sudo. Deploying with service wiring therefore requires the SSH account to have write permission to that directory, or you can configure a service name and unit separately.

### Authentication methods

Rue supports three methods in the server profile dialog:

- **SSH key**: specify an absolute path to the private key on the computer running Rue, for example `/Users/alex/.ssh/id_ed25519` or `/home/alex/.ssh/id_ed25519`. Tilde (`~`) is not expanded for this path. An encrypted key can use a passphrase, which is stored in the local secret store.
- **SSH agent**: uses the agent socket in `SSH_AUTH_SOCK` on the machine running Rue.
- **Password**: the password is stored in the local secret store, not in SQLite.

You can also optionally configure a jump host in the form `user@host:port`.

### Host key verification

On first connection to an unknown host, Rue displays the SHA256 fingerprint and asks whether to trust it:

- Reject stops the connection.
- Trust once allows the connection without saving the fingerprint.
- Trust and remember saves the fingerprint to the server profile.

Until a fingerprint is saved, Rue also checks `~/.ssh/known_hosts` on the local machine. If a server later presents a different key from the remembered fingerprint, the prompt marks it as a changed host key.

### Example: connecting to a VPS

Assume a VPS at `203.0.113.10` with Ubuntu and a user named `deploy`.

1. Make sure your public key is in `~deploy/.ssh/authorized_keys` on the server, and that you can connect from a terminal:

   ```bash
   ssh deploy@203.0.113.10
   ```

2. Allow the operations you need without a password prompt. For example, create `/etc/sudoers.d/rue` on the server with appropriate permissions, starting from the example above and restricting it as needed.

3. Open Rue and go to **Servers**, then choose **Add server**.

4. Fill in the profile:

   - Name: `VPS`
   - Host: `203.0.113.10`
   - Port: `22`
   - Username: `deploy`
   - Group: optional
   - Authentication: `SSH key`
   - Key passphrase: leave blank if the key is unencrypted
   - Private key path: the absolute path on your computer, for example `/Users/alex/.ssh/id_ed25519`
   - Jump host: leave blank unless connecting through a bastion

5. Choose **Test connection**. Verify the host key fingerprint when prompted.

6. Choose **Save**, then connect from the server card or the top bar.

Rue never needs to be installed on `203.0.113.10`.

## Security and privacy

Rue is local first by design:

- The interface, management logic, and application data run on your computer.
- Rue does not run a web dashboard or management API on managed servers.
- Rue does not require an account or a cloud service, and does not send telemetry or usage data.
- The application embeds its frontend assets and loads no remote web content for normal operation.

Local data protection is divided between two stores:

- Non-secret state is stored in plain SQLite at `rue.db` in the application data directory. This includes server hostnames, usernames, deployment settings, metrics, history, and activity. Protect the local account and filesystem accordingly.
- SSH passwords, key passphrases, and database passwords are stored through the secret store. On macOS this is the Keychain. On other platforms it is an encrypted file using XSalsa20-Poly1305 with a separate key file. The fallback protects secrets at rest from casual inspection, but it is not the same as an operating system credential manager and depends on filesystem permissions for the key file.

Remote access:

- Rue uses SSH for all communication with servers. It does not make management ports available to the network.
- Host keys are verified against `~/.ssh/known_hosts` and a fingerprint remembered per server profile. Unknown keys require explicit approval.
- Jump host connections currently authenticate with the local SSH agent and do not go through Rue's target host key prompt for the jump host itself.
- Most write operations run remote commands with `sudo -n` and need passwordless sudo. Rue does not isolate commands further than the SSH account and sudo rules you grant it. If an account has broad passwordless sudo, Rue can exercise those privileges.
- Destructive actions such as deleting servers, users, files, or firewall rules, and enabling or disabling UFW, prompts for confirmation where wired in the interface. Review what you run and restrict sudo permissions for production servers.
- Rue is not an antivirus, intrusion detection system, or a replacement for keeping the server and its SSH configuration updated. It does not make SSH inherently secure; it depends on the SSH server configuration and the credentials you provide.

## Development

### Local setup

```bash
go mod download
cd frontend && npm install && cd ..
wails3 dev
```

Wails 3 generates the TypeScript bindings in `frontend/bindings` from the exported Go service methods. Do not edit files under `frontend/bindings`; update the Go services and let the task regenerate them. The build tasks run binding generation automatically.

### Tests and checks

Run the Go test suite for the internal packages:

```bash
go test ./internal/...
```

This covers storage, SSH helpers, application services, metric parsing, and model tests. Type check the frontend with:

```bash
cd frontend
npx tsc --noEmit
```

Build the frontend:

```bash
cd frontend
npm run build
```

There is no frontend test suite or CI configuration in the repository yet.

### Build and package

```bash
wails3 build
wails3 task package
```

See the Installation section for platform requirements and packaging outputs.

### Adding backend functionality

Backend services live in `internal/app` and are registered in `Services` in `internal/app/core.go`. Models shared across the Wails boundary are in `internal/models`. New persistence tables should be added through the versioned migration list in `internal/storage/migrations.go`. Service methods only become available to the frontend after bindings are regenerated by the Wails build tasks.

## Roadmap

There is no published roadmap for Rue. The known gaps in the current implementation are:

- Alert rules are stored but not evaluated.
- Saved command selection in the command palette is not wired; pasting works from the Terminal page sidebar.
- Backup restore and snapshot listing exist in the backend but are not exposed in the backup interface.
- Retention and scheduling fields for backups are stored but not active.
- Database connection tunnels (`useTunnel`) are not implemented.
- Deployment Caddy and domain fields are stored but not wired into the deployment workflow.
- Port Detective, Rue History, and the database diagnostics check need further work and frontend binding fixes before they can be considered complete.
- Desktop notifications use in app toasts; native OS notification integration is not implemented.
- Linux and Windows builds and secret storage fallbacks have not been verified end to end.

## License

No `LICENSE` file is currently included in the repository. Licensing terms for Rue have not yet been established. The Linux packaging template contains an `MIT` license placeholder from the Wails scaffold, which should not be treated as the project license once a license is chosen. Third party dependencies keep their own licenses, and the bundled Inter font includes its license file at `frontend/Inter Font License.txt`.
# rue
# rue
# rue
# rue
# rue
