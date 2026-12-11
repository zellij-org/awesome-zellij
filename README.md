# Awesome [Zellij](https://github.com/zellij-org/zellij)

A list of resources for Zellij workspace: plugins, tutorials and configuration settings.

All the resources listed are community-driven: we cannot offer support but suggestions and comments are very welcome.

# Plugins

## Navigation

* [harpoon (⭐215)](https://github.com/Nacho114/harpoon) quickly navigate panes (clone of nvim's harpoon)
* [neolij (⭐32)](https://github.com/y2w8/neolij.nvim) Seamless Neovim/Zellij integration with built-in navigation, pane/tab management, and Lua scripting.
* [room (⭐301)](https://github.com/rvcas/room) quickly search and switch tabs 🖤
* [vim-zellij-navigator (⭐181)](https://github.com/hiasr/vim-zellij-navigator) Seamless navigation with vim in zellij
* [zellij-autolock (⭐166)](https://github.com/fresh2dev/zellij-autolock) Seamless Zellij: modes that follow your focus. Automatically locks Zellij when Vim, fzf, and other programs are in the focused pane, and unlocks at the shell prompt. Pairs well with [zellij.vim (⭐66)](https://github.com/fresh2dev/zellij.vim).
* [zellij-jump-list (⭐25)](https://github.com/blank2121/zellij-jump-list) navigate your motions from pane-to-pane (similar to Vim, Neovim, and Emacs jump list)
* [zellij-new-tab-next-to-current (⭐9)](https://github.com/vimkim/zellij-new-tab-next-to-current) creates new tabs next to the current tab instead of at the end of the tab bar
* [zellij-nvim-nav-plugin (⭐12)](https://github.com/sharph/zellij-nvim-nav-plugin) Another plugin for seamless navigation with neovim/vim windows
* [zellij-pane-picker (⭐37)](https://github.com/shihanng/zellij-pane-picker) quickly switch, star, and jump to panes with customizable keyboard shortcuts
* [zellij-leap](https://github.com/Picalines/zellij-leap) Switch to tabs / panes / sessions with as few keys as possible
* [zjpane (⭐13)](https://github.com/FuriouZz/zjpane) Navigate between zellij panes easily

## Session Management

* [lazy-zellij (⭐18)](https://github.com/Logos-Flux/lazy-zellij) an fzf session picker with live preview (tabs, per-pane commands, screen snapshot), systemd autostart, and remote sessions over SSH
* [noren (⭐3)](https://github.com/MaySeikatsu/noren) A sesh-style session manager for zellij - brush through the curtain into any project 
* [zbuffers (⭐24)](https://github.com/Strech/zbuffers) a minimal and convenient way to switch between tabs, inspired by Emacs vertico-buffers and Zellij session-manager
* [zellij-bookmarks (⭐46)](https://github.com/yaroslavborbat/zellij-bookmarks) manage command bookmarks and quickly insert them into the terminal
* [zellij-choose-tree (⭐47)](https://github.com/laperlej/zellij-choose-tree) quickly switch between sessions, inspired by tmux choose-tree
* [zellij-favs (⭐23)](https://github.com/JoseMM2002/zellij-favs) adds a way to save favorites sessions and flush the others
* [zellij-sessionizer (⭐92)](https://github.com/laperlej/zellij-sessionizer) create sessions based on folder names
* [zellij-switch (⭐48)](https://github.com/mostafaqanbaryan/zellij-switch) switching between sessions in CLI using `zellij pipe`
* [zellij-tabula (⭐8)](https://github.com/bezbac/zellij-tabula) automatically rename tabs based on the current working directory of the contained panes
* [zellij-worktree (⭐10)](https://github.com/sharph/zellij-worktree) A Zellij plugin for managing git worktrees
* [zjsh (⭐10)](https://github.com/saweima12/zjsh) a Zellij session launcher with project config, session discovery, resurrection support, zoxide integration, and fzf/gum support
* [zsm (⭐35)](https://github.com/liam-mackie/zsm) A zoxide-integrated session switcher with support for default layouts

## Status Bar

* [ade-zjstatus](https://github.com/ag14774/ade-zjstatus) a zjstatus fork for agentic development: shows what coding agents (Claude Code, OpenCode, …) are doing on each tab, and adds collapsible tab groups
* [zellij-cb (⭐53)](https://github.com/ndavd/zellij-cb) a customizable compact bar for Zellij
* [zellij-datetime (⭐52)](https://github.com/h1romas4/zellij-datetime) adds a date and time pane to your Zellij
* [zellij-load (⭐11)](https://github.com/Christian-Prather/zellij-load) show system resources such as CPU, memory and GPU usage. Similar to [tmux cpu-usage](https://github.com/dracula/tmux/blob/master/docs/CONFIG.md#cpu-usage---up)
* [zellij-status-bar-ng (⭐7)](https://github.com/fulldecent/zellij-status-bar-ng) a drop-in replacement for Zellij’s default status-bar plugin
* [zellij-what-time (⭐17)](https://github.com/pirafrank/zellij-what-time) shows host system date and/or time in the status bar. Inspired by zellij-datetime
* [zjhints (⭐14)](https://github.com/myah-mitchell/zjhints) adds mode-aware key binding hints, with keybind discovery, styling, width-aware fitting, and zellij nested session support
* [zjstatus (⭐1k)](https://github.com/dj95/zjstatus) a configurable, themeable statusbar plugin
* [zjstatus-hints (⭐88)](https://github.com/b0o/zjstatus-hints) adds mode-aware key binding hints to zjstatus
* [zj-status-bar (⭐36)](https://github.com/cristiand391/zj-status-bar) an opinionated fork of the compact-bar plugin


## UI & Modes

* [zellij-background-tint (⭐7)](https://github.com/MarcinOrlowski/zellij-background-tint) Subtly tint background color of opened panes to make them visually distinct
* [zellij-delaylock (⭐1)](https://github.com/codingfragments/zellij-delaylock) A simple plugin that would help to get back to locked mode after hitting the leader for tmux or unlock, timeout configurable
* [zellij-forgot (⭐260)](https://github.com/karimould/zellij-forgot) swiftly present and access your keybinds (and more)
* [zellij-getmode](https://github.com/chardskarth/zellij-getmode) a simple utility plugin that gets the current input mode of zellij
* [zellij-layoutswitch (⭐3)](https://github.com/sgtrusty/zellij-layoutswitch) switch between layouts and tab panes natively & efficiently without shell bloat.
* [zellij-newtab-plus (⭐14)](https://github.com/AlexZasorin/zellij-newtab-plus) create named tabs and navigate using zoxide in one keybind
* [zellij-tab-bar-indexed (⭐17)](https://github.com/ivoronin/zellij-tab-bar-indexed) a tab-bar plugin that adds numeric indices to tabs for quick navigation
* [zellij-tab-bar-ng (⭐1)](https://github.com/fulldecent/zellij-tab-bar-ng) a ribbon replacement for Zellij’s default tab-bar plugin. Click a tab, click `+`, and the line stays inside the screen.
* [zellij-tree-tabs](https://github.com/likemusic/zellij-tree-tabs) a sidebar showing tabs as a collapsible tree of groups, with each tab's panes, favorites on top, a keyboard mode, and Claude Code state on every pane
* [zellij-vertical-tabs (⭐67)](https://github.com/cfal/zellij-vertical-tabs) a plugin that displays tabs vertically as rows
* [zellij-workspace (⭐40)](https://github.com/vdbulcke/zellij-workspace) apply layouts to current session
* [zellij-zen (⭐1)](https://github.com/kxrur/zellij-zen) toggle the tab-bar and status-bar for a distraction-free "zen" mode
* [zjswitcher (⭐14)](https://github.com/WingsZeng/zjswitcher) automatically switch between normal mode and locked mode

## Search

* [grab (⭐24)](https://github.com/imsnif/grab) A fuzzy finder (files, structs, enums, functions) for Rust devs
* [monocole (⭐189)](https://github.com/imsnif/monocle) fuzzy find of file names and contents
* [zellij-history-selector (⭐8)](https://github.com/longhongc/zellij-history-selector) floating history picker for shell, IPython, SQLite, clipboard, and custom sources with preview and insert/copy/execute actions
* [zextract (⭐15)](https://github.com/codingfragments/zellij-zextract) popup selector that will identify different type of data elemtens and allow for an easy select and copy, heavily inspired by tmux-fingers, fzf-links and others but done in 100% rust and in one combined plugin. 

## Utilities

* [ghost (⭐68)](https://github.com/vdbulcke/ghost) spawn floating command terminal pane (interactive zrf)
* [multitask (⭐152)](https://github.com/imsnif/multitask) a mini-CI as a Zellij plugin
* [zellij-attention (⭐63)](https://github.com/KiryuuLight/zellij-attention) add notification icons to tab names when panes need attention, designed for Claude Code
* [zellij-bookmarks (⭐46)](https://github.com/yaroslavborbat/zellij-bookmarks) manage command bookmarks and quickly insert them into the terminal
* [zellij-link-extended (⭐3)](https://github.com/bezbac/zellij-link-extended) extends the built-in link plugin to open files, directories, and links via a configurable command
* [zellij-notepad (⭐11)](https://github.com/0xble/zellij-notepad) floating notepad pane with configurable editor, position, and timestamped notes
* [zellij-palette (⭐12)](https://github.com/timonwong/zellij-palette) a fuzzy command palette for pane, tab, session, and theme actions, with custom commands and shell-backed sources
* [zellij-playbooks (⭐20)](https://github.com/yaroslavborbat/zellij-playbooks) browse, select, and execute commands from playbook files directly in the terminal
* [zellij-qr-share (⭐9)](https://github.com/dbachelder/zellij-qr-share) show a web token as a QR code in the terminal for fast mobile authentication in the web UI.
* [zellij-send-keys (⭐25)](https://github.com/atani/zellij-send-keys) send text/commands to specific panes like tmux send-keys
* [zj-quit (⭐46)](https://github.com/cristiand391/zj-quit) a friendly `quit` plugin for zellij

## Coding Agent Management

* [multiplexer-sidebar](https://github.com/milanglacier/multiplexer-sidebar) a persistent sidebar (full or compact view) and floating dashboard with live preview for tracking coding agents and managing sessions across Zellij and tmux. Standalone Python script with zero dependencies, polished like a Ratatui or Bubble Tea app.
* [showy-quota (⭐26)](https://github.com/enieuwy/showy-quota) a standalone WASM status bar plugin showing live AI coding-plan quotas (Codex, Claude, Copilot, Gemini…), driven by CodexBar
* [opencode-zellij-namer (⭐66)](https://github.com/24601/opencode-zellij-namer) AI-powered dynamic session naming for [OpenCode](https://opencode.ai), automatically renames sessions based on project context
* [zellaude (⭐117)](https://github.com/ishefi/zellaude) a status bar plugin that shows Claude Code activity indicators on tabs
* [zellij-ai-session (⭐3)](https://github.com/snail-vs/zellij-ai-session) - Find, search and resume AI coding sessions (Codex, Claude Code, OpenCode etc.) by project directly inside Zellij.
* [zellij-ai-stats (⭐3)](https://github.com/ericviana/zellij-ai-stats) a themed powerline bar showing weekly quota usage and reset times for Claude Code and Codex, plus how many agent sessions are running
* [zj-agents (⭐7)](https://github.com/kaankoken/zj-agents) background engine + floating sidebar: classify coding-agent panes (Idle/Working/Blocked/Done) from process + viewport manifests, desktop notifications; Claude, Codex, Grok, Pi, OMP
* [zj-agent-mob (⭐10)](https://github.com/mohseenrm/zj-agent-mob) a floating panel tracking Claude Code and Codex agents across every session: live status, current task, jump-to-pane across sessions, approve/reject permission prompts, and kill runaways
* [zj-radar (⭐68)](https://github.com/marktoda/zj-radar) a pinned sidebar showing which AI agents (Claude Code, Codex) are working, done, or waiting for you across all tabs, with click-to-jump
* [zellij-wrangler (⭐1)](https://github.com/chrispository/zellij-wrangler) cross-pane/cross-tab/cross-agent communication for Zellij, inspired by herdr.

## External Tools

* [gitpod.zellij (⭐9)](https://github.com/gitpod-samples/gitpod.zellij) Zellij plugin for Gitpod, with .gitpod.yml tasks integration
* [jbz (Just Bacon Zellij) (⭐49)](https://github.com/nim65s/jbz) display your just commands wrapped in bacon
* [zellijira (⭐2)](https://github.com/dam4rus/zellijira) Manage sessions around on Jira issues
* [zellit (⭐24)](https://github.com/allisonhere/zellit) A terminal UI for creating, editing, and applying Zellij themes.
* [zellij-theme-configurator](https://rosmur.github.io/zellij-theme-configurator/) A web GUI for creating and exporting Zellij themes
* [zellij-vscode-toolkit (⭐10)](https://github.com/atoolz/zellij-vscode-toolkit) VS Code extension with IntelliSense, validation, hover docs, color preview, and snippets for Zellij config and layout files
* [zj-docker (⭐43)](https://github.com/dj95/zj-docker) display docker containers and perform basic operations
* [zj-git-branch (⭐9)](https://github.com/dam4rus/zj-git-branch) Manage git branches
* [zj-hooker (⭐2)](https://github.com/olekspickle/zj-hooker) Execute commmands and scripts on Zellij session attach/detach
* [zj-podman (⭐2)](https://github.com/blackfyre/zj-podman) display podman containers and perform basic operations

# Integrations

* [fzf-zellij (⭐15)](https://github.com/k-kuroguro/fzf-zellij) Shell script to start fzf in a Zellij floating pane.
* [theylix](https://codeberg.org/hobgoblina/theylix) Zellij, Helix, and various cli tools ([Yazi](https://github.com/sxyazi/yazi), [Lazygit](https://github.com/jesseduffield/lazygit), [LazySQL](https://github.com/jorgerojas26/lazysql), [Slumber](https://github.com/LucasPickering/slumber), [Serpl](https://github.com/yassinebridi/serpl), `git blame` via [Tig](https://github.com/jonas/tig)) as a zen-mode IDE
* [yazelix (⭐1.2k)](https://github.com/luccahuguet/yazelix) zellij, yazi and nushell adding a File Tree to Helix & helix-friendly keybindigs for zellij!
* [zeco (⭐80)](https://github.com/julianbuettner/zeco) Share your zellij session over the internet, easy and secure!
* [zellij-sessionizer (⭐48)](https://github.com/victor-falcon/zellij-sessionizer) A fuzzy finder-powered project switcher for Zellij sessions, inspired by [ThePrimeagen/tmux-sessionizer](https://github.com/ThePrimeagen/tmux-sessionizer)
* [zellij-urlview (⭐1)](https://github.com/VV0JC13CH/zellij-urlview) Quickly open displayed url(s)! Inspired by [tmux-urlview](https://github.com/tmux-plugins/tmux-urlview)
* [zellix (⭐51)](https://github.com/TheEmeraldBee/zellix) A nushell wrapper over helix that leverages the power of zellij to turn it into a plugin system!
* [zide (⭐344)](https://github.com/josephschmitt/zide) Zellij layouts + bash scripts to create an IDE-like file picker and editor workflow that works in any shell and with most any visual file pickers!
* [zj-cmd (⭐0)](https://github.com/tzeitim/zj-cmd) fzf command prompt for every zellij action, plus a searchable keybinding cheat sheet, in floating panes. Built live from your zellij install and config.
* [zrw (⭐3)](https://github.com/ivoronin/zrw) run commands in Zellij panes, wait for completion, and propagate exit codes
  
# Tutorials

## Basics

* [Zellij Basics](https://youtu.be/v8SqIHSDGvY?si=y-bfvVNgRCd_9vzb) - Effective setup and workflows, with introduction to session management, pane functionality,  terminal notifications and more.
* [Using and creating Layouts](https://zellij.dev/tutorials/layouts/)
* [Workflows and Tips for Code Reviews](https://youtu.be/a7RfcgYZye8?si=Lft3-tXeQeI1Dti3) - covering pane toggling and breaking, tab navigation and work with editor.
* [AI Management with Zellij](https://youtu.be/fC4MSQZOGME?si=LVRp1GE6wGnYrPr4) - covering multi-tab use, the Zellij inbox feature, sorting and session management.

## Plugins

* [A comprehensive walkthrough on developing Zellij plugins (⭐11)](https://github.com/Kangaxx-0/first-zellij-plugin)
* [Learnings from developing a zellij plugin](https://blog.nerd.rocks/posts/profiling-zellij-plugins/) an informative blog post from the creator of [zjstatus (⭐1k)](https://github.com/dj95/zjstatus)
* [Developing WebAssembly Rust plugins for Zellij](https://www.youtube.com/watch?v=pgNIcQ8rTXk) Aram Drevekenin's talk at RustLab 2023
* [How to use Zellij Switch plugin](https://mostafaqanbaryan.com/zellij-attach-plugin/) a blog post about using fzf and zoxide with zellij-switch

## Documentation and support

* [The zellij docs](https://zellij.dev/documentation/introduction)
* and of course the zellij [Discord](https://discord.com/invite/CrUAFH3) and [Matrix](https://matrix.to/#/#zellij_general:matrix.org) for questions, support and discussions
