# vc-stage5-csharp

**Scaled Video Club — Stage 5: C# WPF**

Part of the [Scaled Video Club](https://github.com/scaledVideoClub) project.
A video rental system built across 7 stages, each reflecting the tools and practices of its era.

---

## Stage Overview

| Field | Value |
|-------|-------|
| Stage | 5 of 7 |
| Stack | C# WPF / .NET |
| Paradigm | Layered architecture |
| Constraint | Stock (physical copies) |
| Environment | .NET / Windows |

---

## What Is New in This Stage

- Formal layered architecture (UI, service, repository)
- Interface contracts defined before implementation
- Email notifications (return reminders, debt alerts)
- Customer account statement (balance and history)
- TDD introduced for the first time

---

## Development Strategy

This stage reflects mid-2000s enterprise .NET practices. TDD is now an established
discipline. Layered architecture implies testable boundaries — enforce them.

### Spec-Driven Development
Full spec-driven: no story starts without acceptance criteria and a referenced
tech spec section. Domain model and tech spec must be stable before any code is written.
Interface contracts (service signatures) defined in the spec before implementation.

### Testing
TDD starts here. Unit tests written before the implementation they cover.
Test project lives alongside the main project. Minimum coverage: all service-layer logic.
Use MSTest or xUnit (defined in tech spec). Tests run before every merge.

### Code Review
Formal Claude CR on every PR: paradigm correctness, layer boundary violations,
spec compliance, and test coverage of new logic.
CR is blocking — no merge without a passing review pass.

### Version Control
TFS and advanced SVN were common. GitHub-style PRs are becoming the norm.
Use feature branches (`feature/<name>`). Merge to `main` via PR only.
PR must include a description and a resolved CR pass before merge.
`main` is protected — no direct pushes.

### Docs & Jira
Full Jira workflow. Story estimation required (even rough T-shirt sizing).
PRs must include: summary, spec reference, test summary, and any open questions.
All four `/docs/` files completed before stage closure.

---

## Repository Structure

```
/specs/
  prd.md
  domain.md
  tech.md
  test_cases.md
/src/
  VideoClub.UI/
  VideoClub.Services/
  VideoClub.Data/
  VideoClub.Domain/
/tests/
  VideoClub.Services.Tests/
/docs/
  setup.md
  run.md
  decisions.md
  retrospective.md
.github/
  pull_request_template.md
CLAUDE.md
README.md
```

---

## Forbidden Concepts

The following must not appear in this stage, even if they seem natural:

- No web interfaces, REST APIs, or HTTP (Stage 6+)
- No BDD frameworks or acceptance test tooling (Stage 6+)
- No CI pipelines — tests run locally before merge (Stage 6+)
- No background jobs or async workers (Stage 7+)
- No dependency injection containers (acceptable only if era-appropriate, document the decision)

---

## Definition of Done

- [ ] All PRD flows work end-to-end (demonstrable in the WPF environment)
- [ ] All test cases in `test_cases.md` pass
- [ ] All service-layer logic has unit test coverage
- [ ] All feature branches merged to `main` via PR with CR resolved
- [ ] `docs/setup.md`, `run.md`, `decisions.md` are complete
- [ ] `docs/retrospective.md` is written

---

*See [vc-project](https://github.com/scaledVideoClub/vc-project) for the master context and full stage map.*
