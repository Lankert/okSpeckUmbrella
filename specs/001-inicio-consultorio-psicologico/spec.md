# Feature Specification: Inicio del consultorio psicológico

**Feature Branch**: `001-inicio-consultorio-psicologico`

**Created**: 2026-12-26

**Status**: Draft

**Input**: User description: "Make a home page for a psicology consultory for 2 psic (Psic. Samantha Uribe & Psic. Pablo Acosta), this will be presented to the user for the pourpose of telling the their speciality and adding a link to open a whatsapp chat to schedule an appointment, use placeholders as of now"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Conocer el consultorio y sus profesionales (Priority: P1)

Una persona visita la página de inicio e identifica el consultorio y a sus dos profesionales:
la Psic. Samantha Uribe y el Psic. Pablo Acosta.

**Why this priority**: Presentar el consultorio y a sus profesionales es el propósito principal
de la página.

**Independent Test**: Revisar la página de inicio y confirmar que presenta al consultorio y
visiblemente a ambos profesionales.

**Acceptance Scenarios**:

1. **Given** un visitante abre la página, **When** consulta el contenido principal,
   **Then** encuentra una presentación del consultorio en español.
2. **Given** un visitante revisa la sección de profesionales, **When** consulta los perfiles,
   **Then** identifica a la Psic. Samantha Uribe y al Psic. Pablo Acosta.

---

### User Story 2 - Conocer las especialidades disponibles (Priority: P1)

Una persona interesada consulta las especialidades de cada profesional mediante perfiles
separados. La información que todavía no esté definida aparece como placeholder y no como dato
confirmado.

**Why this priority**: Permite que la persona visitante identifique qué profesional podría
atender su necesidad.

**Independent Test**: Revisar los dos perfiles y confirmar que cada uno tiene un bloque
distinguible para sus especialidades.

**Acceptance Scenarios**:

1. **Given** una especialidad está definida, **When** el visitante revisa el perfil,
   **Then** puede asociarla al profesional correspondiente.
2. **Given** una especialidad todavía no está definida, **When** el visitante revisa el perfil,
   **Then** ve un placeholder claramente pendiente y no una especialidad inventada.

---

### User Story 3 - Solicitar una cita por WhatsApp (Priority: P1)

Una persona interesada selecciona una acción para solicitar una cita y continúa la conversación
por WhatsApp. El destino y el mensaje son configurables.

**Why this priority**: Solicitar una cita es la acción principal que la página debe facilitar.

**Independent Test**: Seleccionar la acción de cita una vez configurado el destino y verificar
que abre una conversación de WhatsApp con el mensaje inicial en español.

**Acceptance Scenarios**:

1. **Given** hay un número de WhatsApp configurado, **When** el visitante selecciona la acción,
   **Then** se abre una conversación de WhatsApp con un mensaje inicial en español.
2. **Given** no hay un número configurado, **When** el visitante ve la acción,
   **Then** no se expone un número inventado ni se abre un destino inválido.
3. **Given** se abre WhatsApp desde la página, **When** la persona continúa fuera del sitio,
   **Then** la página permanece disponible al volver.

---

### Edge Cases

- La fotografía de uno o ambos profesionales todavía no está disponible.
- La descripción o las especialidades de un profesional aún son placeholders.
- El destino de WhatsApp no ha sido configurado.
- La persona abre la página en una pantalla estrecha o navega con teclado o lector de pantalla.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: La página MUST presentar en español el consultorio y su propósito.
- **FR-002**: La página MUST presentar a la Psic. Samantha Uribe en un perfil propio.
- **FR-003**: La página MUST presentar al Psic. Pablo Acosta en un perfil propio.
- **FR-004**: Cada perfil MUST ofrecer campos diferenciados para descripción y especialidades.
- **FR-005**: La información pendiente MUST mostrarse como placeholder y no como dato profesional
  confirmado.
- **FR-006**: Las fotografías y los textos placeholder MUST poder sustituirse por información
  definitiva sin cambiar el propósito de los perfiles.
- **FR-007**: La página MUST ofrecer una acción visible para solicitar una cita por WhatsApp.
- **FR-008**: El enlace de WhatsApp MUST usar un destino configurable y un mensaje inicial
  configurable en español.
- **FR-009**: Si el destino de WhatsApp no está configurado, la acción MUST evitar un enlace
  inválido o un número supuesto.
- **FR-010**: Todo texto presentado a usuarios MUST estar en español, excepto nombres propios
  y marcas de producto.
- **FR-011**: La información MUST seguir siendo legible y operable en dispositivos móviles y
  mediante tecnologías de asistencia.
- **FR-012**: La página MUST conservar la identidad visual basada en los colores negro, púrpura,
  turquesa y gris del logo proporcionado.
- **FR-013**: Las acciones para agendar MUST dejar claro a qué profesional corresponden cuando
  estén asociadas a un perfil.

### Key Entities *(include if feature involves data)*

- **Consultorio**: Presentación del servicio psicológico.
- **Profesional**: Nombre, descripción, especialidades y fotografía, con placeholders hasta
  disponer de información definitiva.
- **Acción de cita**: Destino de WhatsApp, mensaje inicial y profesional asociado cuando aplique.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos el 95 % de participantes en una prueba de comprensión identifica los nombres
  de ambos profesionales tras consultar la página durante cinco minutos.
- **SC-002**: Al menos el 90 % de participantes encuentra la acción para solicitar una cita en su
  primer intento.
- **SC-003**: Con el destino configurado, la acción abre correctamente una conversación de
  WhatsApp en las vistas móviles y de escritorio soportadas.
- **SC-004**: El 100 % del texto de la página dirigido a usuarios está en español y no presenta
  placeholders como información confirmada.
- **SC-005**: Al menos el 90 % de participantes asocia correctamente cada especialidad con su
  profesional durante una prueba de comprensión.
- **SC-006**: La información principal se mantiene visible y operable en tamaños de pantalla
  móviles y de escritorio, sin pérdida de contenido al cambiar el tamaño de la ventana.

## Assumptions

- Los nombres y títulos proporcionados son definitivos: Psic. Samantha Uribe y Psic. Pablo Acosta.
- Las especialidades, biografías y fotografías usarán placeholders hasta que se proporcione el
  contenido definitivo.
- No se proporcionó un número de WhatsApp; no se inventará uno.
- El mensaje inicial de WhatsApp será editable y estará en español.
- La primera versión no incluye reservas directas, pagos, inicio de sesión ni gestión de agenda.
