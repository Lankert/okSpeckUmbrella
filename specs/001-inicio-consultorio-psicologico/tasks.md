# Tasks: Inicio del consultorio psicológico

**Input**: Design documents in `specs/001-inicio-consultorio-psicologico/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/home-page-ui.md`

**Tests**: No automated test tasks were requested. Run the existing lint/build commands and perform
the independent manual checks below.

**Organization**: Tasks are grouped by user story so each story can be implemented and verified as
an increment.

## Phase 1: Setup

**Purpose**: Project initialization and basic structure.

The existing `okWebPage` project, dependencies, App Router, CSS theme tokens, lint script, and
build script are already present. No setup task or new dependency is required.

---

## Phase 2: Foundational

**Purpose**: Shared content and document-language prerequisites required by the user stories.

- [X] T001 [P] Set the document language to Spanish and update the page title and description in `okWebPage/app/layout.tsx`.
- [X] T002 [P] Create static consultory content and the two stable professional records in `okWebPage/app/data/clinic-content.ts`; follow `data-model.md` for `Consultorio.nombre`, `Consultorio.presentación`, `Consultorio.profesionales`, `Profesional.identificador`, and `Profesional.nombre público`.

**Checkpoint**: Shared Spanish metadata and the canonical static content are ready.

---

## Phase 3: User Story 1 - Conocer el consultorio y sus profesionales (Priority: P1) 🎯 MVP

**Goal**: Visitors can identify the consultory and both professionals from the home page.

**Independent Test**: Open the home page and confirm the Spanish introduction and two distinct
profiles visibly identify Psic. Samantha Uribe and Psic. Pablo Acosta.

### Implementation for User Story 1

- [X] T003 [US1] Render the Spanish consultory introduction and two semantic professional profile cards from `okWebPage/app/data/clinic-content.ts` in `okWebPage/app/page.tsx`, using the shared class names `consultory-page`, `consultory-intro`, `professional-grid`, and `professional-card`; point the Profesionales navigation link to the profile grid.
- [X] T004 [P] [US1] Style `consultory-page`, `consultory-intro`, `professional-grid`, and `professional-card` for mobile and desktop in `okWebPage/app/globals.css`, reusing the existing brand color tokens, maintaining readable contrast, and offsetting the profile-grid scroll target below the sticky header.

**Checkpoint**: The introductory content and both professional identities are independently
visible and usable without appointment configuration.

---

## Phase 4: User Story 2 - Conocer las especialidades disponibles (Priority: P1)

**Goal**: Visitors can associate each specialty and biography placeholder with the correct
professional without mistaking pending content for confirmed information.

**Independent Test**: Review both profiles and confirm each has a clearly marked, replaceable
specialty and biography placeholder; neither profile claims an unprovided specialty or credential.

### Implementation for User Story 2

- [X] T005 [US2] Add replaceable Spanish biography and specialty placeholders plus optional portrait data and accessible alternative text to `okWebPage/app/data/clinic-content.ts` and render the pending states in `okWebPage/app/page.tsx`; follow `data-model.md` for `Profesional.biografía`, `Profesional.especialidades`, and `Profesional.retrato`.

**Checkpoint**: Each profile shows its own confirmed or explicitly pending professional details.

---

## Phase 5: User Story 3 - Solicitar una cita por WhatsApp (Priority: P1)

**Goal**: Visitors can request an appointment through the appropriate professional's WhatsApp
conversation when a real destination is configured.

**Independent Test**: With no phone number, confirm that no active or malformed calendar action is
rendered. With a configured destination, verify dates against each professional's recurring
schedule, then confirm the selected date and scheduled time are included in the WhatsApp message.

### Implementation for User Story 3

- [X] T006 [US3] Add a configurable Spanish initial message, recurring weekdays, an unconfigured destination state, and the yearly Mexican mandatory-rest-day calculation in `okWebPage/app/data/clinic-content.ts` and `okWebPage/app/data/mexican-holidays.ts`; render each appointment action with the accessible date selector in `okWebPage/app/components/appointment-scheduler.tsx` and `okWebPage/app/page.tsx`, continuing to WhatsApp with the selected date and schedule time slot. Configure Samantha's 50-minute weekday slots from 3:00 p. m. through the 8:00 p. m. start, Pablo's 50-minute weekday slots through 8:40 p. m., and retain Saturday's unspecified morning shift. Follow `data-model.md` for `Datos de atención.horarios`, `Datos de atención.duración de consulta`, `Acción de cita.destino de WhatsApp`, and `Acción de cita.mensaje inicial`.

**Checkpoint**: Appointment requests use only configured days and schedule entries, remain clearly
associated with the professional, and never imply a confirmed booking or use a fabricated number.

---

## Phase 6: User Story 4 - Consultar los datos de atención de cada profesional (Priority: P2)

**Goal**: Visitors can review confirmed service and appointment information for the correct
professional without assuming it applies to the other profile.

**Independent Test**: Confirm both cards display only their respective supplied details and links,
including Samantha's services, education, schedule, and appointment-management hours.

### Implementation for User Story 4

- [X] T007 [US4] Add provider-specific services, schedule, pricing, billing, booking requirements, location, policies, and external links to `okWebPage/app/data/clinic-content.ts`, following `specs/001-inicio-consultorio-psicologico/data-model.md`.
- [X] T008 [US4] Render each professional's confirmed details and links only in their own card, retaining only genuinely unprovided fields as pending in `okWebPage/app/page.tsx`.
- [X] T009 [US4] Style the expanded profile cards and responsive provider-information grid in `okWebPage/app/globals.css`.
- [X] T010 [US4] Update provider-specific information requirements and manual validation guidance in `specs/001-inicio-consultorio-psicologico/spec.md`, `specs/001-inicio-consultorio-psicologico/data-model.md`, and `specs/001-inicio-consultorio-psicologico/quickstart.md`.

**Checkpoint**: Each professional's confirmed details are visible only in their own card; missing
information remains independently pending.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Validate the complete page against the spec and the project standards.

- [X] T011 Review Spanish copy, metadata, provider-specific content, keyboard focus, responsive layout, and color contrast in `okWebPage/app/layout.tsx`, `okWebPage/app/page.tsx`, `okWebPage/app/data/clinic-content.ts`, and `okWebPage/app/globals.css`; run `npm run lint` and `npm run build` from `okWebPage/` using the existing scripts in `okWebPage/package.json`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No work is required; the application and its tooling already exist.
- **Foundational (Phase 2)**: No external phase dependency; T001 and T002 may run in parallel.
- **User Story 1 (Phase 3)**: Starts after the foundational tasks. T003 depends on T002; T004
  can run in parallel with T003 after the foundation is ready.
- **User Story 2 (Phase 4)**: Depends on User Story 1's profile presentation so placeholders can
  be shown in the established profile regions.
- **User Story 3 (Phase 5)**: Depends on User Story 2's profile data and presentation.
- **User Story 4 (Phase 6)**: Depends on User Story 2's profile data and User Story 3's
  appointment-action structure.
- **Polish (Phase 7)**: Depends on all four user stories.

### User Story Dependencies

- **User Story 1 (P1)**: Depends only on the foundational phase.
- **User Story 2 (P1)**: Depends on User Story 1's profile structure.
- **User Story 3 (P1)**: Depends on User Story 2's professional profile data.
- **User Story 4 (P2)**: Depends on the established profile cards and provider-specific
  appointment-action structure; Pablo's information must not be shared with Samantha.

### Dependency Graph

```text
T001 ─┐
      ├─> Foundation ─┬─> T003 ─┐
T002 ─┘               └─> T004 ─┴─> T005 ─> T006 ─> T007 ─> T008 ─> T009 ─> T010 ─> T011
```

T004 is a User Story 1 styling task and may be implemented in parallel with T003.

### Parallel Opportunities

- **Foundational**: T001 (`app/layout.tsx`) and T002 (`app/data/clinic-content.ts`) edit different
  files and can run in parallel.
- **User Story 1**: T003 (`app/page.tsx`) and T004 (`app/globals.css`) edit different files; their
  class names are specified in both tasks so they can be developed in parallel.
- **User Stories 2 and 3**: Each has one integrated task across the content and page files; do
  not split these tasks concurrently because they update the same files.
- **User Story 4**: T007-T010 are sequential because the data, page, styling, and documentation
  form one provider-specific information increment.

## Parallel Examples

### Foundational

```text
Task: T001 Set the Spanish document language and metadata in okWebPage/app/layout.tsx
Task: T002 Create the static consultory and professional records in okWebPage/app/data/clinic-content.ts
```

### User Story 1

```text
Task: T003 Render the consultory introduction and profile cards in okWebPage/app/page.tsx
Task: T004 Style the agreed page and profile classes in okWebPage/app/globals.css
```

### User Story 4

```text
Task: T007 Add provider-specific appointment details in okWebPage/app/data/clinic-content.ts
Task: T008 Render those details only in Pablo's card in okWebPage/app/page.tsx
Task: T009 Style the responsive provider details in okWebPage/app/globals.css
Task: T010 Update the feature specification, data model, and quickstart checks
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete T001 and T002.
2. Complete T003 and T004.
3. Independently validate the consultory introduction and both professional names.
4. The MVP can be reviewed without a configured WhatsApp number; appointment integration follows
   in later increments.

### Incremental Delivery

1. Complete the foundational tasks, then deliver User Story 1.
2. Add User Story 2 and verify the profile-specific placeholders.
3. Add User Story 3 and verify both the pending and configured WhatsApp states.
4. Add User Story 4 and confirm Pablo's details remain exclusive to his card.
5. Complete T011 and confirm the production build and lint checks pass.

## Format Validation

Every task uses a checkbox with completion state, sequential task ID, optional parallel marker,
required user-story label in story phases, and an explicit file path. No test
task was added because tests were not requested and the design specifies existing lint/build
checks plus manual independent tests.
