# Data Model: Inicio del consultorio psicológico

This feature uses static presentation data only. It introduces no database, persistence, accounts,
or patient records.

## Consultorio

- **nombre**: Public name; placeholder until supplied.
- **presentación**: Short Spanish description of the service.
- **profesionales**: Exactly the two profiles defined below.

## Profesional

- **identificador**: Stable internal identifier for the profile.
- **nombre público**: `Psic. Samantha Uribe` or `Psic. Pablo Acosta`.
- **biografía**: Spanish text, visibly marked as pending until confirmed.
- **especialidades**: Zero or more confirmed specialty labels; pending values are not represented
  as established facts.
- **retrato**: Optional image; when absent, use a neutral placeholder.
- **acción de cita**: Optional appointment action associated with this professional.

### Validation rules

- Both provided professional names are required and displayed distinctly.
- Placeholder copy is visibly identifiable and replaceable.
- No specialty, biography, credential, or photograph is fabricated.
- Alternative text is Spanish and describes a meaningful portrait; decorative imagery has empty
  alternative text.

## Acción de cita

- **profesional**: Optional associated profile.
- **destino de WhatsApp**: Optional phone number supplied by the consultory.
- **mensaje inicial**: Editable Spanish appointment request message.
- **estado**: Pending when no real destination is configured; active only when a valid destination
  is supplied.

### Validation rules

- A missing phone number does not produce an active or malformed link.
- A configured destination contains only the intended country code and subscriber number required
  by WhatsApp; it is not a guessed sample number.
- The initial message remains Spanish and is safely encoded for the outbound link.

## Relationships

- A Consultorio presents two Profesionales.
- A Profesional may have one associated Acción de cita.
- An Acción de cita opens an external WhatsApp conversation and does not persist visitor data.
