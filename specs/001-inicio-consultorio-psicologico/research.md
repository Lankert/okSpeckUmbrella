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

- **Decision**: Keep specialties, descriptions, portraits, schedule, destination number, and
  initial message in replaceable static content. Generate calendar dates from explicit recurring
  weekdays and show only configured hour ranges or shift labels. Do not activate scheduling until
  a real WhatsApp number is supplied.
- **Rationale**: A fabricated specialty, number, or exact time could mislead visitors. A selected
  date and schedule entry are sent to WhatsApp as a request; the page does not claim the appointment
  is confirmed or persist visitor data.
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

## Mexican mandatory rest days

- **Decision**: Exclude Mexico's national mandatory rest dates under Article 74 of the Federal
  Labor Law from scheduled appointment dates. Calculate fixed dates, movable Monday observances,
  and the October 1 presidential-transition date every six years from 2024 locally, without a
  calendar API. Use the current professional schedules, which do not include Sundays, for the
  election-day exception.
- **Rationale**: This avoids offering appointments on statutory rest days while keeping the page
  static, predictable, and independent of third-party calendar services.
- **Source**: [Federal Labor Law, current text](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFT.pdf);
  the [Deputies' legislative history](https://www.diputados.gob.mx/LeyesBiblio/ref/lft.htm)
  records the 2024 amendment establishing October 1 every six years.
- **Alternatives considered**: Religious, school, and local holidays were excluded because the
  user selected national statutory rest days rather than all cultural observances.
