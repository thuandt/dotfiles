# Dotfiles Repository & Agent Guidelines

## 1. Project Architecture & Tool Map

This repository manages cross-platform dotfiles for Linux/macOS environments using **Dotbot**.

### Top-Level Tool Directories

- **`zsh/`**: Core shell configuration (`zshenv`, `zshrc`, `zprofile`, `zlogout`, `p10k.zsh`).
- **`k9s/`**: Kubernetes TUI config, aliases, and custom skins (`skins/selenized-dark.yaml`).
- **`bat/`**: `bat` config and Selenized Dark `.tmTheme` (`config`, `themes/Selenized (dark).tmTheme`).
- **`btop/`**: Resource monitor config (`btop.conf`) and theme (`themes/selenized_dark.theme`).
- **`vivid/`**: `LS_COLORS` generator themes (`themes/selenized-dark.yml`).
- **`wezterm/`**: WezTerm terminal emulator configuration (`wezterm.lua`).
- **`mpv/`**: Media player settings (`mpv.conf`, `input.conf`), Lua scripts (`modernz.lua`, `quality-menu.lua`, `theintrodb.lua`, `thumbfast.lua`, `ytdlautoformat.lua`), and `script-opts/`.
- **`gnupg/`**: GnuPG & YubiKey smartcard configuration (`gpg.conf`, `dirmngr.conf`, `gpg-agent.conf`, `scdaemon.conf`).
- **`git/`** & **`tig/`**: Git client configurations (`config`, `ignore`; machine-local overrides in `git/config.local`).
- **`ssh/`**: SSH configuration (`config`, `config.d/*`).
- **`mise/`**: Polyglot tool version manager (`config.toml`).
- **`nvim/`** & **`doomemacs/`**: Editor setups (`nvim` via `meta/configs/vim.yaml`; `doomemacs` via `doomemacs.yaml`).
- **`tmux/`** & **`byobu/`**: Terminal multiplexer configurations (`meta/configs/terminals.yaml`).
- **`fontconfig/`**: Modular fontconfig rules (`meta/configs/fontconfig.yaml`).
- **`systemd/`**: User-level systemd service units (`meta/configs/systemd.yaml`).
- **`bin/`**: User executables linked to `~/.local/bin` (`meta/configs/userbin.yaml`).
- **`lsd/`**, **`mc/`**, **`mycli/`**, **`pgcli/`**, **`pip/`**, **`wireplumber/`**, **`youtube-dl/`**, **`misc/`**: Auxiliary tool configs linked via `meta/configs/misc.yaml`.

### Dotbot Framework (`meta/`)

- **`meta/base.yaml`**: Core clean rules, symlink defaults, and global directory creations.
- **`meta/configs/*.yaml`**: Individual tool link specs (`zsh.yaml`, `misc.yaml`, `wezterm.yaml`, `gnupg.yaml`, `mise.yaml`, `mpv.yaml`, `git.yaml`, `ssh.yaml`, `systemd.yaml`, `terminals.yaml`, `userbin.yaml`, `vim.yaml`, `doomemacs.yaml`, `fontconfig.yaml`).
- **`meta/configs/misc.yaml`**: Consolidated links for auxiliary tools (`bat`, `btop`, `htop`, `k9s`, `lsd`, `mc`, `mycli`, `pgcli`, `pip`, `vivid`, `wireplumber`, `youtube-dl`, and `misc/*` rc files).
- **`meta/dotbot/`**: Submodule containing Dotbot Python source.

#### Adding a New Tool or Config

1. Place configuration files in a top-level directory `~/dotfiles/<tool>/`.
2. Create `meta/configs/<tool>.yaml` for standalone tools (e.g. `gnupg.yaml`, `mpv.yaml`), or append `~/.config/<tool>: <tool>` (plus `clean`/`create` if needed) to `meta/configs/misc.yaml` for auxiliary CLI tools.
3. Apply and verify links: `./install-standalone <config_name>` and confirm with `ls -ld ~/.config/<tool>`.

---

## 2. Shell & Performance Standards

### Zsh Execution Rules

1. **`zshenv` Strict Latency Budget**:
   - `zshenv` executes on **every subshell, script, and non-interactive shell** (`zsh -c`).
   - **NEVER** run un-guarded D-Bus calls (`secret-tool`, `systemctl`), network requests, or subshells inside `zshenv`.
   - Use the data-driven `_SECRET_KEYS` associative array in `zsh/zshenv` with `${(P)_var}` guards so `secret-tool lookup` only runs for unset variables.
   - Guard backgrounded `systemctl --user import-environment` with `[[ -o interactive ]]` and detach via `( ... &! )`.
   - Use native Zsh unique array assignment for PATH: `typeset -gU path PATH; path=( ... $path )`.
2. **`zshrc` Plugin & Activation Ordering**:
   - Use **Zinit** with Turbo mode (`wait'...' lucid light-mode`) for deferred plugins.
   - Synchronous loading is reserved for `powerlevel10k`, `zsh-vi-mode`, `OMZL::*`, `OMZP::aws`, `OMZP::azure`, `OMZP::terraform`, and `_fzf_init` (for prompt 1 consistency).
   - **Activate `mise` and `direnv` AFTER Zinit's `zsh-users+fast` (`zpcompinit; zpcdreplay`)**:
     - Running `mise activate zsh` before Zinit causes `mise` to invoke `compinit -i` without `~/.local/share/zinit/completions` in `fpath`, which both runs `compinit` twice and wipes `_comps[zinit]` (`zi` completion) when `zpcompinit` reloads `~/.zcompdump`.
     - Running `direnv hook zsh` after `mise` ensures `direnv` resolves directly to its binary instead of going through the `mise` shim.
   - Use `_lazy_cache_completion` for CLI tool completions:
     - Standard tools (`_lazy_cache_completion <cmd> <subargs...>`): caches output to `$ZSH_CACHE_DIR/completions/_$cmd` and maps `_comps[$cmd]="_$cmd"`.
     - Python argcomplete tools (`_lazy_cache_completion python <cmd>`): caches `register-python-argcomplete "$cmd"` and maps `_comps[$cmd]="_python_argcomplete"`.
3. **`zshaddhistory` Filter**:
   - Discards invalid command typos via `whence "$cmd"`.
   - Discards bare 1–2 char commands without arguments while expanding nested aliases (`kg` → `k get` → `kubectl`).

---

## 3. Design System & Theme Standards (Selenized Dark)

All tool themes must adhere strictly to Jan Warchol's canonical **Selenized Dark** color palette:

| Token       | Hex Value   | Usage                               |
| :---------- | :---------- | :---------------------------------- |
| `bg_0`    | `#103c48` | Main terminal & UI background       |
| `bg_1`    | `#184956` | Current line & highlight background |
| `bg_2`    | `#2d5b69` | Selection & frame borders           |
| `dim_0`   | `#72898f` | Comments & muted text               |
| `fg_0`    | `#adbcbc` | Primary text                        |
| `fg_1`    | `#cad8d9` | Bright text                         |
| `blue`    | `#4695f7` | Primary accent, logos, active tabs  |
| `cyan`    | `#41c7b9` | Status, sorters, indicators         |
| `green`   | `#75b938` | Success, additions, diff additions  |
| `red`     | `#fa5750` | Errors, deletions, diff removals    |
| `orange`  | `#ed8649` | Prompt suggestions, highlights      |
| `magenta` | `#f275be` | Keys, keywords, section headers     |

---

## 4. Build, Validation & Commit Guidelines

### Validation Commands

- **Validate Zsh Syntax**: `zsh -n zsh/zshrc && zsh -n zsh/zshenv`
- **Benchmark Zsh Startup**: `for i in {1..10}; do /usr/bin/time -f "%e" zsh -i -c exit 2>&1; done`
- **Validate Dotbot Symlinks**: `./install-standalone <config_name>` (e.g. `./install-standalone misc`)
- **Run Dotbot Unit Tests**: `cd meta/dotbot && hatch test`

### Commit Message Rules

- **Format**: Short, imperative, lowercase, no prefixes (e.g. `refactor zshrc and zshenv for performance`).
- **Review**: Always present the commit message to the user for approval before committing.

### GitHub Account Rule

- **Only use `thuandt`**: In this `dotfiles` repository, always use the `thuandt` GitHub account (never other accounts).
- Before running any `gh` CLI command, verify `gh auth status` and run `gh auth switch --user thuandt` if `thuandt` is not the active account.
