# Guía de validación: Inicio del consultorio psicológico

## Requisitos previos

- Ejecutar los comandos desde `okWebPage/`.
- Tener instaladas las dependencias ya declaradas por el proyecto.
- Los números de WhatsApp proporcionados están configurados para ambos profesionales.

## Ejecución local

```powershell
Set-Location C:\Users\robin\Desktop\Software\Repos\okSpeckUmbrella\okWebPage
npm run dev
```

Abrir la dirección local indicada por Next.js.

## Escenarios manuales

1. Confirmar que la presentación y los dos nombres profesionales aparecen claramente y en español.
2. Confirmar que ambos resúmenes de perfil muestran retrato, nombre, todos sus servicios y acción
   para agendar sin abrir los detalles; en escritorio aparecen lado a lado y en móvil apilados.
   Abrir cada control de detalles con ratón y teclado para confirmar que muestra la información de
   atención sin duplicar la lista visible de servicios.
3. Confirmar que la tarjeta de Psic. Pablo Acosta muestra una descripción coherente con sus
   servicios, Tanatología aparece primero y psicoterapia en línea al final de la lista; confirmar
   que Horarios y Requisitos para agendar destacan visualmente dentro de los detalles y que su
   retrato aparece en su perfil.
4. Confirmar que el horario del viernes de Pablo se indica como presencial o en línea, no
   exclusivamente en línea.
5. Confirmar que la tarjeta de Pablo muestra duración, costo, métodos de pago y servicio de
   facturación, ubicación, condiciones y enlaces externos.
6. Confirmar que la tarjeta de Psic. Samantha Uribe muestra su retrato, servicios, turnos, costo,
   pagos, facturación, requisito para menores, la dirección Emilio Rabasa 72, Lomas Verdes, 28017,
   Colima, Centro, su mapa, políticas y redes; no aparece la sección de formación cursada.
7. Confirmar que la información de ambos profesionales no se mezcla, que Samantha atiende lunes,
   jueves y viernes con citas de 50 minutos que inician cada 60 minutos de 3:00 p. m. a 8:00 p. m.
   (la última termina a las 8:50 p. m.), y sábados por la mañana sin horas exactas publicadas; no
   atiende martes ni miércoles.
8. Confirmar que cada tarjeta conserva el WhatsApp y su Facebook personal: Samantha
   (`facebook.com/PsicologaSamanthaUribe`) y Pablo (`facebook.com/PabloAcostaPsicoterapeuta`).
   En la presentación principal, confirmar que los perfiles compartidos de Facebook
   (`facebook.com/profile.php?id=100093058671951`) e Instagram
   (`instagram.com/ok_servicios.psicologicos`) aparecen una sola vez y cada uno muestra su ícono.
9. En ambas tarjetas, seleccionar Agendar y confirmar que el calendario sólo habilita fechas
   futuras desde el día siguiente y en días incluidos en el horario del profesional. Para
   Samantha, comprobar lunes, jueves y viernes; el modal muestra seis rangos de una hora desde
   3:00–4:00 p. m. hasta 8:00–9:00 p. m. El sábado sólo muestra el turno matutino. Para Pablo,
   comprobar martes, miércoles y viernes; el modal muestra cuatro rangos de una hora desde
   4:30–5:30 p. m. hasta 7:30–8:30 p. m. La duración de 50 minutos aparece por separado en los
   detalles. Las opciones del viernes conservan atención presencial o en línea.
   indiquen atención presencial o en línea.
   Seleccionar fecha y horario y confirmar que WhatsApp abre `wa.me/523122724984` para Samantha o
   `wa.me/523122725014` para Pablo, con ambos datos en el mensaje. La página debe indicar que la
   disponibilidad final se confirma por WhatsApp y no debe confirmar una reserva.
   Confirmar también que las fechas de descanso obligatorio de México se deshabilitan cuando
   coinciden con los días de atención y que su etiqueta accesible explica el motivo; verificar,
   por ejemplo, el 1 de enero y el primer lunes de febrero de 2027, además del 1 de octubre de
   2030 para el cambio sexenal. Confirmar que el 8 de febrero de 2027 sigue disponible para
   Samantha.
10. En una configuración de prueba sin número, confirmar que no aparece un enlace inválido ni se
   usa un número supuesto.
11. Confirmar que no hay una sección Contacto independiente y que las acciones para agendar están
   en las tarjetas de cada profesional. Desde el final de la página, seleccionar Inicio y
   confirmar que vuelve al comienzo con la presentación completa, sin quedar recortada por el
   encabezado fijo.
12. Cambiar entre vista móvil y de escritorio; confirmar que ningún perfil, acción o texto queda
   oculto o desbordado. En móvil, pulsar Profesionales y confirmar que el grupo de perfiles queda
   alineado bajo el encabezado fijo y que el destino contiene ambas tarjetas.
13. Recorrer la página con teclado y confirmar orden lógico, foco visible y etiquetas comprensibles;
    abrir un calendario y comprobar que Escape, el botón Cerrar y un clic en el fondo lo cierran.
14. Revisar metadatos, texto alternativo y contenido dinámico para confirmar que el texto dirigido
   a usuarios está en español.

## Comprobaciones automatizadas

```powershell
Set-Location C:\Users\robin\Desktop\Software\Repos\okSpeckUmbrella\okWebPage
npm run lint
npm run build
```

Ambos comandos deben finalizar correctamente. No se requiere configurar backend ni base de datos.

## Criterios de éxito medidos con participantes

Para comprobar SC-001, SC-002 y SC-005, mostrar la página a un grupo de participantes sin
explicaciones previas y preguntarles qué profesionales atienden, qué especialidades corresponden a
cada uno y cómo solicitar una cita. Registrar porcentajes de identificación y finalización según
los umbrales de la especificación.
