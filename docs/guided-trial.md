# Guided trial: see axial stop four agent failures

About 15 minutes, one machine, no account. You will make three small tasks, then
watch axial prevent the four mistakes that make a group of agents lose work:

1. two agents take the same task (double claim);
2. an agent dies and its task is stuck forever (stale lease);
3. a new agent starts a task with no idea what the last one did (lost handoff);
4. a task is called "shipped" with nothing to show for it (unsupported closure).

Every output below was captured from a real run. Your timestamps will differ.

## 1. Install and point at a scratch database

Install axial. Then use a throwaway database, so
nothing you do here touches real work:

```bash
export AXIAL_DB_URL="file:$(mktemp -d)/trial.db"
export AXIAL_ACTOR=alice          # "alice" is the first agent
axial config                      # db_url must be the file you just made
axial doctor
```

Outside this trial you should rarely set `AXIAL_ACTOR` yourself. Here there is
no account, so the name is all axial has.

## 2. Make three tasks

The docs wait for the feature:

```bash
axial project create TRIAL "Trial project"
axial issue create TRIAL "Add rate limiting" -p high -d "Limit each client to 100 requests a minute."
axial issue create TRIAL "Write the docs" -p medium -d "Document the rate limit."
axial issue create TRIAL "Fix typos" -p low -d "Fix the typos in the README."
axial issue block TRIAL-2 --by TRIAL-1
```

```
created project TRIAL: Trial project
created TRIAL-1 [todo] p:high: Add rate limiting
lint: not ready — 4 of 5 checks unmet (objective, scope, exclusions, acceptance); see axial issue lint TRIAL-1
created TRIAL-2 [todo] p:medium: Write the docs
lint: not ready — 4 of 5 checks unmet (objective, scope, exclusions, acceptance); see axial issue lint TRIAL-2
created TRIAL-3 [todo] p:low: Fix typos
lint: not ready — 4 of 5 checks unmet (objective, scope, exclusions, acceptance); see axial issue lint TRIAL-3
linked TRIAL-2 blocked-by TRIAL-1
```

The `lint:` lines are advice: they say what a full brief for an agent would add.
A one-line description is enough here, but do not leave it out. `axial next`
skips an issue that has none.

## 3. Two agents, or one terminal

One terminal is enough. The commands below act as alice, and act as bob by
putting `AXIAL_ACTOR=bob` in front.

To watch real agents instead, give each its own terminal, with the same
`AXIAL_DB_URL` and its own name, and start it there:

```bash
export AXIAL_DB_URL="<the same file: URL as step 1>"
export AXIAL_ACTOR=bob
claude        # or codex, or any agent that can run shell commands
```

Then ask alice's agent to "claim TRIAL-1 in axial with a 2h lease and work on
it", and bob's to "use axial next in project TRIAL and work on what you get".

## 4. Failure prevented: the double claim

Alice takes TRIAL-1:

```bash
axial issue claim TRIAL-1 --lease 2h
```

```
claimed TRIAL-1 by alice (lease expires 2026-12-26T07:31:23Z)
```

Bob tries the same task:

```bash
AXIAL_ACTOR=bob axial issue claim TRIAL-1 --lease 2h
echo $?
```

```
error[CONFLICT]: TRIAL-1 already claimed by alice (lease expires 2026-12-26T07:31:23Z)
4
```

The claim is one atomic step, so two agents racing for one task cannot both win.
Exit code 4 means "conflict", and an agent can branch on it.

Better, bob does not pick a task at all. `axial next` gives him the best one
nobody holds. TRIAL-1 is held and TRIAL-2 waits for it, so he gets TRIAL-3. The
2 second lease is for the next step:

```bash
AXIAL_ACTOR=bob axial next --project TRIAL --lease 2s
```

```
claimed TRIAL-3 [todo] p:low @bob: Fix typos (lease expires 2026-12-26T05:31:25Z)
```

## 5. Failure prevented: the stale lease

Pretend bob's agent just died. Once its lease runs out, alice can take TRIAL-3:

```bash
sleep 3
axial issue claim TRIAL-3 --lease 2h
```

```
claimed TRIAL-3 by alice (lease expires 2026-12-26T07:31:26Z)
```

Every claim has a lease, 2 hours unless you say otherwise, so a crashed agent
never holds a task until a person notices. Specify `--lease` when you intend a
different duration.

## 6. Failure prevented: the lost handoff

Alice stops early on TRIAL-1, and says what she did and what is left:

```bash
axial issue release TRIAL-1 \
  --done "wrote the limiter" \
  --remaining "add tests" \
  --gotchas "config.toml is read before env"
```

```
released TRIAL-1 by alice
```

Bob picks it up and starts from one read:

```bash
AXIAL_ACTOR=bob axial next --project TRIAL --lease 2h
AXIAL_ACTOR=bob axial context TRIAL-1 --full
```

```
claimed TRIAL-1 [todo] p:high @bob: Add rate limiting (lease expires 2026-12-26T07:31:27Z)
```

The context includes:

```
handoff_by: alice
handoff_at: 2026-12-26T05:31:26Z
handoff_done: wrote the limiter
handoff_remaining: add tests
handoff_gotchas: config.toml is read before env
```

Bob did not need alice's chat history, only the tracker.

## 7. Failure prevented: the unsupported closure

By default an agent can close a task as shipped with no proof, and axial marks it
`unverified` for a person to see. Make the workspace strict, and the same close
is refused:

```bash
axial close-policy strict
AXIAL_ACTOR=bob axial issue close TRIAL-1 --outcome shipped
```

```
close_policy set to strict
error[CONFLICT]: shipped requires grounding — attach --evidence (pr:/commit:/url:), satisfy a close criterion, or run: axial verify TRIAL-1
```

Now make something real. Bob commits a small change in a scratch git repository
and closes with that commit:

```bash
cd "$(mktemp -d)" && git init -q
git config user.name bob
git config user.email bob@example.com
printf 'limit = 100  # requests per minute\n' > rate_limit.conf
git add rate_limit.conf
git commit -q -m "Add rate limiting"
AXIAL_ACTOR=bob axial issue close TRIAL-1 --outcome shipped --evidence "commit:$(git rev-parse --short HEAD)"
```

```
updated TRIAL-1 status: todo -> done
updated TRIAL-1 outcome: (none) -> shipped
added evidence to TRIAL-1: commit:fd34621
```

Strict mode checks that a reference is attached, not that the commit exists. It
stops the lazy "done"; it does not catch a made-up one. `axial issue close
--from-merge` does: it proves in git that the pull request merged.

Closing TRIAL-1 also frees TRIAL-2, which was waiting for it:

```bash
AXIAL_ACTOR=bob axial next --project TRIAL --lease 2h
```

```
claimed TRIAL-2 [todo] p:medium @bob: Write the docs (lease expires 2026-12-26T07:31:27Z)
```

## 8. Look at what happened

```bash
axial status --project TRIAL   # counts, work in flight, what needs a person
axial log                      # who did what, newest first
```

Every claim, release and close is in the log, with the name that did it.

## When you are done

Unset `AXIAL_DB_URL` and `AXIAL_ACTOR`, and delete the scratch directory. To
keep going for real, use the README quickstart on
one machine, or the Quickstart for the hosted service. If you
have issues in Linear or GitHub, `axial import`
brings in an export of them.

## Running this as a facilitator

Write down where the person got stuck, which of the four failures they say they
have hit before, and whether they came back the next day. These observations
answer whether seeing the refusals makes someone want axial for their own work.
