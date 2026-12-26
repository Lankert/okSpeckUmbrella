# Guía de validación: Inicio del consultorio psicológico

## Requisitos previos

- Ejecutar los comandos desde `okWebPage/`.
- Tener instaladas las dependencias ya declaradas por el proyecto.
- No se necesita un número de WhatsApp para validar el estado pendiente.

## Ejecución local

```powershell
Set-Location C:\Users\robin\Desktop\Software\Repos\okSpeckUmbrella\okWebPage
npm run dev
```

Abrir la dirección local indicada por Next.js.

## Escenarios manuales

1. Confirmar que la presentación y los dos nombres profesionales aparecen claramente y en español.
2. Confirmar que cada perfil tiene su propia sección de especialidades y que el contenido pendiente
   se identifica como placeholder.
3. Sin un número configurado, confirmar que la acción de cita no enlaza a un número supuesto ni
   a una URL inválida.
4. En una configuración de prueba con un destino real autorizado, confirmar que la acción abre
   WhatsApp con el mensaje español esperado y asociada al profesional correcto.
5. Cambiar entre vista móvil y de escritorio; confirmar que ningún perfil, acción o texto queda
   oculto o desbordado.
6. Recorrer la página con teclado y confirmar orden lógico, foco visible y etiquetas comprensibles.
7. Revisar metadatos, texto alternativo y contenido dinámico para confirmar que el texto dirigido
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
