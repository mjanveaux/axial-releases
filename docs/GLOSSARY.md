# Glossary

One definition per word. When two documents seem to disagree, they are usually
using two names for one thing; the [table at the end](#aliases-at-a-glance) maps
the other names to the ones here.

Each entry gives the plain meaning, then where the binding definition lives: a
SPEC section or an ADR. If an entry and SPEC.md differ, SPEC.md is right.

---

## What is being tracked

**Workspace.** The unit of isolation. Every record belongs to exactly one
workspace, and a credential selects it. In the hosted service a workspace belongs
to an organization (org), which may have several. *SPEC §24.*

**Project.** A short key inside a workspace that numbers its issues: project
`APP` gives `APP-1`, `APP-2`, … A workspace can hold several. *SPEC §6.*

**Issue.** The unit of work. It has a status (`todo`, `in_progress`, `blocked`,
`done`, `canceled`), a priority, labels, a description, comments, references,
acceptance criteria, and at most one assignee, with a lease. One issue maps to
one pull request; a bigger effort is a parent issue with one child for each.
*SPEC §7.*

**Description.** The issue's scope, and what an agent reads as its brief. When
the scope changes the description changes (`issue update --description-file`),
and the old text stays in its history. Comments are for discussion, never for the
new truth. *SPEC §7.*

**Milestone.** A dated grouping of issues inside one project. **Collection.** A
named grouping across projects. Neither replaces the parent/child tree.
*SPEC §6a, §6b.*

**Program.** Several issues that together deliver one outcome. The word has two
uses. On the web page a program is a *collection*: its members and everything
below them. For the dev loop (`axial dev controller start --program <ID>`) it is a
*planning issue*: everything below that issue in the parent/child tree, but not
the issue itself. *SPEC "Web programs JSON", §25.*

**Percent complete.** On the web page, a program's done issues out of those that
are not canceled and have no child that is not canceled, rounded down. A program
is **Closed** when someone closed the collection, **Finished** when nothing
counted is left to do, and **Active** otherwise. The CLI's milestone counts follow
other rules. *SPEC "Web programs JSON".*

**Pinned program.** A program one person keeps at the top of their sidebar, in
one browser and one workspace. Not a visual pin. *SPEC "Web programs JSON".*

**Control Room.** The hosted service's main web page: what needs a person, the
programs, the pipeline, the agents at work, and search. *SPEC §26, ADR-165.*

**Dependency.** An edge saying "this issue cannot start until that one is done"
(`issue block APP-5 --by APP-4`). Dispatch reads these edges. Setting a status to
`blocked` by hand does not create one. *SPEC §13.*

**Dispatch.** Choosing the next issue for an actor. `axial next` does it in one
step: pick the best issue on the frontier and claim it. *SPEC §14.*

**Frontier.** The issues that could start right now: described, not blocked, not
held, claimed by nobody, with no open decision and no open child. `axial next`
picks from it;
`axial dev run` works until it is empty. *SPEC §14, §25.*

**Hold label.** A label that keeps an issue out of dispatch for as long as it is
there. There are six: `human-only`, for a step an agent cannot do;
`needs-triage`, for a report nobody has looked at yet (a **triage hold**);
`needs-design`, `awaiting-promotion` and `needs-plan`, for work that is not ready;
and `autofix-tracking`, which `axial dev fix` sets. It is a filter, not a
permission: `issue claim` still works. Do not call a held issue *blocked*.
*SPEC §14.*

**Claim and lease.** Claiming an issue makes you its assignee for a bounded time,
the lease. Anyone can claim it once the lease lapses; `heartbeat` extends it.
Claiming an issue you already hold is a conflict, on purpose. *SPEC §9.*

**Take-over.** Moving a claim left behind by a run that has ended to your own run
(`issue claim <ID> --take-over <attempt>`). It is refused while that run may still
be alive. *SPEC §9, ADR-168.*

**Handoff.** The note left when a claim is released: what is done, what remains,
and the gotchas. `issue release` records it, and `axial context` shows the latest.
*SPEC §9, §16.*

**Release.** One holder's structured handoff, identified by its own id and not by
its time or author. Every release is kept; the latest is the issue's current
handoff. *SPEC §9, §16; ADR-017.*

**Correction.** An attributed replacement warning linked to exactly one release.
It changes only the warning, and no claim or status. The release as made is kept.
*SPEC §7, §16.*

**Current version.** The latest release of an issue with its newest correction. A
release with no correction is at revision 0. Do not say "latest handoff" for a
corrected one. *SPEC §7, §16.*

**Focus.** The one issue an actor is treating as current in a checkout. Hooks
read it to know which issue a forwarded decision belongs to. *SPEC §23a, ADR-090.*

**Decision.** A question that needs a person, filed on an issue. While it is open
the issue is not dispatched. The asker cannot answer its own. *SPEC §23.*

**Decision kind.** What a decision is about, recorded when it is filed. The dev
loop files `review-ended`, `check-wait`, `budget`, `missing-check` and `scope`. A
person or agent can declare `promotion`, `plan-approval` or `design-question`.
`forwarded` comes from a runtime's own ask, and `question` has no declared kind.
A kind is what the asker said, not something axial checked. *SPEC §23, ADR-171.*

**Decision class.** Who may settle a stop: *mechanical* (the loop itself, with no
decision filed), *delegable*, or *human-only*. axial works it out from the
decision's kind and form each time it is shown. A grant can answer only a
delegable one. Not the `human-only` label, which holds an issue back from
dispatch. *SPEC §23, ADR-171.*

**Reference.** A typed link from an issue to a file, a pull request, a commit,
another issue or an ADR. The relation says why (`produces`, `references`,
`supersedes`, `implements`). A reference goes *stale* when its target changes;
`ref touch` says you have re-read it. *SPEC §8a.*

**Linked issue.** An issue holding the reference `implements outcome <KEY>`: it
says which strategy outcome the work delivers. *SPEC §8a, §42, ADR-175.*

**Counted issue.** An issue that is not canceled and has no child that is not
canceled. Program progress counts them, and so does an outcome's computed
delivery, over its linked issues and everything below them. *SPEC §42.*

**Connected source.** A GitHub repository or Linear team whose issues axial links
to its own (`axial source add`). In `link` mode an axial issue only points at the
outside one; in `track` mode it also follows its changes. axial can write some
fields back with `axial source push`: in `managed` mode for GitHub, and by opting
in for Linear. *SPEC §21, §22, §27, ADR-045.*

**Feedback report.** What `axial feedback` files. It arrives in axial's own
tracker labelled `needs-triage`, and nothing works on it until a person accepts
it. *SPEC §37, ADR-144.*

**Document number.** ADRs, feature rows and milestones take their number from
`axial alloc next`, never from "highest in the tree plus one", because several
actors allocate at once. *SPEC §29.*

**Changes cursor.** The opaque token `axial changes` returns, so a session can
catch up after a restart. Keep the last one; never build or compare one.
*SPEC §15.*

---

## Designing and planning

**Design slice.** One named piece of a design that can be shown working, with a
`slice-N` id that is unique within its planning issue. An issue names the slice it
builds with the reference `implements slice <planning issue>/slice-N`. Recording
a slice authorizes nothing. *SPEC §8a, §43.*

**Standing.** What a person or design session says about a design slice that
nothing else can show. A slice reads `undesigned` until a command sets it.
*SPEC §43.*

**Progress.** What the tracker itself shows about a design slice: `none`,
`materialized`, `delivered` or `ended, not shipped`. It is worked out when read;
nothing sets it. *SPEC §43.*

**Plan, approved plan.** The exact list of issues a planning issue will be split
into, as one file. A person approves it by its SHA-256 digest, so any change needs
a new approval. *SPEC §23, ADR-188.*

**Plan stamp.** The reference `implements plan sha256:<digest>` on an issue
created from an approved plan. On a stamped issue only a person may change the
title or description, remove a criterion, or remove the stamp. *SPEC §8b.*

**Strategy outcome.** One row of a strategy document, with a key such as `AR-01`,
copied into the tracker by `axial outcome import`. Not the outcome of an issue.
*SPEC §42, ADR-175.*

---

## Proving it is done

**Acceptance criterion (AC).** A condition axial checks before an issue closes.
`reference-present` and `issue-closed` are read from the tracker. `file-exists`
and `http-ok` are checked by `axial verify`. `check-run-passes` and
`proof-attached` are judged after the merge. A criterion either blocks the close
or is advisory. *SPEC §8b.*

**Attestation.** The recorded result of checking a criterion, anchored to the
commit it was checked against. *SPEC §7a, §8b.*

**Evidence.** What a close records as proof: usually the pull request and the
commit that merged. `issue close --from-merge` derives both. A close without proof
is allowed by default but marked `unverified`. *SPEC §7, §7a.*

**Attached proof.** A file (screenshot, recording, test log or benchmark output)
attached to an issue at one commit with `axial evidence attach`. It says the file
was attached there, not that its content is right, so axial writes `attached` and
never `verified`. *SPEC §7a, ADR-190.*

**Attachment.** A named picture kept on an issue, with no commit. It is not
proof: it meets no close requirement and no merge waits for it. It is kept until
purged. *ADR-196.*

**Attachment reference.** `attachment:<name>` in an issue's description, naming
one of its attachments, always its newest version. Adding, replacing or purging a
file named this way ends an approval of the issue; so does replacing or purging
one the description names by its plain name (`list.png`). *ADR-196.*

**Attachment version.** One set of bytes a name has held, numbered from 1.
`axial attachment add --replace` adds the next; the newest is the highest number,
and earlier ones are kept until purged. *SPEC §7a.*

**Attached-file requirement.** A `proof-attached` criterion: a file of one kind
must be attached at the merged pull request's head commit. It reads `holds`,
`does-not-hold` or `unchecked`, and only `holds` meets it. *SPEC §8b, ADR-191.*

**Visual pin.** A comment on a point of an attached screenshot, or a moment of an
attached recording. It starts nothing by itself. *SPEC §7a.*

**Outcome.** How an issue ended: `shipped`, `wontfix`, or `duplicate-of <ID>`.
*SPEC §7.*

**Close guard.** The checks that run when an issue closes: acceptance criteria, an
open review gate, the expected status. A failed guard is exit 4. **Close policy**
is the workspace setting for how strict they are about proof
(`axial close-policy`). *SPEC §7, §8b.*

---

## Who did it

Every change records an actor. An authenticated write to the service also records
the principal, and the attempt is recorded when one is set. These answer
different questions, and confusing them is the most common source of trouble.

**Credential (token).** The secret a process presents to the service. It lives in
`~/.config/axial/config.toml` or `AXIAL_DB_TOKEN`, never in a checkout.
*SPEC §4, ADR-135.*

**Agent credential, human credential.** The two kinds a machine keeps apart: a
person's login, and an agent's token. A process asks for one with
`AXIAL_CREDENTIAL`; `axial mcp` and `axial dev` ask for the agent's. A machine can
hold one token for each agent. *SPEC §4, ADR-138, ADR-186.*

**Principal.** The account behind a credential: *which account is accountable*. It
is a `service` (an agent) or a `human`. `axial whoami` shows yours. *ADR-123,
ADR-124.*

**Actor.** The name recorded on a write: *who to credit*, such as `claude` or
`dana`. A principal can use only the names bound to it, and changing the name
never changes the principal. No review gate compares actors. *ADR-124 §1.*

**Attempt.** One execution: *which run did this*. The dev loop gives each worker
one. A session you launch yourself starts its own with `axial attempt start`, once,
and `axial attempt resume` continues it. Never start one in `.envrc`: a reviewer
launched from an implementer's shell would inherit the implementer's id and fail
its own gate. *SPEC §35, ADR-054, ADR-131.*

**Session.** An attempt seen from outside: one agent process from launch to exit.
*ADR-131.*

**Execution receipt.** A record of what one attempt ran: role, runtime, model and
principal. The dev loop writes one per attempt; another session writes its own
with `axial attempt register`. It is for audit, with one exception: a
`different-model` gate reads its observed model. *SPEC §31, §35, ADR-136.*

**Human login.** What `axial login` gives a person: a 30-day credential of their
own. Signing in needs a terminal, and the dev loop refuses to run workers under it.
*SPEC §32, ADR-133.*

**Checkout declaration.** The tracked file `.axial/config.toml`. It says where the
tracker is (`db_url`, `workspace`) and nothing else. *ADR-091.*

---

## Review

**Review gate.** A requirement, recorded on an issue by `axial issue review`, that
an independent review happens before it can close. Requesting a gate does not
perform the review. *SPEC §7, ADR-124.*

**Separation mode.** What the gate asserts about the review's independence:

| Mode | Asserts | Selectable |
|---|---|---|
| `fresh-attempt` | the review ran in a different attempt than the implementation | yes, the default |
| `different-principal` | that, plus a different account is accountable | yes |
| `different-model` | that, plus a different **observed** model answered | yes |
| `different-runtime` | that, plus a different runtime answered | yes |
| `legacy-actor` | an old gate: the actor names differed | no |

A different model is a second opinion, not a second accountable party. A different
runtime may run the same model, so it never satisfies a model requirement. None of
these says a person reviewed; that is *human approval*. *ADR-124 §2 to §4,
ADR-136.*

**Observed model, asserted model.** The *asserted* model is what a session said it
runs; it never satisfies a gate. The *observed* model is what the adapter saw
answer, and no session can write it. If it is unknown, it does not count as
different. *ADR-136 §3 to §5.*

**Human approval.** A person's recorded approval of an issue
(`axial issue approve`), needed when the gate was requested with
`--human-approval`. Being signed in is not approval. *ADR-134.*

**Reviewer.** Whoever satisfies the gate. In the dev loop it is a separate attempt,
on a different runtime when one can run, and otherwise on the runtime that wrote
the change. *ADR-111 §1, ADR-140.*

**Verdict.** The reviewer's recorded result: approve, or request changes with
findings. *ADR-111 §2.*

**Remediation.** Fixing the findings and reviewing again, a bounded number of
times. When that runs out the work is handed to a person, not force-closed.
*ADR-111 §5.*

**Approver.** A service account with the workspace role `approver`. It can only
read, and answer decisions under a grant. It is kept apart from the agents that do
the work. *SPEC §5a, ADR-172, ADR-173.*

**Grant.** A person's record that an approver may, for at most 24 hours, answer
decisions of the kinds it names in one project (`axial grant create`, or
`/grants/new` on the web). Only a person records or revokes one, and they are
emailed both times. The answer reads `<approver> under grant G<n> from <grantor>`
and is never a human approval. *SPEC §23, §23b, ADR-173.*

**Re-run limit.** How many exhausted reviews one grant may hand back on one issue,
the first included: 1 to 6. `axial grant create` records 6 unless `--reruns` gives
a lower number, and a grant with no number on record has 1. Each answer after the
first also needs progress. *SPEC §23, §23b.*

**Progress.** What a grant needs before it hands the same issue back again: the
round ended because its remediation budget was spent, and the last of its verdicts
that answered earlier findings left none standing. It does not say the next review
will find nothing new. *SPEC §23.*

---

## The dev loop

**Dev loop.** The `axial dev` commands: launch agents on ready issues, open their
pull requests, get them reviewed, watch them merge, and close the issues with
proof. *SPEC §25, ADR-088, ADR-109.*

**Dev-loop declaration.** The tracked file `.axial/dev.toml`: which project and
runtime, how many workers and reviewers, where worktrees go, and optional tables
(SPEC §25 lists them). It says how the loop runs here, never who runs it.
`axial dev init` writes it and `axial dev doctor` checks it. *ADR-092.*

**Supervisor.** The process behind a run. It claims the issue, makes the worktree,
launches the worker, watches it, commits and pushes, opens the pull request, and
releases the issue if the attempt fails. There is one per checkout. *ADR-093,
ADR-109.*

**Worker.** The agent process the supervisor launches on one issue, in its own
worktree. It cannot push, open a pull request, merge, or close its own issue.
*ADR-093, ADR-109.*

**Runtime and adapter.** The runtime is the agent product a worker runs on:
`claude`, `codex`, `pi`, or `agy` (Google Antigravity, macOS only). The adapter is
axial's code that speaks to it. *ADR-095, ADR-111, ADR-122, ADR-159.*

**Support tier.** How far axial trusts a runtime. `conformant-production`
(`claude`, `codex`, `pi`) takes any issue. `supervised` (`agy`) takes only an issue
that `[validation]` names. *SPEC §25.*

**Controller.** A supervisor that keeps going: it works through the frontier, sends
finished work to review, watches merges and closes issues. `axial dev run` is one in
the foreground, and stops when nothing is ready. `axial dev controller start` runs a
**detached** one, which keeps serving. `axial dev start` does one attempt and exits.
All three share one lock. *ADR-109, ADR-116.*

**Delivery.** The supervisor turning a finished attempt into a pull request:
commit, push, open it (as a draft when a review is required), and comment the URL.
*SPEC §25.*

**Hand-over.** Giving the dev loop a pull request it did not open, with
`axial dev handover`. Only the issue's claim holder can. Not the *handoff* left
when a claim is released. *SPEC §25.*

**Autofix.** One bounded repair of any open pull request in the repository, with
`axial dev fix`: its failing checks, its unresolved review comments, or what you
ask. It never merges. *SPEC §25.*

**Worktree.** The private git checkout each attempt works in, so that two attempts
never write in the same one. *SPEC §25.*

**Sandbox.** Two things. The operating-system confinement around what a worker
runs, which differs by runtime. And the `[sandbox]` table, a Docker Compose stack
started for each attempt. *SPEC §25, ADR-122.*

**Verify grant.** `[verify] commands`: the commands a worker may run to check its
own work. It can never include `git push`, `gh` or a deploy. *SPEC §25.*

**Scope request.** A worker asking, while it runs, for a path outside its issue's
scope. The supervisor grants it, moves it to a follow-up issue, asks a person or
refuses. Inside a program, a request no rule settles goes to a separate agent run,
the **scope arbiter**. *SPEC §25, ADR-180.*

**Generated path.** A committed file that one command produces whole and nobody
edits by hand, declared in `[[generated]]` with that **regeneration command** and
the CI **freshness check** that proves the two match. *SPEC §25.*

**Marker-less conflict.** A path git leaves unmerged with no `<<<<<<<` in it, such
as a binary or a file one side deleted. *SPEC §25.*

**Park.** Leaving an issue unstarted because it needs a person or a reset first. It
has not failed and is not lost. **Quarantine.** The state of an attempt the loop
will not retry on its own; it is parked for a person. *SPEC §25.*

**Stalled.** `delivery-stalled` is a delivered issue that nothing will act on again
unless something changes: no step due, no open decision, no recorded wait.
`attempt-stalled` is an attempt whose runtime has gone quiet. *SPEC §25.*

**Token budget.** The `[budget]` caps on the tokens agents may use, for each issue
and each run. They are checked between attempts, so a running one can go over. An
issue that reaches its cap is parked on a decision. *SPEC §25.*

**Quota window.** The period a runtime's own subscription limits use over. When a
runtime says its window is closed, work pinned to it waits for the reset, and other
work moves to another listed runtime. *SPEC §25, ADR-125.*

**Merge automation.** The optional `[merge]` table. `strong` arms GitHub's
auto-merge; `portable` has axial merge once the declared checks pass. Without the
table, a person merges. *SPEC §25.*

**Role profile.** The kind of session a task needs, with no vendor model named:
`planning`, `implementation-standard`, `implementation-high-risk` or `review`.
`axial dev resolve` shows which model that means here. *ROLE-PROFILES.md.*

**Risk tier.** How much an error would cost: `routine`, `standard`, `high` or
`critical`. It can choose the model, and sets how much review and proof is
expected. *ROLE-PROFILES.md.*

**Attempt thread.** A redacted record of one supervised attempt: its brief, the
agent's messages, its tool steps, usage and verdicts. It is for investigation, and
never counts as evidence. *SPEC §39, ADR-164.*

---

## Main's health and the merge queue

**Main's health.** Whether the base branch is good, as `axial dev health` reads it.
**Last green** is the newest commit that passed every declared check in a full run.
**Red since** is the oldest later commit that failed again on a re-run. The
**unverified range** is every commit with no full verdict yet; never read it as
"not red". One that has waited too long for its verdict is **overdue**. A **light
pass** ran only the document checks, so it is not a green. *SPEC §25, ADR-177.*

**Flake.** A failure that one re-run of the same job on the same commit turns
green.

**Base-branch lease.** One controller's time-bounded right to act for a base branch
on behalf of them all. Its **generation** only goes up, except that restoring a
backup puts it back, and is written on everything done under it. Not a claim,
which is for an issue. *ADR-178, ADR-198.*

**Merge queue.** The ordered pull requests waiting to land on one base branch, each
an **entry** at one exact head. A person turns it on with `axial dev queue on`;
anyone can turn it off. The **queue runner** holds the base-branch lease. It builds
a **candidate** (the base branch plus the next entries), pushes it to the **queue
branch** `axial-queue/<base>`, and tests it. **Landing** puts it on the base branch.
The **landing record** is written first, so nobody lands twice. If a candidate
fails, the **culprit** is the entry whose removal turns it green. *SPEC §25,
ADR-179.*

---

## How axial talks

**Agent mode and human mode.** Every command prints compact text meant for agents.
`axial ui` is the one interactive terminal view. There is no separate "machine"
flag. *SPEC §1.*

**axi/1.** The name and version of that output contract. `axial conventions` prints
it. **TOON** is its line format (`APP-14 [in_progress] p:high @codex #backend:
Title`). *SPEC §1 to §3.*

**Exit codes.** `0` ok (including empty), `1` runtime, `2` usage, `3` not found,
`4` conflict (a claim taken or a guard failed), `5` timeout. An error is one line on
stderr: `error[CODE]: message`. *SPEC §2, §3.*

**Guard.** An `--expect-…` flag that makes a write conditional on what you last saw
(`--expect-status todo`). A failed guard is exit 4, and nothing was written.
*SPEC §7.*

**Idempotency key.** A string you choose for a write, so it can be retried after a
lost response: the same key returns the first result instead of writing twice.
*SPEC §7.*

**MCP.** The tracker's operations as tools for an agent that speaks the Model
Context Protocol, served by `axial mcp`: one actor, attempt and workspace for each
process. It can also serve axial's own skills. *SPEC §18, ADR-022.*

## Setting up a repository

**Integration.** What `axial integrate` writes into a repository so agents there use
axial: a manifest (`.axial/integration.toml`), a short contract, and what you asked
for beyond that (runtime config, the tracker section, skills). The manifest records
a digest of each, so `--check` can tell an edit from the original. *SPEC §33,
ADR-127, ADR-142.*

**Primary tracker mode.** Axial is where the repository's issues are created,
claimed and closed. The default. *SPEC §33.*

**Sidecar tracker mode.** Another tracker, such as Linear, stays where people plan
and create tickets, and axial governs how linked work is done: claims, decisions,
handoffs, and closes proved by the merge. Set with `--mode sidecar --provider
linear`. *SPEC §33.*

**Controller enrollment.** A host's consent for the workspace to choose the model
and effort of one controller, within limits the host sets. It lasts through
restarts, until someone revokes it. Named by its full ID, never by a host name.
*ADR-201, SPEC §5a.*

**Settings revision.** A model and an effort, stored under an ID and never changed.
An edit is a new revision. Not a role profile, which names a kind of work.
*ADR-201.*

**Assignment (controller settings).** The revision chosen for one enrollment, under
a version that only goes up, on a rollback too. Not an issue's assignee. *ADR-201.*

**Effective settings.** The model and effort a controller used for a new attempt,
and where each came from. They can differ from what is assigned. *ADR-201.*

**Host key.** A signing key made for one enrollment. A key holder on the host keeps
the private half, the service stores the public half, and no file the controller
keeps holds the private half. *ADR-201.*

**Host proof.** A signature by the host key over a one-use challenge, the enrollment
ID and what the proof is for. It shows that the caller can use the key, not that it
is the original controller. *ADR-201.*

**Process restart.** The controller's process ends and starts again while the key
holder keeps running. A reboot is not one: it loses the key. *ADR-201.*

**Canonical instruction file.** The file where a project keeps the rules its agents
read: `AGENTS.md`, or the one `--instructions-file` names. *SPEC §33.*

---

## Words from axial's own development

These appear throughout docs/ because axial tracks itself. They describe how axial
is built, not how you use it.

**Milestone (Mnn) and slice (Sn).** axial's own roadmap is cut into numbered
milestones, each into slices: `M78/S3` is the third slice of milestone 78. Not the
`milestone` command. *ROADMAP.md.*

**Promotion.** Accepting a slice for implementation, with a risk tier and the
evidence it must show. The **promotion record**
is the tracker decision, which the milestone's roadmap section names on a
`Promotion: <ID>#<k>` line. Older milestones have a
`docs/records/M<NN>-PROMOTION-RECORD.md` instead. Not `axial promote`, which
moves a local workspace to the cloud service. *PLAYBOOK.md.*

**Packet.** The bounded brief for one slice: its scope, the ADRs and spec sections
that apply, and what is out of bounds. `axial context <ID> --packet` prints it.
*spec/30-packet.md.*

**Production lead.** Not a command. The person or model outside the loop that
watches it, reads delivered pull requests, answers decisions, ensures the
canonical PR comment and reference are recorded, and does closes a repository
reserves for a separate actor. *ADR-126.*

**ADR.** An architecture decision record in `docs/adr/`. Accepted ones are binding
on the code; proposed ones are not.

**Dogfood.** axial tracking its own development in the `axial` workspace. A *dogfood
shortcoming* is friction with axial itself, filed as its own issue. *DOGFOOD.md.*

---

## Backup

**Backup.** One complete copy of everything a served Axial holds, as it was at
one time, that can be restored by itself. Secrets in the environment are not part
of it. Not a release copy, which `deploy/upgrade.sh` takes to undo a release.
*ADR-197.*

**Backup location.** The folder that holds backups. *ADR-197.*

**Stored file.** A file the service keeps outside its databases: proof,
attachments, session records, signal payloads. *ADR-197.*

---

## Customer signals

**Signal.** One thing heard or observed about a customer or the product, kept
outside the backlog as `SIG-N`: a source, a one-line summary, and optionally an
account, a quote and a raw payload. Untrusted input, never evidence for a close.
*ADR-181.*

**Source and source reference.** The source is a lowercase slug such as `slack`
or `call`; the source reference is that system's id or URL for the item. The
pair is what makes a repeated ingest safe. *ADR-181.*

**Signal revision.** One kept version of a signal's content. A change appends a
revision; earlier ones are never rewritten. *ADR-181.*

**Signal payload.** The raw bytes behind a signal, up to 16 MiB, gzipped under
`signals/` beside the database. Nothing expires it. *ADR-181.*

**Metric definition.** A metric's registered name with its unit, improvement
direction, rollup rule and time grain, which never change, and a description,
which may. Nothing can be recorded against a name that has none. *ADR-182.*

**Metric observation.** One timestamped number recorded against a metric
definition, with an optional account, source and reference. There is one value
per metric, account, source and time; changing it takes `--upsert` and is logged.
*ADR-182.*

**Theme.** A named group of signals in a workspace, `THM-N`. A signal may belong
to many. *ADR-183.*

**Theme disposition.** Where a theme stands: `candidate`; `go`, `parked` or
`killed`, which only a person records; or `reopen_suggested`, when enough new
signals or accounts have reached a parked or killed theme. *ADR-183.*

**Recipe.** A flat TOML file declaring what a bet may say (stages, labels, sizes,
buckets) and which gates an approval needs. It declares and never runs
anything. A bet keeps a copy of its recipe. *ADR-184.*

**Bet.** One piece of discovery work that answers one or more themes, `BET-N`:
items placed in buckets, and releases a person approves. *ADR-184.*

**Release fingerprint.** The SHA-256 of what one release of a bet promises: its
outcome, measure, rollout and items. An approval names it, and reads `stale` once
it changes. *ADR-184.*

**Release verdict.** A person's grade of a shipped release, `met`, `partly` or
`missed`, kept with a frozen copy of the before and after measurement it was
given on. Shipped is not validated. *ADR-185.*

---

## Aliases at a glance

| You may read | It means |
|---|---|
| tenant | the workspace |
| account | the principal |
| run, execution, session id | the attempt |
| receipt | the execution receipt |
| the agent, the implementer | the worker |
| supervised dev loop, autonomous dev loop | the dev loop |
| dev controller, outer controller, delivery controller | the controller, or the dev loop as a whole |
| the lead, the outer lead | the production lead |
| dependency-ready frontier | the frontier |
| decision source | the decision kind |
| oversight page, oversight view | the hosted service's web pages: the Control Room and its Inbox |
| standalone mode | primary tracker mode |
| AGENTS.md, in a repository that keeps its rules elsewhere | the canonical instruction file |
