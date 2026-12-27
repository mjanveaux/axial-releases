# Run the dev loop on your repository

The *dev loop* (`axial dev`) takes ready issues from your tracker and has agents
work them. It claims an issue, gives an agent its own git worktree, and opens a
pull request. It judges the result by what actually happened, such as a commit
or a passing check, not by what the agent says. If you allow it, another agent
reviews the pull request and the loop merges it.

This page gets it running on a repository that already uses axial. The full
contract is SPEC §25. Words you don't know are in the
[glossary](GLOSSARY.md).

Before you start you need:

- a tracker target in the repository's `.axial/config.toml`, and your own login
  plus an agent credential ([add a teammate](add-a-teammate.md) covers both);
- the tracker rules and skills set up with `axial integrate`
  ([prompting an agent §4](prompting-an-agent.md#4-set-up-the-repository-with-axial-integrate)).

## 1. Install what it runs

| For | Install | Sign in |
|---|---|---|
| agents on Claude | the `claude` CLI | `claude` once, interactively |
| agents on Codex | the `codex` CLI | `codex login` |
| agents on Pi (Linux only) | `pi`, see below | pi's own login |
| pull requests and merges | the `gh` CLI | `gh auth login` |

One of the three is enough. `claude` and `codex` have not been checked by a
supervised run on a Mac, so watch your first run there. A fourth, Google
Antigravity (`agy`), runs only on macOS and only for issues you admit by name
(SPEC §25, `[validation]`).

The loop always uses the **agent** credential. It finds it by itself, and refuses
a person's login. If the config file has a token named for a runtime
(`axial login --agent codex`), that runtime's workers write as that name.

## 2. Set up each runtime on this machine

These settings belong to the **machine**: `~/.config/axial/config.toml`, never
the repository. A committed file must not choose which program runs or which model
you pay for. Skip this section if `claude` or `codex` is on your `PATH` and you
are happy with its default account and model.

```toml
claude_path = "/usr/local/bin/claude"      # otherwise found on PATH
claude_config_dir = "/home/you/.claude"    # which Claude account agents use
codex_path = "/usr/local/bin/codex"
codex_home = "/home/you/.codex"
dev_skip_runtimes = "pi"                   # runtimes the repository lists but this machine lacks
```

**Pi** needs more, because axial builds its sandbox and its tracker connection:

```toml
pi_path = "/opt/pi-1.10.0/pi"
pi_mcp_adapter_path = "/opt/pi-mcp-adapter" # a pi-mcp-adapter checkout (contains index.ts)
pi_agent_dir = "/home/you/.pi/agent"        # optional; pi's account directory
```

- Only tested versions run: **0.84.2, 0.84.3, 0.87.1 and 1.10.0**. There is no
  override. Use pi 1.10.0 with pi-mcp-adapter 7.0.1 (`npm install -g
  @earendil-works/pi-coding-agent@1.10.0 pi-mcp-adapter@7.0.1`); the older ones
  can also use adapter 2.21.1.
- Every role profile needs a model, with the provider in its name, such as
  `anthropic/claude-sonnet-4-5`.

**Models.** A key names a role profile, and optionally a runtime and a risk tier:
`model_[<runtime>_]<profile>[_<tier>]`. `effort_*` keys work the same way.

```toml
model_claude_implementation_standard = "<claude model id>"
model_claude_review                  = "<claude model id>"
model_codex_review                   = "<codex model id>"
effort_codex_review                  = "high"
```

- Profiles: `planning`, `implementation_standard`, `implementation_high_risk`,
  `review`. Tiers: `routine`, `standard`, `high`, `critical`.
- A key with no runtime applies to every runtime. Model names belong to a vendor,
  so name the runtime if you use more than one.
- With no key, the runtime picks its own default. Pi refuses instead.

`axial dev resolve implementation-standard` shows which model would be used, and
why. Commands spell profiles with hyphens.

## 3. Declare the loop for this repository

```bash
axial dev init --project APP
```

This writes `.axial/dev.toml`, which you commit. It uses the first of claude,
codex and pi it finds (`--runtime` chooses), and fills in `[verify] commands` for
npm, Python, Cargo, Maven and Gradle projects. For a Node repository, after you
add `checks`:

```toml
project = "APP"
runtime = "claude"
workers = 1
reviewers = 0
worktrees = "../app-worktrees"     # keep this relative; the file is shared

[verify]
commands = ["npm test:*", "npm run build:*"]
checks = ["ci/test"]
```

- **`commands`** is permission: what an agent may run to check its own work. Read
  the ones it found, and add any that are missing.
- **`checks`** is proof: the names of the CI checks on a pull request, as GitHub
  shows them. `init` never writes these. Until you add them nothing counts as
  verified, and a person has to run and verify the repository's applicable
  gates against the exact commit before merging manually.

That is enough to start. The loop now opens pull requests, and you review and
merge them. Add the rest when you want it:

| To | Add |
|---|---|
| have an agent review each pull request | `reviewers = 1` and `[review] policy = "required"` |
| let axial merge through GitHub auto-merge, with branch protection and a required check | `[merge] mode = "strong"` |
| let axial merge without branch protection | `[merge] mode = "portable"` |
| cap the tokens agents spend | `[budget] issue_tokens` and `run_tokens` |
| skip issues that are not written up properly | `[dispatch] require_ready = true` |
| keep going when one issue fails to start | `[dispatch] on_failure = "continue"` |
| prepare each new worktree, such as installing packages | `[verify] seed = ["npm ci"]` |
| run a Docker Compose stack for each attempt | `[sandbox]` |
| post as a bot account, not as you | `[github] identity_env = "AXIAL_BOT_GH_TOKEN"`, and export that variable where the loop runs |

A different runtime is asked to review first. The one that wrote the change
reviews it, in a fresh session, only if no other can run. If you only have
Claude, say so and skip the wait:

```toml
[review]
policy = "required"
claude = ["claude"]
```

**Another forge.** The loop talks to the forge only through a program named `gh`,
and only through the calls listed in SPEC §36 (`forge-cli/6`). For Gitea or
Forgejo, put a program named `gh` that answers those calls first on `PATH`.

## 4. Check before you run

```bash
axial dev doctor
```

Fix any line that says `error`; that costs nothing now and an attempt later. A
`verify: warning` means `checks` is still empty, and `dispatch readiness:
advisory` is normal.

**Know what leaves the machine.** While an agent works, the loop pushes a
snapshot of its worktree to your remote every minute, under
`refs/axial/attempts/…`, so other workers can see which files it is changing.
That includes **uncommitted and untracked files**, but not files your
`.gitignore` matches. Put anything that must not leave there, such as a local
secret. `enabled = false` under `[coordination]` turns the snapshots off.

## 5. Give it work it can do

The loop takes the highest-priority issue that is ready: open, unclaimed, not
blocked, with no open decision. It passes over:

- an issue with no description;
- a parent whose children are still open;
- an issue with a hold label. Use `human-only` for a step only a person can do.
  The others are `needs-triage`, `needs-design`, `awaiting-promotion` and
  `needs-plan`; `axial dev fix` sets `autofix-tracking` itself.

A good issue says what to do, what not to touch, and how you will know it is done
([prompting an agent §5](prompting-an-agent.md#5-writing-an-issue-an-agent-can-act-on)).
Check one with `axial issue lint APP-12`.

## 6. Run it, and watch

```bash
axial dev run --issues APP-12,APP-13   # start small, in the foreground
axial dev run                          # everything that is ready, then stop
axial dev controller start             # in the background; keeps serving
axial dev status                       # what is running, and what is stuck and why
axial dev attach                       # follow the background one
axial dev stop                         # finish what is running, then exit
```

`dev controller start` also takes `--issues`, `--label`, and `--program <ID>` for
the children of one planning issue.

When the loop meets something it cannot decide, it files a *decision* on the
issue and moves on. Answer it on the web page, with `axial decision answer`, or by
replying to its email if your service sends them.

Two commands cover pull requests the loop did not open:

- `axial dev handover APP-12 --pr 118 --runtime claude` gives it one to review
  and merge.
- `axial dev fix --pr 118` makes one attempt at its failing checks and review
  comments. It never merges.

## 7. When something goes wrong

| You see | Do |
|---|---|
| `supervisor: stale` | the process was killed; a sleeping laptop counts. Start it again. It picks up what it can, and frees claims that have run out |
| a `stranded:` line, or `already claimed` on an issue nobody is working | run the two commands `axial dev status` prints: `axial issue claim … --take-over <attempt>`, then `axial issue release …` |
| the whole run stopped after one failure | that is the default, so a broken setup cannot burn through every issue. Fix the cause and run again, or set `on_failure = "continue"` |
| a runtime's usage limit was reached | the work waits, and resumes when the limit resets or on another runtime you listed |
| an agent could not run your tests | add the command to `[verify] commands` |

Never stop a run with `timeout` or `kill -9`. Use `axial dev stop` or Ctrl-C,
which finish and release cleanly.
