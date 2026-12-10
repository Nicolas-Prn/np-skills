---
name: devbox
description: "Nicolas's code lives on devbox, a remote dev machine reached with `ssh devbox`, not on the Mac. Use whenever a task touches one of his repositories or projects (reading, explaining, reviewing, tutoring on, building, testing, running or training code), whenever he mentions devbox, remote SSH or ~/code, and whenever a repository he names is not found locally."
---

# devbox: working on code that lives remotely

devbox is Nicolas's remote coding machine. His repositories and toolchains are there; the Mac holds the editor (VS Code Remote-SSH) and his notes. **The code stays remote**: every read, search, build and run goes through `ssh devbox`, and the Mac keeps zero copies of the code (no clone, scp, rsync or download of a repository, a dataset or build output).

**First, check where you run**: if `hostname` prints `devbox`, you are already inside it. Work locally as usual and skip the rest of this skill.

**Sandboxed clients** (Claude Desktop / Cowork, or any client where `ssh devbox` fails because the name does not resolve or `ssh` is missing): use the `run` tool of the `devbox` MCP server instead. It is the same thing as `ssh devbox`: `run(command="cd ~/code/<repo> && git status")`, and for multi-line work `run(command="bash -s", stdin="<script>")` or `run(command="python3 -", stdin="<script>")`. Everything below applies, with `ssh devbox '<cmd>'` read as `run(command="<cmd>")`. If neither works, say so and stop.

**Then read the machine's own guide** once per session: `ssh devbox 'cat /etc/devbox/README.md'`. It lists where repositories and data go, the available toolchains and how to start long jobs. It is the source of truth for anything specific to the machine.

## Driving it

The remote login shell is zsh. One-liners go in single quotes; anything multi-line, with globs or nested quotes, goes through bash on stdin so quoting stays predictable:

```bash
ssh devbox 'cd ~/code/<repo> && git status --short && git log --oneline -10'
ssh devbox 'cd ~/code/<repo> && rg -n "pattern"'
ssh devbox 'sed -n 1,120p ~/code/<repo>/src/Main.java'
ssh devbox bash -s <<'EOF'
cd ~/code/<repo>
make test
EOF
```

- **Read** with `cat`/`sed -n`/`rg`/`git show`; list files with `git ls-files` or `tree -L 2`.
- **Edit** only when the task is yours to edit (a tutoring skill keeps the repository read-only). Make the change on devbox: a short `python3` script fed with `ssh devbox python3 - <<'EOF'` that replaces an exact string and fails if it is missing, then show the result with `git diff` there.
- **Build, test, run** on devbox, with its toolchains.
- **Long jobs** (training, big builds, anything over a few minutes) run detached on devbox, as its guide describes, so they survive the Mac sleeping.
- **Show code to Nicolas** by quoting the relevant lines with their remote path (`~/code/<repo>/src/Main.java:42`); he opens them in VS Code on devbox.

## Boundaries

- Project work goes through `ssh devbox` only, never through other hosts.
- Notes, summaries and Obsidian content stay on the Mac as before; only the code is remote.
- `ssh devbox` hanging or refused: say so and stop, rather than falling back to a local copy.
