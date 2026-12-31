# Issue tracker: GitHub

<!-- Adapted from mattpocock/skills (MIT). setup-repo copies this to .agents/issue-tracker.md. -->

Tasks for this repo live in GitHub Issues of `hypertest-cloud/hypertest`. Specs live in the repo (`specs/<yyyy-mm>-<feature>/spec.md`); each spec has one **parent issue** that links to it, and tickets are its sub-issues. The repo and its issues are public: write specs and issues so they are fit to publish. Use the `gh` CLI for everything.

Before the first write in a session, confirm the target: `gh repo view --json nameWithOwner`. Never file issues anywhere else.

## Operations

- **Create:** `gh issue create --title "..." --body-file <tmp.md> --label "<labels>"` (write the body to a temp file outside the repo).
- **Read:** `gh issue view <n> --json number,title,body,labels,comments,state`
- **List:** `gh issue list --state open --label "<label>" --json number,title,labels`
- **Search for duplicates:** `gh issue list --state all --search "<keywords>" --json number,title,state`
- **Sub-issue of a parent:** `gh issue create --parent <parent> ...` or `gh issue edit <parent> --add-sub-issue <child>`
- **Blocking:** `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <n>`. Fallback: a `Blocked by: #n` line at the top of the body. A ticket is startable when all blockers are closed.
- **Comment:** `gh issue comment <n> --body-file <tmp.md>`
- **Labels:** `gh issue edit <n> --add-label "..." --remove-label "..."`
- **Close:** comment the reason first, then `gh issue close <n>`.
- **Project board (optional):** `gh project item-add <project-number> --owner hypertest-cloud --url <issue-url>`

## Mapping for skills

- "Publish the spec": write `specs/.../spec.md`, then create the parent issue titled `Spec: <feature>` linking to the file.
- "Publish tickets": one issue per ticket, blockers first, each a sub-issue of the parent.
- "Fetch the ticket": read the issue, its parent, and the linked `spec.md`.
- "Record progress": comment on the ticket issue.

## Pull requests as a triage surface

**PRs as a request surface: no.**
