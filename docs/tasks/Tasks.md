---
create_branch: false
create_pull_request: false
squash_on_merge: true
commit_state_changes: true
main_branch: master
---

# Task Backlog

Inbox for new tasks. A human adds an entry; the AI turns it into a task file. See
`README.md` for how. The rules come from the `task` plugin, not from this
directory.

The frontmatter above is this project's configuration. `create_branch` decides
whether a task may have its own branch; `create_pull_request` decides whether
reaching `in_review` opens a pull request on GitHub, or a merge request on GitLab;
`squash_on_merge` decides whether merging a task branch squashes it into one
commit; `commit_state_changes` decides whether a status change is a commit of its
own, and with it where the task file and these brackets live. Off means the change
rides on the next commit that has content and the state travels with the work, so
a task with a branch becomes one commit on `main` and this backlog is stale until
the merge. The first two are ceilings: `false` takes the
thing away from every task, whatever else is written down. Edit them here and the
next task follows them.

One more key is not written above because it is empty by default:
`pull_request_url`, where requests are created and tracked when `origin` is not the
review host. Empty means the host comes from `origin`. Only `github.com` and
`gitlab.com` can be driven, so any other host is refused by name rather than
attempted.

Entry format: `### [<kind>: ]<short title> [<status>, <priority>]` plus a short
explanation. Once the AI has created the task file, it adds a `file: <link>` line
under the heading and keeps the brackets up to date as the status changes. An entry
is removed when its task is cleaned, so this file shows open work only.

Keep a heading short and plain: it becomes the task file's name, and the branch
name when the project uses branches.

Kinds, written before a colon, decide what the branch is called and nothing else:

* `feature: add a login page` - branch `feature/add-a-login-page`.
* `bug: duplicate invoice rows` - branch `bug/duplicate-invoice-rows`.
* `task: bump the version` - branch `task/bump-the-version`.

**No prefix means `task`.** The prefix is dropped from the file and branch name, so
`feature: add a login page` gives `add-a-login-page.md`. A word before a colon that
is not one of the three is simply part of the title.

Statuses:

* `draft` - written down, not planned yet.
* `planning` - a human asked the AI to plan it.
* `plan_review` - the AI wrote a plan and is waiting for you to accept it. Set
  `planned` to accept it, or `planning` to send it back for a rewrite.
* `planned` - cleared to implement, and only ever set by you: from `plan_review`
  once you accepted the plan, or straight from `draft` **with no plan** in the
  task file, which waives planning and tells the AI to go straight to the code.
* `in_progress` - the AI is implementing it.
* `in_review` - the implementation is ready, waiting for review.
* `changes_requested` - review asked for changes.
* `approved` - review passed, ready to land.
* `done` - merged, or committed on `main` when the project uses no branches.
* `cancelled` - it will not happen, or it happened and was reverted. Yours to set,
  from any status but `done`, and nothing comes back out of it. The AI deletes the
  task's unmerged branch and leaves anything already on `main` alone.

Priorities: `high` | `medium` | `low`.

---

## Backlog

### prepare for external use [planning, high]

Customers will use the server and `OAuth2Container` in their integration tests. Do this before `generic auth`.

- publish the Docker image with a version tag, not only `latest`, and let the library default to the matching version (finding 2 in `docs/ReviewFindings.md`)
- `OAuth2Container.getAuthServerUrl()`: use the Docker host instead of hardcoded `localhost`, and fix the test that expects `localhost` (findings 1 and 4)
- add a `LICENSE` file; a human must choose the licence
- replace the placeholder Maven group id `com.example`; a human must choose the new one. dynamic-form's poms need the same change

### generic auth [plan_review, medium]
file: [generic-auth.md](generic-auth.md)

- dynamic-form added mcp and related claude-code client
- analyze auth2-server, are any ways to make it more generic
- our customer is using self-installer keycloak with their apps, they could use auth2-server if it was generic enough
- could they use spring-boot auth server without oauth2-server?
- is there a competing github repo that i and my customers could use?

### fix TechSpec errors [planned, medium]

`docs/TechSpec.md` says things the server does not do. Check each against the code and correct it:

- default login `admin`/`admin`: no users exist by default
- public clients get refresh tokens: Spring gives them none
- CORS follows the clients' redirect URIs: it is a separate setting, `app.cors.allowed-origins`
- `withRequireProofKey(true)` and the `Client` constructor: neither is in the library

### update Spring Boot [in_progress, medium]
file: [update-spring-boot.md](update-spring-boot.md)

The project is on Spring Boot 4.0.3 and dynamic-form is on 4.1.2. Take at least the latest 4.0 patch; the plan should say whether to move to a newer minor version instead. Run all tests here and dynamic-form's backend tests, and update the version numbers in the docs.
