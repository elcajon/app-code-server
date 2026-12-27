# Home Assistant App: Advanced Code Server

[![GitHub Release][releases-shield]][releases]
![Project Stage][project-stage-shield]
[![License][license-shield]](LICENSE.md)

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

[![Github Actions][github-actions-shield]][github-actions]
![Project Maintenance][maintenance-shield]
[![GitHub Activity][commits-shield]][commits]

[code-server][code-server] (VS Code in the browser) inside the Home Assistant
frontend, extended for system administration.

## ⚠️ No longer maintained

This app is no longer developed and gets no more updates. Use the community app
[Studio Code Server][hassio-addons] instead.

It offers most of what this app adds through its `packages` and `init_commands`
options. Docker access is not available there; the
[Advanced SSH & Web Terminal][app-ssh] app provides it.

Settings, extensions and logins are not moved automatically. Back them up
before you uninstall this app.

## About

This app is based on the community app
[Studio Code Server][hassio-addons] and keeps its core: VS Code in the Home
Assistant sidebar, with the Home Assistant, ESPHome, YAML and MDI extensions
pre-configured.

On top of that, it is built for managing the whole host, not just the
Home Assistant configuration. Compared to the original:

|                                                | Original | This app |
| ---------------------------------------------- | -------- | -------- |
| Docker CLI with host access                    | –        | ✓        |
| `reboot`, `shutdown`, `restart`                | –        | ✓        |
| Custom s6 services and cron                    | –        | ✓        |
| Tailscale, 1Password CLI, git-crypt, yq, PHP   | –        | ✓        |
| Extra extensions (Container Tools, GitHub PRs) | –        | ✓        |
| `packages`, `init_commands`, `config_path`     | ✓        | –        |

**Warning**: this app runs with the Supervisor `admin` role and can access
Docker. Used carelessly, it can break your entire system.

[:books: Read the full app documentation][docs]

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[app-ssh]: https://github.com/hassio-addons/app-ssh
[code-server]: https://github.com/coder/code-server
[commits-shield]: https://img.shields.io/github/commit-activity/y/elcajon/app-code-server.svg
[commits]: https://github.com/elcajon/app-code-server/commits/main
[docs]: https://github.com/elcajon/app-code-server/blob/main/code-server/DOCS.md
[github-actions-shield]: https://github.com/elcajon/app-code-server/workflows/CI/badge.svg
[github-actions]: https://github.com/elcajon/app-code-server/actions
[license-shield]: https://img.shields.io/github/license/elcajon/app-code-server.svg
[maintenance-shield]: https://img.shields.io/maintenance/no/2026.svg
[releases-shield]: https://img.shields.io/github/release/elcajon/app-code-server.svg
[releases]: https://github.com/elcajon/app-code-server/releases
[project-stage-shield]: https://img.shields.io/badge/project%20stage-deprecated-red.svg
[hassio-addons]: https://github.com/hassio-addons/app-vscode
