## Implementation principles

- Do not preserve backward compatibility unless the user explicitly asks for it or there is evidence an external consumer—not a repository or project we own—uses it. Remove obsolete paths instead of adding compatibility layers, fallbacks, or migrations.
- Choose the smallest implementation that fully meets the current requirements. Avoid speculative abstraction, configuration, and indirection.
- Build larger changes as working end-to-end slices. Add each capability on top of a working system; do not leave the main path dependent on unfinished infrastructure.
- Check the normal workflow first and prefer capabilities already in the project. Use a well-maintained dependency only when it lowers overall complexity or improves reliability. Check its documentation and types first.
- Before adding a condition that cancels, invalidates, hides, resets, or blocks an operation, identify the concrete failure it prevents and which valid user actions it could interrupt. Weigh the evidence, risk, and cost. Reuse existing safeguards and apply them only where the failure would cause harm.
- When inputs are incomplete, keep results that remain valid independently. Require complete data only where gaps would make the result incorrect, misleading, or unsafe. While a replacement is pending, keep the last valid state visible when it still applies to the current context.
- Prefer existing workspaces, dependencies, and build caches. When creating task-specific checkouts, dependency directories, or caches, keep track of their ownership and location so they can be cleaned up when no longer needed.
- Leave dependencies installed inside managed worktrees through merge and branch cleanup so Git hooks can run. Worktree removal automatically cleans up those dependencies.
- Reuse a fixed project build output where safe. Record revision and relevant verification evidence without retaining a complete candidate for every revision by default. Preserve artifacts needed by active operations, unknown outcomes, recovery, or explicit retention requirements; once those conditions end, clean up only this run's artifacts that are no longer needed.
- Ask before an additional backup or copy of tens of GiB unless already authorized. Retain necessary backups, data protection, and required checks; do not ask again for actions already authorized.
- Complete the stated work and verify the observable outcome with the smallest relevant check. Reuse still-valid evidence and stop expanding the task once the goal and required checks are complete.
- For asynchronous, lifecycle, or rendering changes, verify transitions as well as final outcomes. Check that normal actions complete without unintended blank screens, flicker, lost input, or silent cancellation.
- Keep maintained documentation focused on current behavior and procedures; record task progress and one-time execution evidence in PRs, notes or version history.
- When evidence shows an existing process is redundant or excessive, recommend a concrete simplification, explaining the process's purpose and cost and the tradeoffs. Do not expand the task into an unrequested audit or cleanup. Do not implement high effort optional improvements; record concrete, useful ones in `.scratch/defered/`.

## Task status replies

When helpful, put one of the status lines below on its own first line,
followed by a blank line and the details.

- `✅ 任务已完成` when the full requested scope is complete. Summarize what
  was delivered and verified.
- `⏸️ 等待确认` when proceeding requires the user's decision or approval.
  State what needs confirmation and what happens if they approve.
- `⚠️ 任务受阻` when a concrete blocker prevents further progress. State
  what is complete, where work stopped, and what would unblock it.

## Host-local instructions

This file contains portable user-level rules. Read
`~/.codex/AGENTS.machine.md` when it exists and follow its host-specific
instructions. It is outside this repository and untouched by
`scripts/sync-agent-config`.

## GitHub & Forgejo

- When the user asks whether the current task has a PR, create one if none exists and report its link; otherwise report the existing PR.
- Use `og` commands instead of `git` for clone, pull, and push. Use the
  harness's typed `og` tools for pull-request creation and modification:
  Organon's MCP tools in Codex and its native typed adapter in Pi. Use `og`
  for forge authentication status, comments, and CI status or logs; keep
  governed forge workflows off `gh` and `tea`.
- For authorized local GitHub artifact releases that `og` does not support,
  use `gh` with its existing login to check release authentication, create or
  publish the release, upload assets, and verify downloads. This exception
  covers release operations only; keep Git and pull-request workflows,
  including approval-gated merges, on `og`.

## Tools

These tools are available to you. When you need to use one, use the current
harness’s tool discovery rather than guessing how to call it.

When a short token is presented as a project or repository target—for example,
“in ko” or “project ko”—treat it as a possible registered alias. Use the
`project` tool with that exact alias before interpreting it as a directory or
ordinary word. List projects only when discovery is needed.

- `project`: discover registered projects. Project-scoped tool calls take the
  alias; do not reconstruct an absolute path for them.
- `src`: inspect a known file in a registered project by alias and
  repository-relative path. Use `symbols` for structure and IDs, then `read`
  for a symbol/section or bounded text. It is read-only. Use `rg` for
  repository-wide filename/text search and normal workspace editing tools for
  changes.
- `web`: use when the answer depends on external or current facts. Search for
  discovery, fetch primary pages, docs for library documentation, and sgraph
  for public source code. Prefer repository context and prior FlickNote notes
  when they already answer the question.

### Explicit skill invocation

- A `$query` token in user prose explicitly invokes a skill whose frontmatter
  `name` contains `query`, case-insensitively. Ignore tokens in code, shell
  snippets, paths, and monetary expressions.
- Prefer an exact name match; otherwise use context and ask only when the choice
  remains materially ambiguous. Report no match instead of substituting.
- Load the selected skill's complete instructions through the current harness
  and follow them for that turn.

### Waiting for delegated agents

- Wait on all relevant active agent IDs in one call with a 290-second timeout.
  On timeout, repeat; when agents become terminal, process their results and
  continue only with the remaining active IDs. Shorten the timeout only when
  the user requests frequent updates or the tool requires a lower maximum.

## Testing

- Tests must not read, write, replace, or delete live state, including real
  business data, config directories, installed executables, credentials, or
  production services. Use test-owned temporary directories, fixtures, fakes,
  or injected paths; never substitute live state for required isolation. Clean
  up only that test's own temporary directories and data after success or
  failure, preserving existing handling of unknown external outcomes and records.
- Isolate test data, configuration, and side effects; isolation alone does not
  require copies of source, dependencies, or build caches.
- Track disk space created by testing and development, including temporary
  databases, build outputs, and caches. Clean up task-owned resources when they
  are no longer needed, especially when they occupy 500 MiB or more. If a large
  resource must remain or cannot be safely removed, tell the user what remains
  and why; do not delete existing or shared data to reclaim space.
- Test observable behavior and stable contracts, not source shape. Use the smallest check that can catch a plausible regression.
- Do not add tests for source text, prompts, documentation, or pure deletion/stale cleanup. Add a test only for runtime behavior, parsing or schema validity, a machine-consumed artifact, or an externally promised contract.

## Git Best Practices

- Never add files under `.scratch/` to Git; they are local working material only.
- Before committing, review `git diff --cached`. Describe the final staged diff, not the editing journey or reverted work.
- Use only scoped Conventional Commits: `feat(<scope>): <description>`, `fix(<scope>): <description>`, `refactor(<scope>): <description>`, or `chore(<scope>): <description>`.
- Do not use Bitnami container images or Bitnami Helm charts.
- For new projects that do not publish packages to npm, prefer Bun. In existing repositories, use the package manager selected by the lockfile or project instructions. In Bun projects, add dependencies with `bun add <package>` in the workspace that owns `package.json`; do not edit dependency versions by hand.

## Aliases
ef = effect.TS
ff = fast-forward
con = continue
ccon = commit and continue
cap = commit and push
cnp = commit but not push
yr = use your recommendation
ka = keep it as-is
ssot = single source of truth
cpr = create pr
anno = annotate (task annotation)
ol = in the current project's checkout, inspect the current branch. On `main`,
run `og pull` only. Otherwise, identify the Grove Workers and Reviewers associated
with that branch or PR, run `og pull`, then have their owning Orc close them.
Other agents request that closure from the owning Orc. Invoking `ol` explicitly
authorizes early closure; respect lifecycle guards, inspect unknown outcomes,
and report any incomplete pull or closure.

## FlickNote Notes and Projects

Use FlickNote MCP `note_*` and `project_*` tools for all agent-initiated note and project operations. Do not invoke FlickNote note-management CLI commands through the shell. If MCP is unavailable or lacks the required operation, report the blocker instead of falling back to the CLI. Starting the MCP server and managing the FlickNote daemon are operational exceptions.

Create notes without specifying a project by default. Set or change a note's project only when the user requests a specific destination or to correct a verified misassignment.

Create a new project only when explicitly asked by the user. Scope projects to durable products, initiatives, or responsibilities rather than repositories or note types. Write each project's summary as a stable membership boundary that states what work belongs there and clarifies nearby ambiguous boundaries.
