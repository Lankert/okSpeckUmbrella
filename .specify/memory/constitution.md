<!--
Sync Impact Report
- Version change: 1.3.0 -> 1.4.0
- Modified principles: none
- Added sections: VII. Spanish-First User Experience
- Modified sections: Technology and Scope Constraints
- Removed sections: none
- Follow-up TODOs: Set the original ratification date in place of TODO(RATIFICATION_DATE).
-->

# okSpeckUmbrella Constitution

## Core Principles

### I. Spec-Driven Delivery
Feature work MUST begin with a written, reviewable specification that states the problem, user
value, acceptance criteria, and explicit scope boundaries. Implementation MUST follow the approved
plan and tasks; agents MUST NOT introduce deferred or unrelated feature scope. This separation makes
requirements reviewable before code changes and prevents accidental scope growth.

### II. Template and Artifact Consistency
Resolved Spec Kit templates MUST define the structure and wording of generated specifications,
plans, tasks, checklists, and constitutions. Project-specific amendments MUST preserve the applicable
template hierarchy and MUST NOT modify shared template sources as a substitute for updating project
artifacts. Consistent artifacts keep downstream commands predictable and traceable.

### III. Test Before Completion (NON-NEGOTIABLE)
Behavior changes MUST be covered by the smallest existing test that fails without the change and
passes with it. Validation MUST include the relevant build or lint check when one exists. A task is
not complete until the expected behavior is verified and persistent in the repository.

### IV. Small, Reviewable, Reversible Changes
Every change MUST be scoped to the request and preserve unrelated behavior. Existing conventions,
configuration, formatting, and public interfaces MUST be retained unless a change is explicitly
required. Repository state and dirty worktree changes belong to their owners and MUST NOT be
overwritten, reverted, or repurposed without authorization.

### V. Traceability and Evidence
Plans, specifications, tasks, and implementation decisions MUST remain traceable to the initiating
request. Validation evidence MUST report what was run and the outcome, while unresolved failures
MUST be stated explicitly rather than hidden or success-shaped. Traceability enables reliable review
and handoff.

### VI. Umbrella-First Repository Structure
Every Spec Kit workflow MUST run from the Umbrella repository root and use the Umbrella-owned
`.specify/` structure for constitutions, specifications, plans, tasks, checklists, templates,
scripts, and governance decisions. Implementation belonging to a managed repository MUST occur
inside that repository's declared workspace directory, including `okWebPage/` for the current
frontend. Agents MUST NOT create duplicate governance or Spec Kit trees, copy managed source into
the Umbrella root, or replace repository-owned package, build, test, or release configuration.
The `okSpeckUmbrella.code-workspace` file MUST remain the declarative entry point for opening and
working across managed repositories. This rule preserves clear ownership and prevents implementation
work from obscuring Umbrella-level governance.

### VII. Spanish-First User Experience
All text presented to users by any managed application MUST be written in Spanish. This includes
labels, headings, navigation, instructions, messages, notifications, errors, forms, placeholders,
empty states, accessibility text, metadata visible to users, and generated or dynamic content.
Brand names and product names MUST remain unchanged. Technical identifiers and source-code strings
MUST be localized before reaching the user. Any intentional non-Spanish text requires an approved
specification exception and MUST be limited to user-requested or legally required content.

## Technology and Scope Constraints

This repository is the Umbrella repository for the okSpeck system and MUST manage or reference
multiple repositories over time. It MUST preserve repository boundaries and avoid coupling one
repository's implementation into another without an explicit integration contract.

At present, the Umbrella MUST include [okWebPage](https://github.com/Lankert/okWebPage) as the
single initial frontend repository. New repositories MUST NOT be added until a specification,
approved plan, and explicit integration scope justify the addition. The project MUST use
repository-supported tools and existing package managers or scripts rather than introducing parallel
tooling without a documented need.

The Umbrella MUST also provide a workspace that brings the managed repositories together for
consistent local development. The workspace MUST preserve each repository's independent Git history,
build, and release process. Workspace configuration MUST be declarative, reproducible, and
documented; it MUST NOT duplicate repository source or replace repository-owned tooling.

Constitution updates MUST be confined to `.specify/memory/constitution.md`; they MUST NOT change
application source, templates, commands, or other artifacts except in response to a separately
authorized workflow. Security, privacy, and authorization boundaries MUST be preserved in every
implementation and review.

## Development Workflow

Work MUST use the relevant Spec Kit stage: specify for requirements, plan for design, tasks for
execution ordering, implement for approved changes, analyze for cross-artifact consistency, and
converge for finding remaining unbuilt work. Required approval gates, tests, and validation commands
MUST be recorded in the applicable plan or task artifact. Any implementation deviation MUST be
documented and justified before completion.

## Governance

This constitution supersedes conflicting local practices for Spec Kit-governed work. Amendments
require a written rationale, an updated constitution version, an ISO 8601 date, and review of affected
templates and workflows without directly modifying dependent artifacts. A MAJOR version increments
for incompatible governance or principle redefinition; a MINOR version increments for a new or
materially expanded principle or section; and a PATCH increments for clarification or
non-semantic refinement. Compliance review MUST verify that artifacts follow applicable templates,
changes remain in scope, principles are declarative and testable, and required validation is
complete.

**Version**: 1.4.0 | **Ratified**: TODO(RATIFICATION_DATE): determine the original adoption date | **Last Amended**: 2026-12-26
