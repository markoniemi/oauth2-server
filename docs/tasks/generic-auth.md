---
id: generic-auth
status: plan_review
priority: medium
kind: task
---

- dynamic-form added mcp and related claude-code client
- analyze auth2-server, are any ways to make it more generic
- our customer is using self-installer keycloak with their apps, they could use auth2-server if it was generic enough
- could they use spring-boot auth server without oauth2-server?
- is there a competing github repo that i and my customers could use?

# Implementation Plan

## Conclusion

**Go ahead with steps 1-7 below: oauth2-server fits the customer's integration tests.** Production stays
on their Keycloak.

- **Speed.** It starts in about 3 s, `testcontainers-keycloak` in about 23 s (measured by the project owner).
  Measured here on 2026-12-26, `docker run` to first discovery response, 3 runs each: oauth2-server 4.5-5.6 s,
  `mock-oauth2-server` 2.2-2.5 s. So speed beats Keycloak, not the mock server.
- **Strictness.** It checks registered clients, redirect URIs, client secrets and passwords. The other fast
  option, `mock-oauth2-server`, has no client registry and skips those checks, according to its README.
  Tested: with an unregistered client and redirect URI the mock shows its login page, while oauth2-server
  never issues a code (400 once logged in).
- **Decided (project owner):** the tests need the full login flow, for the apps and for the claude-code MCP client.
  That rules out `mock-oauth2-server`, which lets a wrong redirect URI or client secret through.
- **What is missing** is configurable claims per user, so that tokens look like the customer's Keycloak tokens.

What it cannot do is test the customer's realm itself: mappers, realm roles, client settings. One or two
smoke tests against real Keycloak, run nightly or before a release, cover that.

## Answers

### What does the claude-code client need from the server?

Nothing new. It is an ordinary public PKCE client, added in dynamic-form's own config. Pre-registered
clients are still allowed by the MCP specification (2026-07-28). That version deprecates Dynamic Client
Registration and says servers SHOULD support Client ID Metadata Documents. Neither is needed while each
client is known in advance.

One limit: the token's `aud` is always the client id (`claude-code`), never the MCP server's URL. An MCP
server that enforces `aud` would reject it. dynamic-form does not enforce it today.

Run end to end on 2026-12-26 with the `latest` image: metadata, login, PKCE, token and `/userinfo` work, and an
extra `resource` parameter is accepted. A wrong password, callback port or PKCE verifier is refused. Two limits:

- **No refresh token.** Spring gives none to a public client, even with the `refresh_token` grant configured. Claude
  Code must log in again when the access token expires.
- **Access tokens last 5 minutes unless `access-token-time-to-live` is set.** dynamic-form's test config sets 1h for
  `claude-code`, its `docker-compose.yaml` does not. Step 6 fixes this.

### What stops an app written for Keycloak from using it?

| App expects (Keycloak) | oauth2-server today |
| :- | :- |
| `preferred_username`, `email`, `name` | Missing. The `profile` and `email` scopes are accepted, but the ID token and `/userinfo` contain no such claims |
| Roles in `realm_access.roles`, no prefix | `roles` claim with a `ROLE_` prefix, access token only |
| Issuer `https://host/realms/<name>` | Works with a context path of `/realms/<name>`, if the app uses OIDC discovery |
| Hardcoded `/protocol/openid-connect/*` paths | Different paths, though Spring Boot can change them by property |
| `scope` as a space-separated string | A JSON array. Spring resource servers accept both, other libraries may not |

The first two rows are the real gap, and step 1 closes them.

### Could they use Spring Boot's auth server without oauth2-server?

Yes. An empty Boot app with `spring-boot-starter-security-oauth2-authorization-server` and a YAML file
gives clients, OIDC, a login page and signing keys. This project adds only:

- more than one user (Boot's properties define a single one)
- the `roles` claim
- CORS for browser apps
- a public health endpoint
- the ready-made Docker image and the Testcontainers class

A Java team can own that code themselves, but making it production-grade (persistent keys, user store,
MFA) is work Keycloak has already done.

### Is there a competing repository?

Checked on GitHub on 2026-12-26. Only `mock-oauth2-server` was run.

| Project | Stars, latest release | Fit |
| :- | :- | :- |
| [keycloak](https://github.com/keycloak/keycloak) + [testcontainers-keycloak](https://github.com/dasniko/testcontainers-keycloak) | 38757, 26.8.4 (Dec 2026); 463, 4.4.1 (Nov 2026) | Exact match with production; imports a realm JSON. About 23 s to start, paid once per run if the container is shared. A prebuilt image with `withOptimizedFlag()` may cut that (not measured) |
| [navikt/mock-oauth2-server](https://github.com/navikt/mock-oauth2-server) | 452, 8.1.0 (Dec 2026) | **Closest competitor.** JVM library and Docker image, PKCE, login page, claims per user by JSON. No client registry: does not check client secrets, or that client ids and redirect URIs are registered. Starts in about 2.2 s |
| [Soluto/oidc-server-mock](https://github.com/Soluto/oidc-server-mock) | 290, 0.12.1 (May 2025) | Docker image with users and clients in config. No release for 19 months |
| [camcima/dev-oidc](https://github.com/camcima/dev-oidc) | 2, 0.12.0 (Dec 2026) | Similar idea, too new to depend on |
| [rauthy](https://github.com/sebadob/rauthy), [dex](https://github.com/dexidp/dex) | 1578, 0.38.5 (Dec 2026); 11343, 2.46.1 (Oct 2026) | Real identity providers, lighter than Keycloak. Only relevant if they want to leave Keycloak |

## Steps

1. **Claims per user.** Add an optional `claims` value to `SecurityProperties.User`, holding a JSON object:

   ```yaml
   app:
     security:
       users:
         - username: jane
           password: jane
           roles: [USER]
           claims: '{"preferred_username": "jane", "email": "jane@example.com",
                     "realm_access": {"roles": ["USER"]}}'
   ```

   JSON rather than nested YAML, because Spring binds a YAML list inside a free-form map as
   `{0=USER, 1=ADMIN}` (tested), which would put a broken `realm_access.roles` in the token. A JSON
   string also works as an environment variable in docker-compose. Invalid JSON fails at startup.
2. **Put them in the tokens.** Extend the existing token customizer in `SecurityConfig` to copy the claims
   into the access token and the ID token. `/userinfo` then returns the standard ones by scope with no
   further code. The protocol claims (`iss`, `sub`, `aud`, `exp`, `iat`, `nbf`, `jti`, `azp`, `nonce`,
   `sid`, `auth_time`, `scope`) are refused at startup. `roles` stays as it is, so a user without `claims`
   gets the same tokens as today.
3. **Tests.** Unit: claims reach both tokens, a nested list stays a list, a user without `claims` is
   unchanged, invalid JSON and protocol claims are refused. Integration: extend an existing login-flow
   test to check `/userinfo` returns `email`.
4. **Docs.** Usage guide: the `claims` property, a Keycloak-shaped example with a `/realms/<name>` context
   path, and the "not for production" limit, and the two public-client limits above. `TechSpec.md`: the new property.
5. **Show the 400 for a bad client.** Today an unknown client or wrong redirect URI sends an anonymous browser
   to the login page, because `/error` itself requires login. A misconfigured test looks like a normal login
   until after sign-in. Permit `/error` in `apiSecurityFilterChain` (one line) and test that the answer is 400.
6. **Longer access tokens** (decided by the project owner: this is a test server). In the bundled `application.yaml`
   raise `frontend-client` from 1h to 12h, and drop its `refresh-token-time-to-live`, which has no effect on a
   public client. Update `TechSpec.md` and the usage guide example. Spring has no server-wide setting: every other
   client gets 5 minutes unless its own config sets `access-token-time-to-live`, so the guide must say so. A test
   of expiry handling sets a short value the same way.
   In dynamic-form (separate repo and commit): set 12h for `claude-code` in `docker-compose.yaml`.
7. **Check dynamic-form.** Run its backend tests against the locally built image, as `CLAUDE.md` requires.

## Not in this task

- Dynamic registration, Client ID Metadata Documents, `aud` from the `resource` parameter: nobody needs them yet.
- Persistent keys, a user database, MFA: that is rebuilding Keycloak.
- Findings 1 and 2 in `docs/ReviewFindings.md`. Their own task, but **needed before the customer starts using
  this**: the hardcoded `localhost` breaks CI with a remote Docker host, and with only a `latest` image tag
  any push to master changes the server under their tests.

## Open questions (human)

1. ~~What would the customer use it for?~~ Answered: integration tests, not production.
2. ~~Would `testcontainers-keycloak` be enough?~~ Answered: too slow, 23 s against 3 s.
3. **Which claims do their apps read?** One decoded access token from their Keycloak, with personal data
   removed, would confirm that step 1 covers them. Not blocking: the claims are free-form.
