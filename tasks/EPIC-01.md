# tripmate-contracts -- EPIC-01 Tasks: Authentication and User Profiles

**Document type:** Task file\
**Epic:** EPIC-01, Phase 1\
**Repository:** `tripmate-contracts`\
**Machine:** Mac 1\
**Spec:** [EPIC-01 spec](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/specs/epic-01/spec.md)\
**Status:** Proposed\
**Version:** 1.0

The tasks of EPIC-01 in this repository, in the order they start. Each task holds everything its Trello card will say ([development-flow.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/development-flow.md), section 1). The behaviour, the design, the order of the cards across repositories, and the checkpoints are in the spec, section 6.

Test case levels are the letters of [test-strategy.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/test-strategy.md), section 2. A case of level M has no automated test; it is shown once by hand and listed under Manual checks.

| Task | Title | Size | Risk | Depends on | Wave |
|------|-------|------|------|------------|------|
| [C0](#c0) | AUTH-01 Accounts contract draft | XS | High | B0 | 2 |
| [C1](#c1) | AUTH-01 Accounts contract release | XS | High | B8 | 8 |

## C0

**C0 AUTH-01 Accounts contract draft**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-contracts` |
| Machine | Mac 1 |
| Size | XS |
| Risk | High: it changes the contract |
| Depends on | B0 |
| Requirements | AUTH-01, AUTH-02, AUTH-03, AUTH-06, AUTH-07: the endpoints of spec 4.2 |
| Spec sections | 2.5, 4.2, 6.2, 6.6, 7.2 |
| Design | -- |
| Wave | 2 |

**Scope**

- The draft `openapi.json` that B0 publishes, tagged as a draft, for example `contracts-v1.1.0-draft.1`: it has every endpoint of spec 4.2.
- Text in Vietnamese and in English for every error code of spec 2.5, the field codes too: `request.invalid`, `auth.email_invalid`, `auth.password_too_short`, `auth.password_too_long`, `auth.password_too_common`, `profile.display_name_invalid`, `auth.invalid_credentials`, `auth.session_ended`, `auth.origin_refused`, `auth.session_not_found`, `auth.email_taken`, `auth.link_expired`, and `auth.session_is_current`; the translation check passes.
- The breaking-change check of the draft against the last release tag passes: the draft only adds.
- The Web and Mobile mock cards, W1a to W8a and M1a to M8a, build against this draft.

**Leaves out**

- The endpoints, their request and response schemas, and the error codes in the contract, which return `501` until built: B0 in `tripmate-backend`.
- `GET /v1/me/readiness-summary`: EPIC-13.
- The codes `auth.not_signed_in` and `auth.token_expired`: they already exist ([api-design.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/api-design.md), section 4.2).
- The released contract: C1.

**Done when**

The draft `openapi.json` is tagged, for example `contracts-v1.1.0-draft.1`; every error code of 2.5 has text in both languages

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| C0-1 | Main | The merged stub | A draft tag whose `openapi.json` has every endpoint of 4.2 | C |
| C0-2 | Main | Every code of 2.5, the field codes too | Text in Vietnamese and in English; the translation check passes | C |
| C0-3 | Edge | The draft against the last release tag | The breaking-change check passes: it only adds | C |

**Manual checks**

- [ ] Checkpoint: The draft contract: every request, response, and error code the screens need, before the mock cards start

## C1

**C1 AUTH-01 Accounts contract release**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-contracts` |
| Machine | Mac 1 |
| Size | XS |
| Risk | High: it changes the contract |
| Depends on | B8 |
| Requirements | AUTH-01, AUTH-02, AUTH-03, AUTH-06, AUTH-07: the endpoints of spec 4.2 |
| Spec sections | 4.2, 5.1, 6.2, 7.2 |
| Design | -- |
| Wave | 8 |

**Scope**

- The contract after B8, with no operation marked `x-stub`, tagged as a release.
- The contract check against the last draft: an operation or a field added since the last draft is named and passes, and the integration cards take the change; a change that breaks the last draft fails C1, and a new draft comes before the release.
- Schemathesis passes on every accounts operation of the backend against the released contract.
- The Web and Mobile integration cards, W1b to W8b and M1b to M8b, switch to this release.

**Leaves out**

- The accounts endpoints themselves and the protected endpoints test: B1 to B12 and B8 in `tripmate-backend`.
- Switching each screen to the real API: the integration cards W1b to W8b and M1b to M8b.

**Done when**

The released `openapi.json` is tagged; the contract check against the last draft passes

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| C1-1 | Main | The contract after B8 | No operation is marked `x-stub`; a release tag | C |
| C1-2 | Main | The backend against the released contract | Schemathesis passes on every accounts operation | C |
| C1-3 | Edge | An operation or a field added since the last draft | The check names it and passes; the integration cards take the change | C |
| C1-4 | Error | A change that breaks the last draft | The check fails and names it; a new draft comes before the release | C |

**Manual checks**

None.

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-12-01 | First version: the 2 tasks of EPIC-01 in this repository, from the EPIC-01 spec, sections 6 and 7, with scope, what each leaves out, the reason for its risk level, and its manual checks. |
