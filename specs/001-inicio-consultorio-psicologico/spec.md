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
3. **Given** un visitante selecciona el enlace Inicio desde otra sección, **When** la página
   vuelve al comienzo, **Then** el encabezado y el contenido principal aparecen completos, sin
   quedar recortados por el encabezado fijo.
4. **Given** un visitante llega a la sección de profesionales, **When** todavía no abre ningún
   perfil, **Then** encuentra resúmenes compactos para Samantha y Pablo con su retrato, nombre,
   todos sus servicios y acción para agendar.
5. **Given** un visitante pulsa Profesionales en una pantalla móvil, **When** llega a la sección,
   **Then** el grupo con ambos perfiles queda alineado debajo del encabezado fijo, sin dirigirlo a
   una sola tarjeta.

---

### User Story 2 - Conocer las especialidades disponibles (Priority: P1)

Una persona interesada consulta las especialidades de cada profesional mediante perfiles
separados. Los servicios confirmados también aparecen en el perfil al que pertenecen. La
información que todavía no esté definida aparece como placeholder y no como dato confirmado.

**Why this priority**: Permite que la persona visitante identifique qué profesional podría
atender su necesidad.

**Independent Test**: Revisar los dos perfiles y confirmar que cada uno tiene un bloque
distinguible para sus especialidades.

**Acceptance Scenarios**:

1. **Given** una especialidad está definida, **When** el visitante revisa el perfil,
   **Then** puede asociarla al profesional correspondiente.
2. **Given** una especialidad todavía no está definida, **When** el visitante revisa el perfil,
   **Then** ve un placeholder claramente pendiente y no una especialidad inventada.
3. **Given** los servicios están confirmados para un profesional, **When** el visitante revisa
   los perfiles sin abrir los detalles, **Then** ve todos los servicios únicamente asociados con
   ese profesional.

---

### User Story 3 - Solicitar una cita por WhatsApp (Priority: P1)

Una persona interesada selecciona una acción para solicitar una cita y continúa la conversación
por WhatsApp. Antes de continuar, elige una fecha y uno de los horarios habituales del profesional
en un calendario basado en su programación semanal. La disponibilidad final se confirma por
WhatsApp; la página no confirma reservas.

**Why this priority**: Solicitar una cita es la acción principal que la página debe facilitar.

**Independent Test**: Abrir el calendario de cada profesional, verificar que sólo habilita días
incluidos en su horario, omite los días de descanso obligatorio nacionales y muestra sus turnos u
horas registradas. Seleccionar una fecha y un horario, y verificar que el mensaje de WhatsApp
incluye ambas selecciones en español.

**Acceptance Scenarios**:

1. **Given** un número y horarios están configurados, **When** el visitante selecciona Agendar,
   **Then** se abre un calendario que habilita fechas futuras desde el día siguiente y sólo los
   días correspondientes a esos horarios.
2. **Given** un visitante selecciona una fecha disponible, **When** consulta sus opciones,
   **Then** ve únicamente los turnos e intervalos configurados; las opciones de cita se muestran
   como rangos de una hora consecutivos, con inicios espaciados cada 60 minutos. No inventa horas
   para turnos que sólo indiquen mañana o tarde.
3. **Given** el visitante selecciona una fecha y un horario, **When** continúa por WhatsApp,
   **Then** se abre la conversación del profesional con la fecha y el horario incluidos en el
   mensaje en español y se indica que la disponibilidad final debe confirmarse.
4. **Given** no hay un número configurado, **When** el visitante ve la acción,
   **Then** no se expone un número inventado ni se abre un destino inválido.
5. **Given** se abre WhatsApp desde la página, **When** la persona continúa fuera del sitio,
   **Then** la página permanece disponible al volver.
6. **Given** un perfil tiene un número de WhatsApp configurado, **When** la persona revisa su
   tarjeta profesional, **Then** encuentra una acción de agendamiento asociada a ese profesional.
7. **Given** una fecha futura coincide con un día de descanso obligatorio nacional, **When** el
   visitante consulta el calendario, **Then** esa fecha aparece deshabilitada y su etiqueta
   accesible explica el motivo.

---

### User Story 4 - Consultar los datos de atención de cada profesional (Priority: P2)

Una persona interesada revisa los horarios, servicios, costos, requisitos, ubicación y condiciones
de atención del profesional correspondiente. Cada profesional conserva su propia información y
los datos aún no confirmados se mantienen pendientes.

**Why this priority**: La información práctica ayuda a las personas a decidir si pueden y desean
solicitar una cita, sin atribuir condiciones de un profesional al otro.

**Independent Test**: Revisar ambas tarjetas y confirmar que cada una muestra únicamente sus datos
de atención proporcionados. Confirmar que todos los servicios son visibles de inmediato y que
Horarios y Requisitos para agendar destacan dentro de los detalles; que Tanatología aparece primero
para Pablo; que ambos profesionales ofrecen sesiones de 50 minutos con inicios cada 60 minutos;
y que el horario del viernes de Pablo permite atención presencial o en línea.

**Acceptance Scenarios**:

1. **Given** los datos de atención de un profesional están confirmados, **When** el visitante
   revisa su tarjeta y abre los detalles, **Then** encuentra horario, costo, duración, métodos de
   pago, requisitos, ubicación y condiciones correspondientes, mientras todos sus servicios siguen
   visibles en el resumen.
2. **Given** esos datos pertenecen solo a un profesional, **When** el visitante revisa al otro,
   **Then** no los ve atribuidos a esa persona y solo encuentra los datos confirmados o pendientes
   de ese segundo perfil.
3. **Given** hay enlaces confirmados a ubicación, términos o redes sociales, **When** el visitante
   los selecciona, **Then** cada enlace abre el recurso correspondiente en una pestaña nueva.
4. **Given** la persona revisa los datos de Pablo, **When** busca qué servicios ofrece, cuándo
   atiende o qué necesita para agendar, **Then** esos tres bloques destacan visualmente sobre los
   datos complementarios.
5. **Given** la persona visita la página de inicio, **When** consulta la presentación principal,
   **Then** encuentra una sola vez los perfiles compartidos de Facebook e Instagram con sus
   respectivos íconos, mientras cada tarjeta conserva su Facebook personal y WhatsApp.
6. **Given** se proporcionaron retratos para ambos profesionales, **When** la persona revisa sus
   tarjetas, **Then** cada retrato aparece en el perfil de su profesional.
7. **Given** se proporcionaron datos de atención para Samantha, **When** la persona revisa su
   tarjeta, **Then** encuentra sus servicios, turnos, costo, pagos y facturación, requisitos,
   ubicación, condiciones y redes correspondientes; atiende lunes, jueves y viernes con sesiones
   de 50 minutos que inician cada 60 minutos desde las 3:00 p. m. hasta las 8:00 p. m. (la última
   termina a las 8:50 p. m.), y sábados por la mañana sin horas exactas publicadas; no atiende
   martes ni miércoles.
8. **Given** Pablo ofrece servicio de facturación, **When** la persona consulta sus datos de pago,
   **Then** también encuentra que el servicio de facturación está disponible.

---

### Edge Cases

- La fotografía de uno o ambos profesionales todavía no está disponible.
- La descripción o las especialidades de un profesional aún son placeholders.
- El destino de WhatsApp no ha sido configurado.
- La persona abre la página en una pantalla estrecha o navega con teclado o lector de pantalla.
- Una fecha programada coincide con un día de descanso obligatorio en México.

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
- **FR-014**: La página MUST mostrar los servicios y datos de atención confirmados únicamente en
  el perfil del profesional al que pertenecen.
- **FR-015**: Los datos de horarios, costos, requisitos, ubicación, políticas y enlaces MUST
  permanecer configurables e independientes por profesional; los datos ausentes MUST mostrarse
  como pendientes y no heredarse de otro perfil.
- **FR-016**: Los enlaces externos de ubicación, términos y redes sociales MUST abrir el recurso
  confirmado correspondiente sin reemplazar la página del consultorio.
- **FR-017**: En las tarjetas profesionales, los bloques de servicios, horarios y requisitos para
  agendar MUST tener mayor prominencia visual que los datos complementarios. Todos los servicios
  confirmados MUST estar visibles en el resumen sin abrir los detalles.
- **FR-018**: La descripción de Pablo MUST resumir sus servicios confirmados y el propósito de
  bienestar expresado en sus perfiles públicos, sin atribuirle credenciales o especialidades no
  proporcionadas.
- **FR-019**: La presentación principal MUST mostrar una sola vez los enlaces oficiales
  compartidos de Facebook e Instagram de Ok Servicios Psicológicos, cada uno con su ícono, fuera
  de las tarjetas profesionales.
- **FR-020**: Cada tarjeta MUST mostrar el retrato proporcionado para su profesional.
- **FR-021**: La disponibilidad del servicio de facturación MUST mostrarse junto a los métodos de
  pago del profesional correspondiente cuando esté confirmada.
- **FR-022**: Cada resumen MUST conservar la acción de WhatsApp y el enlace de Facebook personal
  del profesional. Los enlaces compartidos del consultorio MUST permanecer en la presentación
  principal y no reemplazar los enlaces personales.
- **FR-023**: Las tarjetas profesionales MUST mostrar de forma predeterminada el retrato, nombre,
  todos los servicios confirmados y la acción de WhatsApp; MUST permitir consultar el resto de la
  información en un control desplegable accesible por teclado.
- **FR-024**: Las tarjetas profesionales MUST presentarse lado a lado en pantallas amplias y
  apilarse en pantallas estrechas para reducir el desplazamiento sin ocultar la identidad de cada
  profesional.
- **FR-025**: La página MUST presentar las acciones de WhatsApp dentro de las tarjetas de cada
  profesional y MUST omitir una sección de Contacto independiente.
- **FR-026**: Al seleccionar Agendar, la página MUST mostrar un calendario accesible con fechas
  futuras desde el día siguiente, habilitadas únicamente para los días de atención semanales
  configurados del profesional.
- **FR-027**: Para una fecha seleccionada, el calendario MUST mostrar solamente los horarios o
  turnos configurados para ese día y ofrecer cada intervalo de cita configurado por separado;
  MUST NOT inventar horas exactas cuando sólo hay un turno matutino o vespertino. Para Samantha,
  MUST mostrar cada opción como un rango de una hora. Samantha tendrá rangos consecutivos desde
  3:00 p. m. a 4:00 p. m. hasta 8:00 p. m. a 9:00 p. m. los lunes, jueves y viernes; el turno
  matutino del sábado permanece sin horas exactas hasta que se proporcionen. Pablo tendrá rangos
  consecutivos desde 4:30 p. m. a 5:30 p. m. hasta 7:30 p. m. a 8:30 p. m. los martes, miércoles
  y viernes. La duración de cada sesión se informa por separado como 50 minutos.
- **FR-028**: Al seleccionar una fecha y un horario, la página MUST incluir ambas selecciones en
  el mensaje de WhatsApp del profesional y MUST indicar que la disponibilidad final se confirma
  por WhatsApp, sin presentar la solicitud como una reserva confirmada.
- **FR-029**: El calendario MUST excluir las fechas nacionales de descanso obligatorio del
  artículo 74 de la Ley Federal del Trabajo, incluidas las fechas móviles de lunes y el 1 de
  octubre cada seis años cuando corresponda.
- **FR-030**: El enlace de navegación Profesionales MUST llevar al grupo de perfiles y alinearlo
  debajo del encabezado fijo; en móvil, el destino MUST contener ambos perfiles y no una tarjeta
  individual.

### Key Entities *(include if feature involves data)*

- **Consultorio**: Presentación del servicio psicológico.
- **Profesional**: Nombre, rol, descripción, especialidades, servicios y fotografía; los campos
  pendientes permanecen marcados individualmente.
- **Datos de atención**: Horarios, duración, costo, métodos de pago, requisitos, ubicación,
  condiciones y enlaces externos asociados a un profesional.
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
- **SC-007**: El 100 % de los servicios, horarios, costos, requisitos y condiciones visibles se
  asocia al profesional correcto; los datos confirmados para uno nunca se presentan como datos
  del otro.

## Assumptions

- Los nombres y títulos proporcionados son definitivos: Psic. Samantha Uribe y Psic. Pablo Acosta.
- Los datos de servicios y atención de ambos profesionales se mantienen independientes y solo se
  muestran en el perfil al que corresponden.
- Las biografías, especialidades y fotografías que no se hayan proporcionado seguirán como
  placeholders.
- Los números de WhatsApp proporcionados se configurarán con el código de país de México para
  formar enlaces válidos.
- El mensaje inicial de WhatsApp será editable y estará en español.
- La primera versión no incluye reservas directas, pagos, inicio de sesión ni gestión de agenda.
