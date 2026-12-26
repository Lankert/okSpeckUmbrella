# Research: Inicio del consultorio psicológico

No unresolved technical questions remain. The specification intentionally leaves business content
and the WhatsApp number as placeholders.

## Page structure and content

- **Decision**: Implement one public landing page with an introduction, two distinct professional
  profiles, and appointment actions associated with their respective professionals.
- **Rationale**: The user journey is informational and transactional only at the point of external
  appointment contact; the existing App Router already provides a single home route.
- **Alternatives considered**: Separate profile routes were rejected for the first version because
  they add navigation and scope without a requirement for dedicated profile pages.

## Placeholder and WhatsApp behavior

- **Decision**: Keep specialties, descriptions, portraits, destination number, and initial message
  in an obvious replaceable configuration/content area. Do not construct an active WhatsApp link
  until a real number is supplied.
- **Rationale**: A fabricated specialty or number could mislead visitors or direct them to an
  unrelated recipient. An inactive pending state preserves the layout without suggesting that
  scheduling is available before configuration.
- **Alternatives considered**: A sample phone number or a generic `wa.me` destination was rejected
  because it cannot provide a valid, trustworthy appointment conversation.

## Visual system and responsive layout

- **Decision**: Reuse the existing `brand-purple`, `brand-teal`, `brand-black`, and `brand-gray`
  Tailwind theme colors; use readable neutral surface and text colors where needed for contrast.
  Stack profiles on narrow viewports and place them side-by-side when space permits.
- **Rationale**: The theme already reflects the supplied logo and the page has two peer profiles.
  Responsive stacking preserves their clarity on mobile.
- **Alternatives considered**: A profile carousel or tab control was rejected because it can hide
  one professional and makes comparison less direct. Replacing the established palette was rejected
  because the spec requires brand continuity.

## Accessibility and localization

- **Decision**: Use semantic page sections and headings, keyboard-operable appointment actions,
  visible focus, meaningful Spanish accessible names, and Spanish document metadata.
- **Rationale**: The page must remain usable with assistive technology and every user-facing string
  must follow the project constitution.
- **Alternatives considered**: Icon-only controls or images containing essential text were rejected
  because they can obscure labels and reduce accessibility.

## Existing project validation

- **Decision**: Use the repository's existing ESLint and Next.js production-build scripts and
  manually verify responsive behavior, content language, placeholders, and WhatsApp states.
- **Rationale**: `okWebPage/package.json` defines `lint` and `build` scripts and no separate test
  runner is configured.
- **Alternatives considered**: Adding a new test framework is deferred because it is not needed to
  execute this bounded page change and would add dependency and configuration scope.
