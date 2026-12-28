---
id: update-spring-boot
status: in_review
priority: medium
kind: task
---

The project is on Spring Boot 4.0.3 and dynamic-form is on 4.1.2. Take at least the latest 4.0 patch; the plan should say whether to move to a newer minor version instead. Run all tests here and dynamic-form's backend tests, and update the version numbers in the docs.

## Result

- Spring Boot 4.0.3 -> 4.1.4 (Spring Security 7.1.4). Chosen over the latest 4.0 patch (oldest line) and 4.2.1 (ahead of
  dynamic-form, which is on 4.1.2).
- Removed our Testcontainers version pin (2.0.3). Spring Boot now supplies 2.0.5, the version dynamic-form uses.
- Version numbers updated in `README.md`, `docs/`, `.claude/CLAUDE.md` and the backend skill. No Java code changed.

## AI review

Reviewed the task's own commits: with `create_branch: false` the range `master...HEAD` is empty.

1. `test`: 8 of 8 unit tests passed.
2. `simplify`: done inline without its four agents, as the diff was ten version lines. Found and removed the outdated Testcontainers pin.
3. `code-review` medium: no important findings. Ran on the upgrade commit, before the pin was removed.
4. `ponytail-review`: no findings; covered both changes.
5. `test` again, as the full suite: 8 unit and 30 integration tests passed.

dynamic-form's backend with the upgraded server image: 75 unit and 7 integration tests passed (admin login, browser UI, MCP).
Ran before the pin was removed; that change does not affect the image, only the library's Testcontainers version.

## How to review

1. Read `git show 114b7f9 a60c5c5`: one version line and one deleted pin in `pom.xml`, the rest is docs.
2. With Docker running, run `mvn verify`. Expect `BUILD SUCCESS` with 8, 10 and 20 tests.
3. On GitHub, check that the `oauth2-server-built` run of dynamic-form from 2026-12-28 is green. It was still running when this was written.
