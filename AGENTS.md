# AGENTS.md

Instructions for coding agents working on Chaussettes.

## Project

macOS TUI to manage SSH SOCKS tunnels (`ssh -N -D`) and the macOS SOCKS proxy setting.
Main use case: reach work networks and equipment from abroad.

- Ruby, [`ratatui_ruby`](https://rubygems.org/gems/ratatui_ruby) for the UI (native extension)
- macOS only: uses `networksetup`, `route`, `lsof`, `netstat`, `ping`, `curl`, `ssh`

## Setup and commands

```bash
bundle install
bundle exec rspec          # test suite
./bin/chaussettes          # run the app (interactive TUI)
for f in lib/**/*.rb; do ruby -wc "$f" >/dev/null; done   # syntax + warnings
```

Ruby version: see `.ruby-version`. rbenv selects the version from the current directory.
`bin/chaussettes` does not load Bundler yet (#1): a run from outside the repo can use another
Ruby and other gem versions than `Gemfile.lock`. Test from the repo root with `bundle exec`.

## Layout

```
bin/chaussettes              entry point (often symlinked into ~/.local/bin)
lib/chaussettes.rb           requires, Chaussettes::App.launch
lib/models/server.rb         server config model + validation
lib/services/config_store.rb YAML persistence (~/.config/chaussettes/servers.yml)
lib/services/logger.rb       file logger (~/.local/share/chaussettes/logs/)
lib/services/proxy_manager.rb macOS proxy via networksetup
lib/services/ssh_tunnel.rb   ssh process, monitoring threads
lib/ui/tui_app.rb            TUI: render + event loop, modes :main / :form / :confirm
spec/                        RSpec, mirrors lib/
```

## Rules

### Side effects

The app changes system network settings and starts processes. In tests:

- Never call `ssh`, `networksetup`, `ping`, `curl`, `lsof`, `netstat` for real. Stub `spawn`, `` ` ``, `system`, `sleep`, `Process.kill` (see `spec/services/ssh_tunnel_spec.rb`).
- Never touch the user's config: `stub_const` `ConfigStore::CONFIG_DIR` / `CONFIG_FILE` to a temp dir (see `spec/services/config_store_spec.rb`).
- Do not run the app to "test" a change on a machine where you cannot restore the proxy setting.

### Security

- Never disable SSH host key checking (`StrictHostKeyChecking=no`, `UserKnownHostsFile=/dev/null`). Use `accept-new` (#3).
- Never build shell strings from user input. Use argv form: `spawn('ssh', *args)`, `system('networksetup', ...)`, `Open3` (#4).
- Never log secrets (passwords, OTPs, key contents).
- On exit or tunnel failure, the macOS proxy must be restored (#5, #6).

### Code

- Keep services free of UI code; the TUI calls services.
- New subprocess calls: check exit status, log stderr.
- Background threads: stoppable, joined on disconnect.
- No new gem without a reason in the PR description.

## Git workflow

- One branch + one pull request per change. Do not commit on `main`.
- Branch names: `fix/...`, `feat/...`, `docs/...`, `chore/...`.
- Commit messages: emoji prefix + imperative summary, e.g. `🐛 Restore proxy on quit`. Body: why, not what.
- Reference the issue: `Fixes #5`.
- Specs must pass before push.
- No AI attribution: no `Co-Authored-By` trailer, no "Generated with" line in commits, PRs, issues or comments.

## Communication style

Applies to issues, PRs, commit messages, code comments, docs.

- Short and technical. Readers are developers.
- Write in [ASD-STE100](https://www.asd-ste100.org/) Simplified Technical English: short sentences, one instruction per sentence, active voice, imperative for instructions, approved simple words, one term per concept.
- Facts first: problem, location (`file:line`), fix. No introductions, no summaries of what was just said.
- Use lists and code blocks rather than paragraphs.
- Give exact commands, error messages and versions.
- Add screenshots when relevant: any visible TUI change gets before/after screenshots in the PR. Update `docs/screenshot.png` when the main screen changes.
- Say what was not tested.
