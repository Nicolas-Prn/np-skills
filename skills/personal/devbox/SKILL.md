---
name: devbox
description: "Nicolas's code lives on devbox, a remote dev container reached with `ssh devbox`, not on the Mac. Use whenever a task touches one of his repositories or projects (reading, explaining, reviewing, tutoring on, building, testing, running or training code), whenever he mentions devbox, remote SSH or ~/code, and whenever a repository he names is not found locally."
---

# devbox: working on code that lives remotely

devbox is Nicolas's coding station: a container on his home server atlas, reached over Tailscale. His repositories, toolchains and GPU are there; the Mac only holds the editor (VS Code Remote-SSH) and his Obsidian vault. **The code stays remote**: every read, search, build and run goes through `ssh devbox`, and the Mac keeps zero copies of the code (no clone, scp, rsync or download of a repository, a dataset or build output).

**First, check where you run**: if `hostname` prints `devbox`, you are already inside it. Work locally as usual and skip the rest of this skill.

## Layout

| Path on devbox | What |
|---|---|
| `~/code/<repo>` | Repositories (SSD). Not backed up: work is safe once pushed to GitHub. |
| `/data` | Large datasets and outputs (data mirror, nightly snapshots). |
| `~/runs/` | Logs of detached runs started with `atlas-run`. |

To find a repository: `ssh devbox 'ls ~/code'`. Clone new ones there with `ssh devbox 'cd ~/code && git clone git@github.com:Nicolas-Prn/<repo>.git'` (devbox has its own GitHub key and git identity).

## Driving it

The remote login shell is zsh. One-liners go in single quotes; anything multi-line, with globs or nested quotes, goes through bash on stdin so quoting stays predictable:

```bash
ssh devbox 'cd ~/code/<repo> && git status --short && git log --oneline -10'
ssh devbox 'cd ~/code/<repo> && rg -n "pattern" --type java'
ssh devbox 'sed -n 1,120p ~/code/<repo>/src/Main.java'
ssh devbox bash -s <<'EOF'
cd ~/code/<repo>
mvn -q test
EOF
```

- **Read** with `cat`/`sed -n`/`rg`/`git show`; list files with `git ls-files` or `tree -L 2`.
- **Edit** only when the task is yours to edit (a tutoring skill keeps the repository read-only). Make the change on devbox: a short `python3` script fed with `ssh devbox python3 - <<'EOF'` that replaces an exact string and fails if it is missing, then show the result with `ssh devbox 'cd ~/code/<repo> && git diff'`.
- **Build, test, run** on devbox, where the toolchains are: Java 21 + Maven + JFlex, Python (`python` is the shared env with PyTorch on the AMD GPU; `uv` for project envs), Node 24, Rust (`cargo`), gcc/clang/cmake, `gh`.
- **Long jobs** (training, big builds, anything over a few minutes) run detached so they survive the Mac sleeping: `ssh devbox 'cd ~/code/<repo> && atlas-run -- python train.py'` or `atlas-run notebook.ipynb`; follow with `ssh devbox 'tail -n 30 ~/runs/<name>.log'`.
- **Show code to Nicolas** by quoting the relevant lines with their remote path (`~/code/<repo>/src/Main.java:42`); he opens them in VS Code on devbox.

## Boundaries

- `ssh devbox` only. `ssh atlas` is the host itself (root through sudo) and belongs to the atlas repository's infrastructure work, not to project work.
- Notes, summaries and Obsidian content stay on the Mac as before; only the code is remote.
- `ssh devbox` hanging or refused: Tailscale is probably off on the Mac (`/Applications/Tailscale.app/Contents/MacOS/Tailscale status`). Say so and stop instead of falling back to a local copy.
