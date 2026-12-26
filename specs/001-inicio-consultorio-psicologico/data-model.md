# Data Model: Inicio del consultorio psicológico

This feature uses static presentation data only. It introduces no database, persistence, accounts,
or patient records.

## Consultorio

- **nombre**: Public name; placeholder until supplied.
- **presentación**: Short Spanish description of the service.
- **redes sociales compartidas**: Official Facebook and Instagram profiles displayed once with
  their icons in the main presentation, outside the individual professional cards.
- **profesionales**: Exactly the two profiles defined below.

## Profesional

- **identificador**: Stable internal identifier for the profile.
- **nombre público**: `Psic. Samantha Uribe` or `Psic. Pablo Acosta`.
- **rol**: Optional confirmed professional title.
- **biografía**: Optional Spanish text, visibly marked as pending until confirmed.
- **especialidades**: Zero or more confirmed specialty labels; pending values are not represented
  as established facts.
- **servicios**: Zero or more confirmed services offered by this professional. Services are kept
  distinct from specialties; all confirmed services appear in the profile summary.
- **retrato**: Optional image; when absent, use a neutral placeholder.
- **datos de atención**: Optional schedule, pricing, requirements, location, service policies, and
  external links associated only with this professional.
- **acción de cita**: Optional appointment action associated with this professional.

### Validation rules

- Both provided professional names are required and displayed distinctly.
- Placeholder copy is visibly identifiable and replaceable when details are not confirmed.
- No specialty, biography, credential, or photograph is fabricated.
- Confirmed services and appointment details are shown only on the associated professional's
  profile; missing data for another professional remains independently pending.
- Alternative text is Spanish and describes a meaningful portrait; decorative imagery has empty
  alternative text.

## Datos de atención

- **horarios**: Optional day labels, recurring weekdays, hours or shift labels, exact appointment
  time slots, and modality for this professional. Weekday indexes use JavaScript's convention:
  0 is Sunday and 6 is Saturday.
- **duración de consulta**: Optional appointment duration in minutes.
- **días de descanso obligatorio**: Mexican federal mandatory rest days are unavailable even when
  they coincide with a professional's configured weekday.
- **duración de consulta**: Optional duration in minutes.
- **costo**: Optional price as supplied for this professional.
- **métodos de pago**: Zero or more confirmed payment methods.
- **facturación disponible**: Optional indicator that invoicing is offered.
- **requisitos para agendar**: Zero or more confirmed requirements.
- **ubicación**: Optional map URL and, when supplied, address.
- **condiciones del servicio**: Optional cancellation and reminder policies.
- **términos y condiciones**: Optional external document URL.
- **redes sociales**: Zero or more external profiles with display labels and URLs.

### Validation rules

- These fields are optional and belong to one professional at a time; they are never copied to
  another profile as defaults.
- Future calendar dates, beginning the day after the current date, are derived only from
  configured recurring weekdays. When exact appointment time slots are supplied, the calendar
  offers each one separately; otherwise it displays the configured hour range or shift label
  without inferring exact hours from a shift.
- National mandatory rest dates from Article 74 of the [Federal Labor Law](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFT.pdf)
  are excluded: fixed dates, the first Monday of February, the third Monday of March, the third
  Monday of November, and October 1 every six years beginning in 2024. Religious, school, and
  local observances are not inferred. Election-day rest dates are not separately listed because
  neither professional currently offers Sunday appointments.
- Missing address or exact appointment hours are not inferred from a map link or a shift label.
- Personal Facebook links use the URLs supplied for the associated professional; the clinic-wide
  Facebook and Instagram links belong to Consultorio instead of being repeated on each profile.
- External links open safely in a new tab.

## Acción de cita

- **profesional**: Optional associated profile.
- **destino de WhatsApp**: Optional phone number supplied by the consultory.
- **mensaje inicial**: Editable Spanish appointment request message.
- **fecha y horario solicitados**: Temporary visitor selection added to the WhatsApp message;
  it is not stored by the page.
- **estado**: Pending when no real destination is configured; active only when a valid destination
  is supplied.

### Validation rules

- A missing phone number does not produce an active or malformed link.
- A configured destination contains only the intended country code and subscriber number required
  by WhatsApp; it is not a guessed sample number.
- The initial message remains Spanish and is safely encoded for the outbound link.
- Selecting a date and configured schedule time slot opens WhatsApp with that request; it does
  not confirm or persist an appointment.

## Relationships

- A Consultorio presents two Profesionales.
- A Consultorio may show shared social profiles separately from professional contact details.
- A Profesional may have one associated Acción de cita.
- An Acción de cita displays a calendar derived from its Profesional's schedule, then opens an
  external WhatsApp conversation with the selected date and schedule entry; the page does not
  persist visitor data or confirm availability.
