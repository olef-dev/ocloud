# Olef Cloud CLI (`ocloud`)

**The command line for Olef: scopes and budgets, approvals, flows, workspaces, and declarative Blueprints.**

**Website:** [olef.dev](https://olef.dev) ·
**Console:** [app.olef.dev](https://app.olef.dev) ·
**Releases:** [latest](https://github.com/olef-dev/ocloud/releases/latest)

This repository holds public binary releases and the changelog for `ocloud`.
It is a single standalone binary; it doesn't need the local device CLI (`olef`).

Free for everyone, including commercial use; see [LICENSE.md](LICENSE.md).

## Install

Homebrew (macOS, Linux):

```bash
brew install olef-dev/tap/ocloud
```

Shell installer (macOS, Linux — standalone `ocloud` binary):

```bash
gh release download --repo olef-dev/ocloud --pattern ocloud-installer.sh &&
gh release verify-asset --repo olef-dev/ocloud ./ocloud-installer.sh &&
sh ./ocloud-installer.sh
```

Windows (Scoop, or the standalone PowerShell installer):

```powershell
scoop bucket add olef https://github.com/olef-dev/scoop-bucket
scoop install ocloud
```

```powershell
gh release download --repo olef-dev/ocloud --pattern ocloud-installer.ps1
if ($LASTEXITCODE -ne 0) { throw "Download failed" }
gh release verify-asset --repo olef-dev/ocloud ./ocloud-installer.ps1
if ($LASTEXITCODE -ne 0) { throw "Installer verification failed" }
& ./ocloud-installer.ps1
```

## Quickstart

```bash
ocloud login                    # sign in through app.olef.dev; the session is saved for later commands
ocloud whoami                   # who you are signed in as
ocloud status                   # control plane and org summary
ocloud inbox                    # approvals waiting for you
ocloud init my-team             # scaffold a Blueprint, then: ocloud plan my-team / ocloud apply my-team
ocloud ssh <workspace>          # open a shell on a workspace
ocloud commands                 # every command (`--guide <topic>` goes deeper)
ocloud logout                   # revoke and forget the saved session
```

`ocloud login` keeps the session in an owner-only file (`~/.config/olef/ocloud.json`,
`%APPDATA%\olef\ocloud.json` on Windows). For another Olef cell, pass its control URL
and console: `ocloud --url https://api.example.com login --web-url https://app.example.com`.

## Security

See [SECURITY.md](SECURITY.md).
