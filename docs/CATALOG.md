# Tool Catalog

Everything this repo installs when you provision a machine, grouped by purpose, with a one-line "what" and "why". This
is generated from the Ansible task files in `src/ansible/tasks/` — when you add or remove a tool, update this list too.

**Platform note:** every tool below installs on **both macOS (Apple Silicon, via Homebrew) and Debian / Ubuntu / WSL
(Ubuntu 26.04, x86_64 or arm64, via apt + a few release binaries)** — the cross-platform migration is complete. Each task branches on
`ansible_facts.os_family`. A few macOS substitutes apply where the Linux tool is platform-specific: `xclip` →
`pbcopy`/`pbpaste` (built in), and `tofrodos` → `dos2unix`.

**Versions:** nothing is pinned. Each tool installs the latest release available at install time; re-runs don't
upgrade (self-updating tools such as JetBrains Toolbox, SonarQube CLI and Claude Code keep themselves current).

---

## Shell & prompt

*(`zsh.yaml`, `pre_tasks.yaml`)*

| Tool                        | What it is                  | Why it's useful                                                                                                     |
|-----------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------|
| **zsh**                     | The Z shell                 | More powerful interactive shell than bash — better completion, globbing, and theming. The default login shell here. |
| **oh-my-zsh**               | zsh configuration framework | Manages themes and plugins so the shell is productive out of the box.                                               |
| **zsh-autosuggestions**     | oh-my-zsh plugin            | Suggests commands as you type based on history — accept with → for fewer keystrokes.                                |
| **zsh-syntax-highlighting** | oh-my-zsh plugin            | Colors commands as you type so typos/invalid commands are obvious before you hit enter.                             |
| **fonts-powerline**         | Patched fonts               | Provides the glyphs (arrows, branch icons) that Powerline-style prompts and themes need to render correctly. Skipped when `headless` (glyphs render on the SSH client). |

## Dotfiles

*(`dotfiles.yaml`)*

| Tool         | What it is           | Why it's useful                                                                                                                                           |
|--------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **GNU Stow** | Symlink farm manager | Cleanly symlinks the [`mtkhawaja/dotfiles`](https://github.com/mtkhawaja/dotfiles) repo into `$HOME`, keeping config version-controlled and reproducible. |
| **gitleaks** | Secret scanner       | Scans commits and pushes for secrets; the dotfiles repo's git hooks require it (8.19+). Latest release binary on Debian (apt is too old); Homebrew on macOS. |

## Editor

*(`neovim.yaml`)*

| Tool                             | What it is            | Why it's useful                                                                                 |
|----------------------------------|-----------------------|-------------------------------------------------------------------------------------------------|
| **Neovim** | Modern Vim fork       | Fast, extensible modal editor. Latest release binary on Debian (apt is too old for the config); Homebrew on macOS. |
| **tree-sitter** *(`tree-sitter-cli`)* | Parser generator CLI | Required by nvim-treesitter's `main` branch to compile syntax parsers locally (needs ≥ 0.26.1). Latest release binary on Debian (apt is too old). |
| **StyLua**                       | Lua formatter         | Formats the Neovim config (`.stylua.toml`); also what the config repo's CI checks. Release binary on Debian. |

## AI assistant

*(`claude-code.yaml`)*

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Claude Code** (`claude`) | Agentic coding CLI | Anthropic's terminal coding agent. Self-updating; installed via the official `claude.ai/install.sh` script to `~/.local/bin/claude` on both OSes. |

## Core CLI utilities

*(`tools.yaml`)*

| Tool                           | What it is            | Why it's useful                                                                                      |
|--------------------------------|-----------------------|------------------------------------------------------------------------------------------------------|
| **fzf**                        | Fuzzy finder          | Interactive fuzzy search over files, history, and any list; powers `Ctrl-R`, file pickers, and Yazi. |
| **jq**                         | JSON processor        | Slice, filter, and transform JSON on the command line — essential for APIs and config.               |
| **ripgrep** (`rg`)             | Recursive grep        | Extremely fast code/text search that respects `.gitignore`; the standard backend for editor search.  |
| **bat**                        | `cat` with wings      | Syntax-highlighted, paged file viewer with line numbers and git markers.                             |
| **tldr** *(tealdeer)*          | Simplified man pages  | Community-driven, example-first command help — faster than reading full `man` output. Pages pre-fetched on install. |
| **btop**                       | Resource monitor      | Pretty, interactive CPU/memory/process/network monitor (a modern `top`/`htop`).                      |
| **tree**                       | Directory lister      | Renders directory structure as a tree for quick orientation.                                         |
| **rsync**                      | File sync/transfer    | Efficient incremental copy/sync locally or over SSH.                                                 |
| **curl** / **wget**            | HTTP clients          | Fetch URLs, APIs, and release artifacts from scripts.                                                |
| **lsof**                       | Open-files lister     | See which process holds a file or port — key for debugging "address in use".                         |
| **xclip**                      | Clipboard bridge      | Pipe terminal output to/from the X clipboard. Not installed directly when `headless`, though Neovim/Yazi recommend it. |
| **expect**                     | TTY automation        | Script interactive prompts (passwords, confirmations).                                               |
| **zip** / **unzip**            | Archive tools         | Create and extract `.zip` archives (also required to unpack some release binaries).                  |
| **tofrodos**                   | Line-ending converter | Convert between DOS (CRLF) and Unix (LF) line endings — handy across Windows/WSL.                    |
| **fastfetch**                  | System info           | At-a-glance OS/hardware summary for the terminal (maintained successor to the discontinued neofetch). |
| **gettext**                    | i18n utilities        | Provides `envsubst` and translation tooling.                         |
| **man-db**, **manpages-posix** | Manual pages          | Local documentation for commands and POSIX APIs.                                                     |
| **locales**, **locales-all**   | Locale data           | Ensures UTF-8 and locale settings work correctly (avoids `LC_*` warnings).                           |

## Modern CLI replacements

*(`modern-cli.yaml`, `tools.yaml`, `yazi.yaml`)* — **cross-platform (macOS + Debian/WSL)**

| Tool                    | What it is            | Why it's useful                                                                       |
|-------------------------|-----------------------|---------------------------------------------------------------------------------------|
| **eza**                 | Modern `ls`           | Colorized listings with icons, git status, and tree view.                             |
| **fd** *(`fd-find`)*    | Modern `find`         | Simpler syntax, fast, `.gitignore`-aware file finding (symlinked to `fd`).            |
| **zoxide**              | Smarter `cd`          | Jumps to frequently/recently used directories by partial name (`z proj`).             |
| **delta** (`git-delta`) | Git/diff pager        | Syntax-highlighted, side-by-side diffs that make code review far more readable.       |
| **lazygit**             | Git TUI               | Full-screen terminal UI for staging, committing, branching, and rebasing.             |
| **dust**                | Modern `du`           | Visual, intuitive disk-usage tree — find what's eating space fast.                    |
| **duf**                 | Modern `df`           | Clean, colorized view of disk/mount usage.                                            |
| **procs**               | Modern `ps`           | Human-friendly process listing with colors, tree view, and search.                    |
| **sd**                  | Modern `sed`          | Intuitive find-and-replace with plain strings/regex — no `sed` arcana.                |
| **hyperfine**           | Benchmarking tool     | Statistically rigorous command-line benchmarking with warmup and comparison.          |
| **yazi**                | Terminal file manager | Fast, image-previewing TUI file manager with fzf/zoxide integration. |

## Language runtimes & toolchains

### Java *(`sdkman.yaml`, `java.yaml`)*

| Tool                  | What it is            | Why it's useful                                                       |
|-----------------------|-----------------------|-----------------------------------------------------------------------|
| **SDKMAN**            | SDK version manager   | Installs and switches JVM SDKs/tools; cross-platform (curl-based).    |
| **Java 25 (Temurin)** | LTS JDK (default)     | Latest Temurin JDK 25 build via SDKMAN, set as the default (`java.major`/`java.vendor`). Older JDKs stay installed. |
| **Maven**             | Build/dependency tool | Standard build lifecycle and dependency management for Java projects. |
| **Gradle**            | Build tool            | Flexible, incremental builds for JVM (and other) projects.            |

### JavaScript *(`js.yaml`, `bun.yaml`)*

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **nvm** | Node version manager | Install and switch between Node.js versions per project; curl-installed, cross-platform. |
| **Node.js** *(via nvm)* | JS runtime | Run JavaScript/TypeScript tooling and servers; ships with `npm`. The newest release of `node.version` (26) is installed and set as the nvm default. |
| **Bun** | JS runtime + toolkit | Fast all-in-one runtime, package manager, bundler, and test runner; drop-in `npm`/`node` alternative. Installed to `~/.bun`. |

### Python *(`python.yaml`)*

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **uv** | Python package/version manager | Astral's fast all-in-one tool: installs interpreters and CLI tools, downloads prebuilt standalone Pythons (no system build deps). Replaces pyenv + pipx. |
| **Python 3.15** | Interpreter | Latest 3.15 release via uv, set as the default `python`/`python3` on `PATH`. Other versions are fetched by uv on demand per project. |
| **ruff** | Linter & formatter | Astral's fast all-in-one linter + formatter; replaces black and pylint. Installed as a `uv tool`. |
| **mypy** | Static type checker | Catches type errors before runtime. Installed as a `uv tool`. |

### Go *(`go.yaml`)*

| Tool          | What it is         | Why it's useful                                                           |
|---------------|--------------------|---------------------------------------------------------------------------|
| **Go** | Go toolchain       | Compiler and tooling for Go development. Latest go.dev release on Debian (updated on re-run); Homebrew on macOS. |
| **gopls**     | Go language server | LSP backend powering editor completion, diagnostics, and refactoring.     |

## Desktop apps

*(`apps.yaml`)* — skipped when `headless`.

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Ghostty** | GPU-accelerated terminal | Fast native terminal; config comes from the dotfiles repo (`~/.config/ghostty/`). Homebrew cask on macOS; Ubuntu's archive on Debian. |
| **JetBrains Toolbox** | JetBrains IDE manager | Installs and updates IntelliJ, PyCharm, etc. Homebrew cask on macOS (skipped if the app is already installed); latest tarball on Debian (x86_64/arm64), self-updating after first launch. Sign-in and IDE choice stay manual. |
| **VLC** | Media player | Plays nearly any audio/video format. Homebrew cask on macOS; apt on Debian. |
| **bloom**, **AeroSpace** | macOS utilities | File manager and tiling window manager (macOS only). |

## Rex

*(`rex.yaml`)*

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Rex** (`rex`) | Terminal multiplexer | Persistent sessions reachable from any device, scriptable from the CLI. Homebrew cask on macOS (app + CLI; skipped if already installed or headless); Superlogical's apt repo on Debian (server + CLI only, headless too), pinned over Ubuntu's unrelated `rex` package. No server is enabled; run `rex server install` to keep one running from boot. |

## Developer platform CLIs

*(`github-cli.yaml`, `gitlab-cli.yaml`, `cloudflare-cli.yaml`, `sonarqube-cli.yaml`, `acli.yaml`)*

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **GitHub CLI** (`gh`) | GitHub from the terminal | PRs, issues, Actions runs, releases and API calls without the browser. Homebrew on macOS; GitHub's official apt repo on Debian (Ubuntu's package lags by years). |
| **GitLab CLI** (`glab`) | GitLab from the terminal | Merge requests, issues, pipelines and API calls without the browser. Homebrew on macOS; latest upstream `.deb` on Debian (Ubuntu's package lags far behind). |
| **Cloudflare CLI** (`cf`) | Cloudflare from the terminal | Manage zones, DNS and storage, and develop and deploy Workers. Homebrew (`cloudflare-cli`) on macOS; npm global package on Debian. |
| **SonarQube CLI** (`sonar`) | SonarQube in the terminal | Code-quality and security analysis from scripts and agents. Homebrew cask on macOS (Apple Silicon only); latest binary on Debian (amd64/arm64). |
| **Atlassian CLI** (`acli`) | Jira / Confluence CLI | Script Jira and Confluence work from the shell. Atlassian's Homebrew tap on macOS; Atlassian's apt repo on Debian. |

## Docker (Linux only)

*(`docker.yaml`)* — desktop and headless; on macOS, install Docker Desktop yourself. Skipped on WSL when Docker
Desktop's integration already provides `docker`. Stops with instructions if Docker is installed as a snap.

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Docker Engine** (`docker`) | Container runtime | Build and run containers. Docker's official apt repo (replaces Ubuntu's conflicting `docker.io` packages), started on boot, with the rotating `local` log driver unless `/etc/docker/daemon.json` already exists. |
| **Buildx** / **Compose** (`docker buildx`, `docker compose`) | Docker CLI plugins | BuildKit and multi-platform builds; multi-container apps from one YAML file. |

- Your user joins the `docker` group, so `docker` works without sudo after you log out and back in. Membership is
  equivalent to root.
- Published ports bypass `ufw`. Bind to `127.0.0.1` (`-p 127.0.0.1:8080:80`) for anything that shouldn't be reachable
  from outside.
- Automatic updates include Docker; an engine update restarts the daemon, so give containers that must come back a
  restart policy (`--restart unless-stopped`).

## Headless browser testing (Linux only)

*(`browser-testing.yaml`)* — Debian/Ubuntu only; intentionally not managed on macOS.

Lets Chrome-based Playwright and Selenium tests run on a server with no desktop. Projects only need the
per-project, sudo-free `playwright install`; Selenium Manager fetches a matching chromedriver for the system Chrome.

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Google Chrome** (`google-chrome-stable`) | Browser (amd64/arm64) | System Chrome for Selenium / Playwright `channel: 'chrome'`, and it pulls in the shared libraries Playwright's bundled Chromium needs. Installed from Google's apt repo, which the package then manages itself. |
| **fonts-liberation**, **fonts-noto-color-emoji** | Fonts | Correct text and emoji rendering in screenshots and visual tests. |
| **xvfb** | Virtual X display | Only for tests that must run headed: `xvfb-run -a <cmd>`. |

Inside Docker, Chrome's sandbox needs namespaces that the default seccomp profile blocks: use `--no-sandbox` there
(Playwright already does) or run the container with `--security-opt seccomp=unconfined`. On a real Ubuntu host,
Ubuntu's AppArmor profile for `/opt/google/chrome/chrome` lets the sandbox work as-is.

## Automatic updates (Linux only)

*(`auto-updates.yaml`)* — desktop and server; not managed on macOS.

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **unattended-upgrades** | Automatic apt updates | Daily: Ubuntu security + regular updates, plus the third-party repos this playbook adds (Chrome, Docker, GitHub CLI, Atlassian CLI, OpenTofu, Rex, Tailscale, Ansible PPA). Reboots automatically only when an update requires it, at 04:00 local time (`auto_updates.reboot_time`), even with users logged in. Unused kernels and dependencies are cleaned up. |

## Lid close on headless laptops (Linux only)

*(`power.yaml`)* — headless only.

| Setting | What it is | Why it's useful |
|---------|------------|-----------------|
| **logind `HandleLidSwitch*=ignore`** | systemd-logind drop-in | A laptop running as a server keeps running with the lid closed (on battery, external power, or docked). Applied with a logind reload, no reboot. Harmless on machines without a lid; desktops keep Ubuntu's default (suspend). |

## SSH

*(`ssh.yaml`; server: `ssh-server.yaml`)* — Linux only.

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **OpenSSH client** (`openssh-client`) | `ssh`, `scp`, `ssh-keygen` | Regular install on Linux; minimal Ubuntu images ship without it. Built into macOS. |
| **OpenSSH server** (`openssh-server`, opt-in) | `sshd` | Remote logins, installed only by `ssh-server.yaml` and always hardened: key-only, no root, socket-activated on port 22. It refuses to install without an authorized key. Never on macOS (Remote Login stays off). |

## Tailscale (opt-in, Linux only)

*(`tailscale.yaml`, `src/ansible/tasks/tailscale.yaml`)* — never installed by default.

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Tailscale** | WireGuard-based mesh VPN | Reach servers privately from anywhere without opening ports. Official apt repo; `tailscaled` enabled. Run `tailscale.yaml` (or `-e tailscale=true`); joins automatically when `TS_AUTHKEY` is set, else `sudo tailscale up`. |

## Secrets & signing

*(`bitwarden.yaml`, `pre_tasks.yaml`)*

| Tool | What it is | Why it's useful |
|------|------------|-----------------|
| **Bitwarden** (desktop app) | Password manager | Vault, autofill, and the SSH agent. Linux desktops: official snap (amd64/arm64, auto-updating; skipped when `headless`). macOS: not managed; install the Mac App Store build yourself (the dotfiles' SSH-agent setup expects it). The snap is skipped inside containers (snapd can't run there). The old Bitwarden CLI is removed. |
| **GnuPG** (`gpg`) | OpenPGP encryption/signing | Encrypt/sign files and git commits/tags. Installed on both OSes; on macOS it's paired with **pinentry-mac** for a native passphrase dialog (the dotfiles' gpg-agent points at it). |

## Media & file inspection

*(Yazi dependencies, `yazi.yaml`)*

| Tool              | What it is     | Why it's useful                                                  |
|-------------------|----------------|------------------------------------------------------------------|
| **ffmpeg**        | Media toolkit  | Transcode/inspect audio and video; powers Yazi video thumbnails. |
| **imagemagick**   | Image toolkit  | Convert and manipulate images; enables image previews.           |
| **poppler-utils** | PDF utilities  | Render/extract from PDFs (e.g. `pdftoppm`) for previews.         |
| **7zip**          | 7-Zip archiver | Handle `.7z` and many other archive formats.                     |

## Build toolchain

*(`tools.yaml`, `neovim.yaml`)*

Building native dependencies needs a C/C++ toolchain. Installed on Debian via apt: **build-essential** (gcc/g++/make), **cmake**, **ninja-build**, **pkg-config**, **libtool**/**libtool-bin**, **lua5.1**, **libpthread-stubs0-dev**. macOS relies on the Xcode Command Line Tools plus the Homebrew equivalents (`cmake`, `ninja`, `pkg-config`, `libtool`, `lua`). Python needs no build deps — uv installs prebuilt standalone interpreters.
