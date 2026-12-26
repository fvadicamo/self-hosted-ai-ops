# 03 - tmux

Terminal multiplexer for persistent sessions on remote servers. Sessions survive SSH disconnections and allow splitting the screen into multiple panes. Essential for headless remote work.

This runbook installs tmux and applies an opinionated configuration that changes several defaults for comfort and usability, and enables capabilities (true color, system clipboard via OSC 52, extended keys, OSC/DCS passthrough, focus events) that modern interactive CLIs and TUIs rely on.

An [appendix](#appendix---memory-protection-for-panes) caps the memory of each pane with systemd, so that one runaway process cannot starve the machine or take every pane down with it. A [second one](#appendix---cpu-priority-between-panes) gives background panes a smaller share of the CPU, which `nice` alone may not do.

## Configuration choices

| Change | Default | This config | Why |
|--------|---------|-------------|-----|
| Prefix key | `Ctrl+B` | `Ctrl+A` | More comfortable reach on most keyboards |
| Mouse support | off | on | Scroll output, click to select panes |
| Split bindings | `"` and `%` | `\|` and `-` | Mnemonic: vertical bar, horizontal dash |
| Pane navigation | prefix + arrow | (kept default) | Considered binding `Alt+arrow` for prefix-less switching, but kept the default to leave `Option/Alt+Left/Right` available for shell word-jump (zsh/bash bind those to `backward-word`/`forward-word`) |
| Scrollback | 2000 lines | 10000 lines | Default is insufficient for long command output |
| Window numbering | starts at 0 | starts at 1 | Matches keyboard layout (1 is leftmost) |
| Aggressive resize | off | on | Resize panes to the currently active client instead of the smallest attached one (matters when reattaching from terminals of different size and when nesting tmux) |
| Status left | `[#S] ` | `[#H:#S] ` | Show hostname alongside session name; disambiguates which host you are on when nesting or attaching from elsewhere |
| Default terminal | `screen` | `tmux-256color` | Modern terminfo with extended capabilities (requires `ncurses-term`) |
| Terminal features | (auto-detected) | `RGB hyperlinks usstyle sync clipboard extkeys osc7` + `focus` | Advertise outer-terminal support so tmux forwards true color, OSC 8 hyperlinks, underline styles, synchronized output, OSC 52 clipboard, modified keys via CSI u, OSC 7 cwd reporting, and focus events |
| OSC/DCS passthrough | off | on | Allow inner programs to emit escape sequences directly to the host terminal (required by interactive CLIs and some TUIs that paint UI via OSC/DCS) |
| Focus events | off | on | Forward terminal focus-in/focus-out to inner programs (autosave, notifications, etc.) |
| Extended keys | off | on (server option) | Report modified keys (Shift+Enter, Ctrl+Shift+letter, ...) via CSI u so inner programs can distinguish them |

> Note on the outer terminal: capabilities advertised here only work end-to-end if the terminal emulator running on the client (iTerm2, Alacritty, WezTerm, kitty, GNOME Terminal, etc.) actually supports them and is configured to do so (true color enabled, clipboard access from terminal applications allowed, modifier reporting enabled). Check your terminal's documentation if a feature does not seem to work.

## Placeholders

The main runbook uses no placeholders. The [appendix on memory protection](#appendix---memory-protection-for-panes) uses one:

| Placeholder | Description | Example |
|---|---|---|
| `<PANE_MEMORY_MAX>` | Memory cap for a single pane (systemd size syntax) | `48G` on a machine with 256 GB of RAM |

---

## Install tmux

**Precondition:** Ubuntu 24.04 with apt available.

**Action:**

```bash
sudo apt install -y tmux ncurses-term
```

`ncurses-term` ships the `tmux-256color` terminfo entry used below.

**Verify:**

```bash
tmux -V
infocmp tmux-256color | head -1
```

Expected: `tmux 3.4` or newer, and the terminfo entry exists (no error).

---

## Write configuration

**Precondition:** tmux is installed. No existing `~/.tmux.conf` (or you are fine overwriting it).

**Action:**

```bash
cat > ~/.tmux.conf << 'EOF'
# Prefix: Ctrl+A
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# Mouse
set -g mouse on

# Window index from 1
set -g base-index 1
set -g pane-base-index 1
set -g renumber-windows on

# Mnemonic splits
bind | split-window -h -c '#{pane_current_path}'
bind - split-window -v -c '#{pane_current_path}'

# Pane navigation: keep the default `prefix + arrow`. Do NOT bind `M-arrow`:
# it would shadow `Option/Alt+Left/Right` which most shells bind to word-jump
# (`backward-word`/`forward-word`). For prefix-less pane nav consider vim-style
# `bind -n M-h/j/k/l` if you really want it without prefix.

# Scrollback
set -g history-limit 10000

# Resize panes to the currently active client (helps multi-client and nested tmux)
set -g aggressive-resize on

# Minimal status bar (hostname helps when nesting or attaching from elsewhere)
set -g status-style 'bg=colour235 fg=colour136'
set -g status-left '[#H:#S] '
set -g status-right '%H:%M %d-%b'
set -g status-right-length 30

# Terminal capabilities (true color, hyperlinks, system clipboard via OSC 52,
# synchronized output, extended keys via CSI u, OSC 7 cwd reporting)
set -g default-terminal 'tmux-256color'
set -as terminal-features 'xterm*:RGB:hyperlinks:usstyle:sync:clipboard:extkeys:osc7'
set -as terminal-features '*:focus'

# Passthrough OSC/DCS sequences from inner programs to the outer terminal
# (required by interactive CLIs and TUIs that paint UI via escape sequences)
set -g allow-passthrough on

# Forward terminal focus-in/focus-out events to inner programs
set -g focus-events on

# Report modified keys (Shift+Enter, Ctrl+Shift+letter, ...) via CSI u
set -s extended-keys on

# Reload config
bind r source-file ~/.tmux.conf \; display 'config reloaded'
EOF
```

**Verify:**

```bash
grep 'prefix C-a' ~/.tmux.conf
```

Expected output: `set -g prefix C-a`

---

## Verify tmux starts with the new config

**Precondition:** `~/.tmux.conf` exists with the configuration above.

**Action:**

```bash
tmux new-session -d -s test
tmux show-option -g prefix -t test
tmux show-option -g allow-passthrough -t test
tmux show-option -s extended-keys -t test
tmux kill-session -t test
```

**Verify:**

The output should show:

```
prefix C-a
allow-passthrough on
extended-keys on
```

---

## Quick reference

> Note: the prefix key is `Ctrl+A`, not the default `Ctrl+B`. On Mac, use the Ctrl key (not Cmd). The letter after the prefix is pressed in sequence, not simultaneously: press `Ctrl+A`, release, then press the next key.

### Session management

| Action | Command |
|--------|---------|
| New named session | `tmux new -s name` |
| List sessions | `tmux ls` |
| Attach to session | `tmux attach -t name` |
| Detach | `Ctrl+A` then `d` |
| Kill session | `tmux kill-session -t name` |

### Windows (tabs)

| Action | Keys |
|--------|------|
| New window | `Ctrl+A` then `c` |
| Next window | `Ctrl+A` then `n` |
| Previous window | `Ctrl+A` then `p` |
| Select window by number | `Ctrl+A` then `0-9` |
| Rename window | `Ctrl+A` then `,` |

### Panes (splits)

| Action | Keys |
|--------|------|
| Vertical split | `Ctrl+A` then `\|` |
| Horizontal split | `Ctrl+A` then `-` |
| Navigate panes | `Ctrl+A` then arrow |
| Close pane | `exit` or `Ctrl+D` |
| Toggle zoom (fullscreen pane) | `Ctrl+A` then `z` |

### Other

| Action | Keys |
|--------|------|
| Scroll mode (copy mode) | `Ctrl+A` then `[` |
| Exit scroll mode | `q` |
| Reload config | `Ctrl+A` then `r` |

---

## Nested tmux

You may end up with a tmux client running tmux on a remote host (a tmux pane attached over SSH to another tmux session). Two practical points apply:

**Sending the prefix to the inner tmux.** Both the outer and the inner tmux capture `Ctrl+A`. The `bind C-a send-prefix` line in the configuration above lets you forward it: press `Ctrl+A` twice, the first is consumed by the outer, the second is sent through to the inner. Alternatively you can use a different prefix for the inner instance (for example `set -g prefix C-b` only on the inner) to avoid having to double-tap.

**Capabilities must be on at every layer.** The terminal features advertised here (true color, extended keys via CSI u, OSC 52 clipboard, OSC/DCS passthrough, focus events) only work end-to-end if every tmux in the chain has them on, and if the outermost terminal emulator on the client supports them. A nested tmux that runs a different (older or default) configuration will silently strip features added by the outer layers.

The `aggressive-resize on` option also helps in this scenario: panes resize to the currently active client rather than to the smallest one attached, which is what you want when the inner session is being viewed through a single pane of the outer one.

---

## Appendix - Memory protection for panes

One runaway process in one pane (a test that reads an endless file, a parallel job started with too many workers) can take the whole machine down with it. Two things go wrong, and they need two different fixes:

1. **The machine starves before the kernel acts.** The kernel OOM killer only runs once memory is gone, and by then every other service has been slowed to a crawl for minutes.
2. **One OOM kill can stop every pane.** If the tmux server runs as a systemd service, the default `OOMPolicy=stop` turns a single OOM kill inside the service's cgroup into stopping the whole unit, and `KillMode=control-group` then kills every process in it.

The hook for both is how tmux places panes. On a systemd system, tmux built with systemd support (the Ubuntu package is) moves each new pane into its own transient scope, `tmux-spawn-<uuid>.scope`, in the user manager. The scope goes into the slice of the tmux server when the server itself runs under the user manager (for example `app.slice`, with a `tmux.service` unit), and into `app-tmux.slice` otherwise (a server started from an SSH login shell). A drop-in for the `tmux-spawn-` prefix applies to every one of those scopes wherever they land, so the cap is one file.

The move is attempted for every new pane, and each attempt can fail silently: tmux gives the user manager one second to answer and only logs a failure at debug level. A pane that was not moved stays in the tmux server's cgroup, without a cap. A check on one new window is therefore not enough: list what sits in the server's cgroup from time to time (command in [Known gap](#known-gap-only-the-first-process-of-a-pane-is-moved)).

Because the pane scopes live in the user manager, they also share its lifetime: without lingering, the user manager stops after your last logout and takes every pane with it, even when the tmux server itself was started from a login shell. Enable lingering for your user before relying on any of this:

```bash
loginctl enable-linger
loginctl show-user "$(id -un)" -p Linger   # expected: Linger=yes
```

> Note: this appendix applies to the user running tmux. Other users' panes, containers and processes started outside tmux are not covered: each needs its own cap.

### Check that panes get their own scope

**Precondition:** Ubuntu 24.04 (systemd 255, tmux 3.4) or another systemd distribution with cgroup v2.

**Action:**

```bash
ldd "$(command -v tmux)" | grep libsystemd
```

Then, from inside a **new** tmux window:

```bash
cat /proc/self/cgroup
```

**Verify:** `ldd` lists `libsystemd.so.0`, and the cgroup path ends in `/tmux-spawn-<uuid>.scope` (under `app.slice/` or `app.slice/app-tmux.slice/`). If `ldd` lists nothing, this tmux was built without systemd support and the rest of this appendix does not apply. If `ldd` lists the library but the path ends in something else (`tmux.service`, `session-<N>.scope`), the move failed. The move needs the user manager's bus: it fails, for example, when the tmux server started with neither `DBUS_SESSION_BUS_ADDRESS` nor `XDG_RUNTIME_DIR` in its environment, or when the user manager does not answer within the second. Fix that before going on, or the cap below covers nothing: restart the tmux server from an environment that has `XDG_RUNTIME_DIR` set, such as a normal SSH login or a systemd user service.

### Cap the memory of each pane

**Precondition:** panes get their own scope (previous step).

**Action:**

```bash
mkdir -p ~/.config/systemd/user/tmux-spawn-.scope.d
cat > ~/.config/systemd/user/tmux-spawn-.scope.d/memory.conf << 'CONF'
# Cap per tmux pane: a runaway process dies on its own before it starves the machine
[Scope]
MemoryMax=<PANE_MEMORY_MAX>
CONF
systemctl --user daemon-reload
```

New panes pick the cap up. Panes that already exist keep running without it until you set it at runtime:

```bash
for s in $(systemctl --user list-units --type=scope --plain --no-legend 'tmux-spawn-*' | awk '{print $1}'); do
  systemctl --user set-property --runtime "$s" MemoryMax=<PANE_MEMORY_MAX>
done
```

**Verify:** from inside a **new** window:

```bash
systemctl --user show "$(basename "$(cut -d: -f3 /proc/self/cgroup)")" -p MemoryMax -p DropInPaths
```

Expected: `MemoryMax=` with the cap in bytes, and `DropInPaths=` pointing at `tmux-spawn-.scope.d/memory.conf`.

> Note on sizing: pick the cap so that the services you must keep alive still fit while one pane sits at it. The cap is per pane, not a total: four panes at the cap add up to four times the cap. A limit on the parent slice would bound the sum; this appendix does not cover it.

> Note on `MemoryHigh`: leave it out of this drop-in. If you add the watcher described in [Going further](#going-further-act-before-the-cap), `MemoryHigh` on these scopes belongs to the watcher, which clears any value it finds outside its warning stage.

> Note on what happens at the cap: the whole pane dies, including any interactive program in it, because a scope stops on OOM (`OOMPolicy=stop` is the default for scopes). That is intended. Switching the scope to `OOMPolicy=continue` would let the kernel pick one victim among the pane's processes by OOM score, and it can pick your interactive program and leave the runaway alive. A whole dead pane is a clean state; a pane with the wrong survivor is not.

> Note on swap: `MemoryMax` limits RAM only. With swap enabled, a pane at the cap can keep growing into swap. Add `MemorySwapMax=0` to the same drop-in if you want the cap to be hard.

### Keep one OOM kill from stopping the tmux service

Only if you run the tmux server as a systemd user service (for example `tmux.service`); with lingering enabled (see above), such a service also starts at boot. If you start tmux from a login shell, skip this step.

**Precondition:** a user unit runs the tmux server. Replace `tmux.service` below if yours has another name.

**Action:**

```bash
mkdir -p ~/.config/systemd/user/tmux.service.d
cat > ~/.config/systemd/user/tmux.service.d/oom-policy.conf << 'CONF'
# One process killed by the OOM killer must not stop the tmux server and every pane
[Service]
OOMPolicy=continue
CONF
systemctl --user daemon-reload
```

**Verify:**

```bash
systemctl --user show tmux.service -p OOMPolicy
```

Expected: `OOMPolicy=continue`.

### Test the cap

**Precondition:** the cap is in place. This test causes a real OOM kill: any OOM alerting you run will fire.

**Action:** open a throwaway window and run, inside it:

```bash
SCOPE=$(basename "$(cut -d: -f3 /proc/self/cgroup)")
case "$SCOPE" in
  tmux-spawn-*.scope)
    systemctl --user set-property --runtime "$SCOPE" MemoryMax=512M MemorySwapMax=0
    python3 -c 'b = b"x" * (1 << 30); print("SURVIVED", len(b))' ;;
  *) echo "not a pane scope ($SCOPE), stopping" ;;
esac
```

The `case` is not decoration: in a pane that was not moved, `$SCOPE` is the cgroup the pane was left in (the tmux server's `tmux.service`, or a login session's scope), and capping that at 512M would take down everything in it, which is the failure this appendix prevents.

**Verify:** the window disappears. From another pane, `tmux ls` still lists your sessions, and `journalctl --user --since -5min -g 'tmux-spawn.*oom-kill'` shows a `tmux-spawn-<uuid>.scope: Failed with result 'oom-kill'` line. Then the control case: in a new window, run only the `python3` line, without lowering the cap. Expected: `SURVIVED 1073741824`. A test that only checks the first half would also pass if nothing were capped and the window had closed for another reason.

### Known gap: only the first process of a pane is moved

tmux moves the pane's first process into the new scope **after** starting it. Anything that process forks before the move stays in the tmux server's cgroup, outside the cap. An interactive shell is moved before you type anything, so the commands you type are covered. A command given directly to tmux is often not:

```bash
tmux new-window 'some-cli --with-children'   # children forked at startup stay outside the cap
```

Two ways to close it:

- open the window with a shell and type the command in it;
- or give the command a capped scope of its own from the start (the scope is named `run-<id>.scope`, so the `tmux-spawn-` drop-in does not apply and the cap goes on the command line):

  ```bash
  tmux new-window 'systemd-run --user --scope --quiet -p MemoryMax=<PANE_MEMORY_MAX> -- some-cli --with-children'
  ```

To see what escaped, list the processes in the tmux server's cgroup:

```bash
cat "/sys/fs/cgroup$(cut -d: -f3 /proc/"$(tmux display -p '#{pid}')"/cgroup)/cgroup.procs" | xargs -r ps -o pid,ppid,cmd -p
```

With a `tmux.service` unit it should contain the tmux server and nothing that belongs to a pane. With a server started from a login shell the cgroup is the login session's scope, which also holds that shell and whatever else the session runs. Memory charged before a process is moved stays charged where it was: cgroup v2 does not move charges.

### Going further: act before the cap

The cap protects the machine but kills the whole pane. For panes that hold long-lived interactive work (an AI coding agent with background jobs, a REPL with state), a stage before the cap lets you stop only the job that grows. Off-the-shelf tools do not do this: `earlyoom` watches available memory system-wide and kills the process with the highest OOM score (usually the largest); `systemd-oomd`, on a unit with `ManagedOOMMemoryPressure=kill` or `ManagedOOMSwap=kill`, picks a descendant cgroup and sends SIGKILL to every process in it, which for a pane is the whole pane again.

The pattern, if you write your own watcher (a small polling service is enough):

- **Measure unreclaimable memory, not `memory.current`.** Subtract `inactive_file`, `active_file` and `slab_reclaimable` (from the scope's `memory.stat`) from `memory.current`. Page cache counts towards `memory.current` and the kernel frees it on its own, so a pane that has only read many files looks close to the cap when it is not.
- **Warn first, then brake.** At a warning threshold, notify and set a brake on that pane's scope with `systemctl --user set-property --runtime`, giving `MemoryHigh=` a value a little under the cap. Go through systemd rather than writing `memory.high` directly: the user manager reverts direct writes at the next `daemon-reload`. The brake throttles every process in the pane that allocates, new commands included, so remove it as soon as memory goes back down, and also when there is nothing left to terminate. On every poll outside the warning stage, clear any `MemoryHigh` you find, so a crash of the watcher cannot leave a brake behind.
- **Terminate the largest job, not the pane.** At a higher threshold (or when the pane keeps growing above the warning), send SIGTERM to every process of the largest *process session* in the scope, then SIGKILL to what is left after a grace period. Use the session (`setsid`) rather than the process group: `timeout` creates a process group of its own, and killing only that group lets the rest of the command line carry on. This assumes that the tool driving the pane starts each command as the leader of a session of its own, which is what some AI coding agents do with their shell commands; check yours with `ps -o pid,sid,pgid,cmd` while it runs one. Commands typed in the pane's own shell share the pane's session: for those, go down to the process group (one per shell job). Never signal the pane's first process, the interactive program, or their ancestors. Open a pidfd on each target first (`pidfd_open`), then re-check its start time and cgroup, then signal through the pidfd (`pidfd_send_signal`): a re-check followed by a plain `kill()` still leaves a window in which the PID can be recycled.
- **Leave the kernel cap as the last line.** The watcher polls; a job that allocates fast enough can still reach the cap between two polls.
- **Run the watcher as the same user, not as root**: the kernel then guarantees it cannot signal anyone else's processes. A system unit with `User=` set to your user does that and can also set a negative `OOMScoreAdjust=` (a user unit cannot lower it), so the watcher survives the shortage it is there to handle. To reach the user manager for the brake, set `XDG_RUNTIME_DIR` in the unit to your user's runtime directory (`/run/user/` followed by your UID). That directory, and the user manager behind it, exist without a login only with lingering enabled (see above).

## Appendix - CPU priority between panes

On a machine that runs heavy background work in some panes, `nice` looks like the way to keep the other panes responsive. When each pane has its own scope, it works only until systemd turns on the `cpu` controller for those scopes, which it does as soon as **one** unit in the same slice has a CPU setting such as `CPUWeight=`. While such a unit exists, `nice` ranks processes only **inside the same cgroup**, and between cgroups the kernel shares the CPU by weight. Every scope starts with the same weight (100), so a pane full of `nice 19` jobs takes as much CPU as the pane you are typing in.

Measured with the controller on and two busy loops pinned to one core, for six seconds:

| Where the two loops run | First loop | Second loop |
|---|---|---|
| two cgroups, `nice 0` and `nice 19` | 3.0 s | 3.0 s |
| the same cgroup, `nice 0` and `nice 19` | 5.9 s | under 0.6 s |
| two cgroups, `CPUWeight=100` and `CPUWeight=20` | 5.0 s | 1.0 s |

**Precondition:** panes get their own scope ([check](#check-that-panes-get-their-own-scope)).

**Action:** from inside the background pane:

```bash
SCOPE=$(basename "$(cut -d: -f3 /proc/self/cgroup)")
case "$SCOPE" in
  tmux-spawn-*.scope) systemctl --user set-property --runtime "$SCOPE" CPUWeight=20 ;;
  *) echo "not a pane scope ($SCOPE), stopping" ;;
esac
```

**Verify:**

```bash
cat "/sys/fs/cgroup$(cut -d: -f3 /proc/self/cgroup)/cpu.weight"   # expected: 20
```

The weight only matters when the CPU is contended: on an idle machine the pane still uses all it can. It is lost when the pane closes, and a new pane starts at 100 again, so put the command in whatever launches your background panes. Do not put it in the `tmux-spawn-.scope.d` drop-in: every pane would get the same weight, and `nice` would stop counting between panes.
