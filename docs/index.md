# @deckyard/codehost

One API over the code forges, so a release script or a triage bot runs
against GitHub™, GitLab™ and Forgejo™ (and Gitea™) alike: repositories, issues,
change requests (pull and merge requests), releases and their assets,
branches, tags, files and commit statuses. It is a facade over three decks,
[`@deckyard/github`](https://deckyard.github.io/deck-github/),
[`@deckyard/gitlab`](https://deckyard.github.io/deck-gitlab/) and
[`@deckyard/forgejo`](https://deckyard.github.io/deck-forgejo/), which do the
talking; this deck picks the verb of the right one and makes the answers
look the same.

Only the common denominator is here. What one forge alone has (GitHub
Actions and secrets, GitLab pipelines, groups and approvals, webhooks,
milestones, reviews, GraphQL™) stays in the backend decks: see
[Beyond the common verbs](beyond.md#beyond-the-common-verbs).

- [Issues and change requests](issues.md): issues, comments, labels, pull
  and merge requests, merging
- [Releases, files and statuses](releases.md): releases and assets,
  branches and tags, files, commit statuses
- [Cheatsheet](cheatsheet.md): every export

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/codehost/" as codehost;
```

`jvc add @deckyard/codehost` vendors the three backend decks too. A program
imports one of them only to build a client with settings `connect` does not
take (see below).

## Guides

| Page | What it covers |
|---|---|
| [The Forge](forge.md) | one client over GitHub, GitLab and Forgejo |
| [What is normalised](normalised.md) | the common shapes, and where the forges still differ |
| [Issues and change requests](issues.md) | issues, pull and merge requests, comments |
| [Releases, files and statuses](releases.md) | releases and their files, commit statuses |
| [Beyond the common verbs](beyond.md) | a forge's own API through the same client |
| [Errors](errors.md) | the error kinds and what each forge's failures become |

## Trademarks

GitHub™ is a trademark of GitHub, Inc. GitLab™ is a trademark of GitLab Inc.
Codeberg™ is a trademark of Codeberg e.V. Other product and company names,
such as Forgejo™ and Gitea™, may be trademarks of their respective owners.
They are used only to identify the products this deck works with. This deck
is an independent project, not affiliated with, sponsored or endorsed by
GitHub, Inc., GitLab Inc., Codeberg e.V., the Forgejo project or CommitGo,
Inc.
