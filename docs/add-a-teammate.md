# How to add a teammate to an axial organization

This page is for two people: the **admin** of an organization on the hosted
service, and the **teammate** joining it, who may be starting from nothing on a
Mac. At the end the teammate can sign in, see the project, close tickets as
themselves, and run agents that write as agents.

Words you don't know are in the [glossary](GLOSSARY.md). You need an axial
that keeps a person's and an agent's credentials apart: `axial config` prints a
`credential_kind:` line if yours does.

## The shape you are building

A teammate is two identities, and they stay apart:

| Who | Credential | Comes from | Used by |
|---|---|---|---|
| the teammate | their own login, 30 days | `axial login` | their shell, the web page |
| each of their agents | an agent token, 90 days | the same `axial login`, or `axial login --agent` | that agent's process only |

A review gate can ask for a person's approval, and an agent running on a
person's login could give it. Storing two credentials does not by itself prevent
that: ordinary commands use the person's unless told otherwise, and `--human`
selects it anyway. Agent sessions must use the agent credential, and an agent that should
not be able to approve must have no access to the person's.

When your login ends, run `axial login` again. It also renews any agent token of
yours that is about to expire.

Give each person's agents their own names, such as `claude-dana` and
`codex-dana`. The name is the agent: if two people both call theirs `claude`,
the tracker sees one agent.

## Admin: invite them

1. Open **https://axial.airforge.io/account**.
2. Under **Team**, enter their GitHub username, a role and the workspace they
   will work in. A **Member** can do everything the teammate needs below,
   including authorizing their own agents. An **Admin** can also invite people,
   issue tokens on this page, and revoke anyone's.
3. Choose **Send invite**, then send them the message the page shows. The page
   does not email it.

Invite them **before** they first sign in; they then join your organization at
that sign-in. If they signed in first:

- They were asked whether they are joining a team or starting their own. If they
  are waiting, they choose **Check again** once you have sent the invite.
- If they already have an account, they see the invite the next time they sign in
  through the browser (sign out at `/auth/logout` first), and must choose
  **Join**. **Decline** removes the invite, and you would have to send another.
- If they started an organization by mistake, they can delete it from their
  account page while it is empty.

Do not use `axial admin principal create --kind human` for this. It creates a
person with no GitHub identity, who can never sign in.

## Teammate: install and sign in

1. Install axial. You do not need GitHub access. There is no build for Intel
   Macs; there, build from source, which does
   need access to the private repository.

   ```bash
   curl -fsSL https://github.com/mjanveaux/axial-releases/releases/latest/download/install.sh | sh
   ```

   If `~/.local/bin` is not on your `PATH`, the installer prints the line to add.

2. Open **https://axial.airforge.io/** and choose **Sign in with GitHub**. That
   joins you to the admin's organization.
3. In a terminal, run:

   ```bash
   axial login --github
   ```

   Open the URL it prints in the same browser and type the code. Leave **Also
   authorize coding agents on this machine** ticked, name the agent
   `claude-dana`, and approve. Your login and the agent's token are both saved in
   `~/.config/axial/config.toml`, under separate keys.

Do **not** set `AXIAL_ACTOR` in your shell profile. Your login already knows who
you are, and an agent's name there would put it on your own commands.

## Teammate: tell each agent which credential is its own

Set `AXIAL_CREDENTIAL=agent` in the agent's environment only. For Claude Code,
put it in the repository's `.claude/settings.json` or your own
`~/.claude/settings.json`:

```json
{ "env": { "AXIAL_CREDENTIAL": "agent" } }
```

It is not a secret; the token stays in the config file. `axial integrate
--runtime claude` writes this file if the repository has none. `axial mcp` and
`axial dev` use the agent's credential on their own.

**A second agent on the same machine** gets its own token, with no browser:

```bash
axial login --agent codex-dana
```

Then also set `AXIAL_ACTOR=codex-dana` in that agent's environment. That is what
picks its token over the first one.

## Teammate: check it

In your own shell:

```bash
axial config    # credential_kind: human (default)
axial whoami    # kind: human, and your own name
axial doctor    # every line ok
```

As the agent:

```bash
AXIAL_CREDENTIAL=agent axial whoami    # kind: service, actors: claude-dana
```

## Working a ticket, and closing it

Your agents claim and implement (`axial next --project APP --lease 2h`). You
read the result with `axial context APP-42 --full`, then approve and close as
yourself:

```bash
axial issue approve APP-42
axial issue close APP-42 --expect-status in_progress --from-merge
```

A person's close counts as its own review run, from the terminal or the web page.

To make a person's approval a requirement, have the agent that did the work run
`axial issue review APP-42 --separation fresh-attempt --human-approval`.
`--separation different-principal` asks for a different account instead. It cannot
tell apart agents whose token the account page marks **shared agent account**;
for those, issue a new token for the same name and revoke the old one.

## When something is off

| You see | It means | Do |
|---|---|---|
| no form to issue a token on the account page | you are a Member | run `axial login` on the machine to authorize its agents |
| `not permitted to act as "…"` | your credential and your `AXIAL_ACTOR` disagree | `axial whoami` lists who you may act as; unset `AXIAL_ACTOR`, or set it to one of those |
| `requires review by a different attempt` when an agent closes | the agent that did the work is closing it | have a different run review it, started with `axial attempt start --role review`, or close it yourself |
| `credential_kind: agent (…; none stored …)` | the agent has no token on this machine | run `axial login` again with the box ticked, or `axial login --agent <name>` |
| `human approval must be recorded by a human principal` | an agent's credential ran `issue approve` | run it in your own shell |
