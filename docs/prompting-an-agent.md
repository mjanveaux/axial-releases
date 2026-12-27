# How to prompt an agent with axial

This page is for the person who runs an agent (Claude Code, Codex, or anything
that can call a CLI) and wants it to use axial well. It covers a session you
launch by hand. To have axial launch the agents, see
[Run the dev loop](dev-loop-quickstart.md). Words you don't know are in the
[glossary](GLOSSARY.md).

## 1. One-time setup

**The repository says where the tracker is.** Commit this, and nothing else in
it. A token or a name in this file is an error.

```toml
# .axial/config.toml
db_url = "https://axial.airforge.io"
workspace = "myteam"
```

**The machine holds the credentials.** Run `axial login`. It signs you in and,
if you leave the box on the approval page ticked, authorizes an agent as well.
The two are kept apart, so `issue approve` and `issue close` in your shell record
you, and the agent's work records the agent.

**The agent asks for its own.** Set `AXIAL_CREDENTIAL=agent` in the agent's
environment only: the `env` block of Claude Code's `settings.json`, or the
command that launches it. It is not a secret. `axial mcp` and `axial dev` do this
by themselves.

The token decides the agent's name. Set `AXIAL_ACTOR` only for a local `file:`
database, which has no accounts, or to choose between several agents' tokens on
one machine (`axial login --agent <name>` adds one). Set it in that agent's own
environment, never as `actor` in the machine's config file, which also applies
to your commands.

Never export `AXIAL_DB_TOKEN` from a repository `.envrc` or shared login shell.
It overrides every stored credential, yours and the agent's, so commands can
run with the wrong token. Only `--human`, and the human-only commands on an
interactive terminal, ignore it.

**Check it.** Have the agent run these before its first write:

```bash
axial config     # every setting and where it came from; no network
axial doctor     # connection, schema, and the workspace's projects
axial whoami     # the account, and the name it writes as
```

If any of them shows something you did not expect, stop. Never let an agent "fix"
it by pointing at another database or creating a workspace.

## 2. Every session: start an attempt

An *attempt* is one run of an agent. Review gates compare attempts, so a session
with none, or with another session's, cannot pass one. Start it when you launch
the agent, once:

```bash
axial attempt start -- claude
axial attempt start --role review -- codex     # a reviewer, launched separately
```

- `axial attempt resume` continues a session after a crash or context reset;
  `start` always makes a new one.
- Never start one in `.envrc`. A reviewer opened from the implementer's shell
  would inherit the implementer's attempt.
- Never change it inside a session to get past a gate. The gate is telling you
  the review is not independent.

## 3. The loop the agent lives in

```bash
axial next --project APP --lease 2h       # pick the best ready issue and claim it
axial context APP-42 --full               # one read: ownership, handoff, history
axial issue update APP-42 --status in_progress --expect-status todo

git checkout -b claude/APP-42-short-description
# work; commits carry the trailer  Axial: APP-42
# open the PR titled  [APP-42] Short description  with a body line  Axial: APP-42

axial ref add APP-42 --relation produces --kind pr --target <pull request url>
axial verify APP-42                       # checks file-based acceptance criteria

# after the PR merges
axial issue close APP-42 --expect-status in_progress --from-merge
```

To work a given issue instead, use these two commands in order:

```bash
axial context APP-42 --full
axial issue claim APP-42 --lease 2h
```

`--from-merge` reads the pull request you recorded, confirms in git that it
merged, and keeps the merge commit as proof.

When the agent must stop early, it leaves a *handoff*, which is what the next
session reads first:

```bash
axial issue release APP-42 \
  --done "what is complete" \
  --remaining "what the next one should do" \
  --gotchas "risks, or anything not obvious"
```

An agent should never:

- **Guess an id.** `issue create` prints the id. Someone else may have taken the
  next number.
- **Close on an open PR.** Until it merges the issue is `in_progress`.
- **Quietly reopen** a `done`, `blocked` or `canceled` issue. Say so and ask.
- **Poll with `sleep`.** `axial issue await APP-42 --until done` waits for an
  issue, and exits 5 if it runs out of time. For anything outside axial (CI, a
  review, a merge), note what you are waiting for, then do other work or release
  the issue.
- **Change its name** to make a review look independent. The gate compares
  attempts, not names, and the log keeps the change.

## 4. Set up the repository with `axial integrate`

`axial integrate` writes the tracker rules, the MCP config and the skills into
your repository, and keeps them current. Commit `.axial/config.toml` first, then:

```bash
axial integrate --agents-md --issue-key APP --branch-prefix claude/ \
  --runtime claude --skills --scaffold playbook
```

- **`--agents-md`** writes a tracker section in `AGENTS.md`, between two marker
  lines, and a one-line `CLAUDE.md` that imports it if there is none. It covers
  what §3 above says. Everything outside the markers is yours. Do not paste a
  copy by hand: nothing keeps it current, and integrate will not take it over.
  If repository-specific rules grow past about a hundred lines, link to
  SPEC.md and DOGFOOD.md instead of restating
  them.
  `--instructions-file CLAUDE.md` puts the section in another file.
- **`--issue-key`** names your project. You can leave it out if `.axial/dev.toml`
  sets `project`.
- **`--runtime claude`** writes `.mcp.json`, and `.claude/settings.json` with
  `AXIAL_CREDENTIAL=agent` if you have no such file. If you have one, it prints
  the line to add. `codex`, `pi` and `agy` do not read MCP config from a
  repository, so for them it writes a file to copy from and an `activate:` line
  that says what to do.
- **`--skills`** installs axial's agent skills under `.agents/skills/`, for
  designing a feature, planning a program of issues, and checking whether work is
  really done. With `claude` it links them under `.claude/skills/`.
- **`--scaffold playbook`** writes a starting `docs/PLAYBOOK.md` once. After that
  it is yours.

It also always writes `AXIAL-INTEGRATION.md`, a short contract for agents, and
`.axial/integration.toml`, which records what it wrote. Commit both.

**If Linear stays your tracker,** add `--mode sidecar --provider linear`. People
keep planning in Linear, and axial covers claims, decisions, handoffs and closes
for the linked issues.

`axial integrate --check` reports anything out of date. Run plain `axial
integrate` after upgrading axial. The full contract is SPEC §33.

## 5. Writing an issue an agent can act on

An agent reads the issue description as its brief, so this is where the prompting
really happens. When the scope changes, edit the description
(`issue update --description-file`); the old text stays in its history. Do not add
"ADDENDUM" comments.

**Title:** the result, not the activity. "The export includes closed issues"
beats "Look into export".

**Description:** label these three, because `axial issue lint` looks for them:

- **Objective:** what exists when this is done, in one paragraph.
- **Scope:** what may change. Name files or packages if you know them.
- **Exclusions:** what must not change, just as concretely. Agents widen the
  scope when nothing tells them where it ends.

Then link the ADR, spec section or earlier issue whose rules apply. Leave out the
conversation that led here and anything the code already says. Include a rejected
alternative only when the agent would otherwise propose it again.

**Done when:** make the checks acceptance criteria, so the issue cannot close
without them:

```bash
axial issue create APP "The export includes closed issues" \
  --description-file brief.md --require-ready \
  --ac reference-present=pr \
  --ac check-run-passes=test        # CI check "test" passed on the PR's final commit
```

`--require-ready` refuses an issue that is not written up properly. For one that
already exists, use `axial issue lint APP-42` and `axial ac add`. For a document,
`--ac file-exists=docs/export.md` is enough. For behaviour, use a CI check: a file
that exists proves nothing about whether it works. If the repository has no
observable CI check, make a test-file criterion advisory; name the passing test
run and exact commit in the close evidence.

**Order is an edge, not a sentence.** "Do B after A" is `axial issue block APP-B
--by APP-A`, or `--blocked-by APP-A` when you create it. `axial next` cannot read
"after". Work that needs several pull requests is a parent issue with one child
for each (`--parent APP-P`).

## 6. Prompts that work

Prompts are short when the rules live in AGENTS.md and the brief lives in the
issue:

> Take the next task in APP.

> Work APP-42.

> Review APP-42.

> APP-42's PR merged. Close it.

> Split APP-40 into children, one per PR, with dependency edges. Do not implement
> anything.

And some that cause trouble:

> Close APP-42, the PR is open. *(there is no proof yet)*

> Use another name for the review. *(a new name is not an independent review)*

> Just create APP-43 for that. *(a guessed id)*

> Check every 20 minutes until the PR merges. *(the agent as a timer; have it
> stop, and ask again after the merge)*

## 7. Under MCP instead of the CLI

An agent that speaks MCP gets the same tracker operations as tools:

```bash
axial attempt start --role implement -- axial mcp
```

One process has one name, one attempt and one workspace. `config`, `doctor`,
`verify`, `sync-git`, `watch`, `export` and `import` stay CLI-only, so a session
that needs them runs the CLI too.

## 8. Where to go next

- [Run the dev loop](dev-loop-quickstart.md), to run agents unattended.
- Role profiles: the kinds of session a task can need, and
  its risk tier.
- DOGFOOD.md and prompts/: how axial's
  own development uses axial, with the prompt templates.
