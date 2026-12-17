# Librebot source tooling

## Toolchain

Use Node.js 24 or newer and Git. Bot authoring uses the platform-matched `librebot-tools` CLI, from the matching npm release or an explicitly supplied platform artifact:

```sh
TOOLS='librebot-tools@latest'
npx --yes --package="$TOOLS" librebot validate . --json
npx --yes --package="$TOOLS" librebot preview . --json
```

Use `librebot-tools` 0.5.0 or newer for sources without a top-level `name`. Rename the bot on its platform page.

Custom model roles require `0.4.6` or newer. Native Google action kinds, `completionJudge`, and `comment_change_request` require `0.4.9` or newer. The Docs `edit_document_content`/`format_document` split and the Sheets `format_cells` grant require `0.4.12` or newer. Native issue artifact capabilities (`read_issue_artifacts`, `write_issue_artifacts`) require `0.4.10` or newer. Upgrade note fields (`upgradeSummary`, `upgradePriority`) and the shared `validateUpgradeNote` contract helper require `0.4.13` or newer. `google_drive` requires `0.5.2` or newer. Do not substitute an arbitrary Git checkout or invent an archive path. If no matching release is available, report the tooling gap.

Native connector selection limits require `librebot-tools` 0.5.4 or newer:
Drive `folderAccess`, Docs/Sheets `fileAccess`, Calendar `calendars`,
WhatsApp action `context` and `outbound`, and WhatsApp trigger `audience`
and `context`. Use `validate` to check the
[allowed modes and counts](source-format.md#native-connector-selection-limits)
and `preview` to inspect the declared limits; neither command checks live
instance bindings against them.

WhatsApp action `outboundDefaults` requires `librebot-tools` 0.5.5 or newer,
or the matching platform-supplied artifact before registry publication.
These recommendations do not affect binding compatibility.

Use `npx --yes --package="$TOOLS" librebot ...` with the commands below. Keep the `TOOLS` variable in the same shell session as the command, or set it again when a harness uses isolated shell calls. `--yes` permits npm's package-fetch prompt; it is not permission to bypass a harness's network or execution approvals. Report the tools version alongside validation results when it matters for a diagnosis.

| Command | Result |
| --- | --- |
| `validate <dir> --json` | Validates source shape, semantics, cross-file references, limits, and locks. Returns `ok` and diagnostics; invalid source exits nonzero. |
| `preview <dir> --json` | Validates and prints the resolved definition, asset hashes/sizes, skill files, warnings, and lock metadata. Does not run the bot. |
| `scaffold <dir> --name 'Name' --description 'Description'` | Writes a new skeleton with example content and a user-manual `README.md` whose placeholders must be replaced; use only an empty destination. `--name` sets README and instructions headings, not the platform-managed name. Does not provision a platform bot. |
| `resolve-skills <dir> --network --vendor` | Installs selected external skill content locally and produces a lock plus vendor tree. Existing locks are reused where valid. |
| `resolve-skills <dir> --update --network --vendor` | Intentionally updates existing skill dependency resolutions. |

Validation errors are records with `file`, `field`, and `message`; warnings have the same diagnostic fields. A successful `validate --json` prints `ok: true`. Filesystem failures or package-fetch failures can print ordinary stderr instead of a JSON validation result; do not misreport those as bot schema errors. `preview --json` is structured on success, but invalid source is reported as an error, not a resolved preview.

The source parser and validator do not execute bot prompts, shell commands from the bot, or its MCP servers. `resolve-skills` is a separate, explicitly network-enabled local operation. The platform consumes the committed lock and vendor files offline.

## Exact schema references

Use a platform-matched schema that recognizes `recommendedExecutionClass` before adding that field. It is a recommendation for setup, not an instance configuration key.

These are the schemas shipped with the npm package, not a generic agent or MCP schema:

- The package contains `schema/v1/bot-yaml-schema.json`.
- It also contains `schema/v1/skills-sources-schema.json`.
- Its `README.md` documents the matching source tooling.

An editor schema is useful for completion, but is not a substitute for `validate`. Semantic validation checks relationships and constraints not fully expressed by JSON Schema.

The matching source format uses independent keyed `workspace`, `actions`, and
`triggers` sections. Workspace is flat; root `resources`, provider-specific action
arrays, and nested checkout declarations are rejected.
Actions support `gitrepo`, `messaging`, `whatsapp`, `google_docs`, `google_sheets`,
`google_calendar`, and `google_drive`, each with its own capability namespace. Triggers support
`gitrepo`, `whatsapp`, and `cron`; each requires `deciderActions`, even if `[]`.
Slack message routing uses a `messaging` action with `read_messages` plus a
supported trigger's `deciderActions` (for example `cron`), not a Slack trigger
or polling loop.
Owner bindings and consent grant independent runtime authority; portable
declarations can limit those choices but do not grant authority or contain
the selected IDs and policies.
See [source-format.md](source-format.md) for the accepted declarations.
Runtime native repository calls use `repo_*` names and a required `action`
selector for a declared action group, not a workspace or freeform repository.
The common change-request sections are `details`, `files`, `feedback`, `commits`,
`comments`, `discussions`, `approvals`, and `checks`. Feedback preserves the
provider model: GitHub `review_submissions`, GitLab `approval_state`.
`details` adds a provider-neutral `readiness` summary for merge policy.
GitHub derived approval state does not resolve branch-rule requirements.
GitHub `read_change_request` requires Checks read, Issues read, and Pull requests
read; declaration validation does not prove the installation grants them.
Native GitHub merging additionally requires Contents write, Pull requests write,
Checks read, Issues read, and Administration read on the App installation plus
the linked owner's live push, maintain, or admin authority. Administration read
is for policy visibility, not administrator bypass. Native GitLab merging needs
a token with `api` scope and Developer access, or Maintainer where branch
protection allows only Maintainers to merge. Validation/preview cannot
prove live CI, review, conversation, or branch-policy eligibility.
Native approval is a separate, explicit GitLab-only task capability:
[`approve_change_request`](source-format.md#native-gitlab-review). It uses the
bound GitLab API token, not a checkout or MCP server.

## Diagnosing trigger-decider access

`librebot preview` is a source-definition preview, not an instance's live
trigger preview. Neither source validation nor choosing a tool-capable
`deciderRole` proves that a decision can read current provider state.

For an ignore/failure reporting an unavailable tool, compare the required read
with the [decider tool contract](source-format.md#startcontinue-decider-tools).
For native reads, check the trigger's `deciderActions` as well as the
top-level declaration, independent action binding, current connection and
target, and live provider authority. For portable messaging reads, the action
must be bound to a Slack link or WhatsApp consent with the selected chats;
the decider discovers `contextChats` through `messaging_describe_policy` before
passing an exact `chatId` to `messaging_history`, `messaging_search`, or
`messaging_get_message`. A failed or unavailable discovery/read is an evidence
gap, not an empty result. Migrate older source before validating
with matching tooling; `[]` opts out of native actions only.
For MCP reads, also check the connected server's explicit
`annotations.readOnlyHint: true`; absent/false metadata excludes the tool even
if it works in a regular task. Do not repair this by inventing source fields,
granting shell access, or routing an ineligible task as a workaround.

An explicitly authorized instance trigger preview or real delivery can
exercise decision reads. Trigger preview uses the same read-only environment
as live decisions, but does not commit scheduling or external writes.
Distinguish a missing grant, a revoked/unbound connection or other read
failure, and a successful read that found no actionable work. Do not include
phone numbers or raw message content when reporting a WhatsApp read gap.
Report only checks actually exercised; do not claim deployment or instance
upgrades from source validation.

Completion-judge access follows the same live read-only classification and
authorization checks, including the MCP annotation recheck. Compare its
requirements with the [completion contract](source-format.md#task-completion-judge):
its bounded reader sees the existing task's unpublished files, not the fresh
trigger checkout. There is no shell test/Git-command fallback, unrestricted
reader, edit/write, external write, routing, or task search. The judge submits
only `submit_task_completion`; tasks must perform remediation. Missing evidence
requires `keep_open` with a reason, and preparation/submission failures leave
the task open. Changing model roles cannot supply unavailable tools.

Use `completionJudge` only when the platform-matched published schema/tooling
accepts it. Do not assume npm `latest` validates the field, invent a published
completion-capable version, or direct bot authors to bypass validation with a
local tarball. Distinguish validation with platform-installed tooling from
validation with the public npm release.



## Publication boundary

Git is the transport; these tools have no login, push, deployment, bot execution, or instance-upgrade command. Use the developer's Git credentials and authorized system UI/API separately. A successful local validation, push, or tag creation does not prove that the platform accepted the revision or upgraded an instance.

An upgrade to a revision with narrower limits blocks on any existing binding
that no longer fits. The owner must re-pick affected selections in the upgrade
flow; successful source validation alone cannot establish compatibility.
