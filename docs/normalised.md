# What is normalised

| Concept | GitHub | GitLab | Forgejo | This deck |
|---|---|---|---|---|
| issue state | `open`, `closed` | `opened`, `closed` | `open`, `closed` | `open`, `closed` |
| change request state | `open`, `closed` + `merged` flag | `opened`, `locked`, `closed`, `merged` | `open`, `closed` + `merged` flag | `open`, `closed` (not merged), `merged`; `locked` is `open` |
| change request number | `number` | `iid` | `number` | `number` |
| draft | `draft` member | `Draft:`, `[Draft]`, `(Draft)` title prefix + `draft` | `WIP:`, `[WIP]` title prefix (`draft` member on newer releases) | `isDraft`; the prefix is taken off `title`; a draft is never `mergeable` |
| merge commit | test merge commit while open | none for a fast-forward | set when merged | `mergeSha`: what landed on the base branch, "" until merged |
| commit-status states | `pending`, `success`, `failure`, `error` | `pending`, `running`, `success`, `failed`, `canceled`, `skipped`, ... | `pending`, `success`, `failure`, `error`, `warning` | `pending`, `success`, `failure`, `error` (`forgeState` keeps the original) |
| release asset | an asset | a release link (to a generic package) | an attachment | an `Asset`; `uploadAsset` makes the package and the link on GitLab |
| release id | id | none, the tag is the key | id | `id`, 0 on GitLab |
| labels on an issue | names, created when missing | names, created when missing | names of existing repository or organization labels; others are dropped | names, created when missing everywhere |
| comments | issue comments | notes, system notes among them | issue comments | `Comment`; GitLab's system notes left out |
| directory entry types | `file`, `dir`; a symlink or submodule is listed as `file`, the git tree has the modes | `blob`, `tree`, `commit` | `file`, `dir`, `symlink`, `submodule` | as Forgejo (a git blob of mode `120000` is a `symlink`); GitHub is read from the directory's git tree, one request more |

The commit-status mapping in detail: GitLab's `running`, `created`,
`manual` and the other waiting states read as `pending`, `failed` as
`failure`, `canceled` as `error`, `skipped` as `success`; Forgejo's
`warning` (the check finished with warnings) and `skipped` read as
`success`, as GitLab's success with warnings does, and `forgeState` keeps
`warning` for a caller that wants it to block; an unknown state reads as
`pending`. Set on GitLab, `failure` becomes `failed` and `error` becomes
`canceled`.

## Where the forges differ

Some differences cannot be smoothed over without guessing; this is what the
deck decided.

- **Merge styles.** `merge`, `squash` and `rebase` work on GitHub and
  Forgejo. GitLab chooses between a merge commit and a fast-forward by the
  project's merge method, not per merge: `merge` merges with that method,
  `squash` squashes first, `rebase` is refused (`CodehostError`, status 0,
  nothing sent).
- **Deleting the branch after a merge.** `deleteBranch` deletes the head
  branch only when it lives in the same repository; a fork's branch is
  never touched, on any forge (the deck reads the change request first to
  tell). A branch the forge deletes by its own setting (GitHub's
  "automatically delete head branches", a GitLab merge request opened with
  "delete source branch") is deleted either way. GitLab deletes it in the
  background, a moment after the merge returns.
- **Labels.** `setIssueLabels` and `addIssueLabels` create a missing label
  on every forge. GitHub and GitLab do that themselves; Forgejo drops a name
  it has no repository or organization label for, so the deck creates those
  in `LABEL_COLOR` and adds them. GitLab refuses a label name with a comma.
  `removeIssueLabel` of a label the issue does not have is a 404 on GitHub
  and no error elsewhere; on Forgejo and Gitea the deck reads the issue's
  labels for the id (Gitea takes no name). `labels` lists a GitLab project's
  group labels, but not a Forgejo organization's.
- **Drafts.** `createChangeRequest(..., true)` opens a draft on GitHub, and
  on GitLab and Forgejo puts `Draft: ` or `WIP: ` in front of the title,
  which is how they mark one. A title with a prefix that forge reads as a
  draft keeps it (GitLab: `Draft:`, `[Draft]`, `(Draft)`; Forgejo and
  Gitea: `WIP:`, `[WIP]`, any case); another forge's prefix does not count
  (GitLab no longer reads `WIP:`, Forgejo never read `Draft:`). With
  `isDraft` false such a title is refused (status 0, before any request),
  since that forge would open a draft anyway; another forge's prefix is
  ordinary text.
- **Numbers** below 1 are refused before anything is sent, on every forge.
- **Pre-releases.** GitLab has none: `createRelease(..., true)` is refused
  there. Its upcoming releases (a release date in the future) are not
  drafts either; `isDraft` is false on GitLab.
- **Asset downloads.** `downloadAsset` sends the client's token to the
  forge's own address only. GitHub's redirect to its storage host is
  followed without it; an asset whose URL lies elsewhere (common for a
  GitLab release link to a CI artifact or another site) is refused: fetch
  its `downloadUrl` with `http` yourself, without the token.
- **Asset uploads on GitLab** go to the project's generic package registry
  as `<project>/<tag>/<name>` (`<project>` the last segment of the path),
  then a `package` link is added, as `glab` does it. The tag and the file
  name must then be letters, digits and `._+-` (the name also `~@`).
- **Commit statuses** take a commit SHA, not a branch: GitLab wants one.
  GitLab also refuses some moves between states, such as `success` back to
  `pending` (HTTP 400).
- **Issue numbers on GitHub and Forgejo** are shared with pull requests:
  `issue` of a pull request's number answers with `isChangeRequest` set,
  and the label verbs work on pull requests too. On GitLab they are
  separate.
