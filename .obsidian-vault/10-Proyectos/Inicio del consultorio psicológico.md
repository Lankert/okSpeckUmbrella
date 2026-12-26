---
tipo: proyecto
estado: activo
repositorio: okSpeckUmbrella
etiquetas:
  - web
  - okWebPage
---

# Página de inicio del consultorio psicológico

Panel de navegación en Obsidian para la especificación de la página web de la Psic. Samantha
Uribe y el Psic. Pablo Acosta.

> [!info] Fuente oficial
> Los documentos de requisitos, planificación y diseño se mantienen en `specs/` del Umbrella.
> Esta nota solo los enlaza; no los duplica. Para editar esos artefactos, trabaja en sus archivos
> originales y utiliza las skills de Spec Kit enlazadas en [[../30-Recursos/Skills del proyecto]].

## Especificación y diseño

- [Especificación](../../specs/001-inicio-consultorio-psicologico/spec.md) — alcance, requisitos,
  escenarios y criterios de éxito.
- [Plan de implementación](../../specs/001-inicio-consultorio-psicologico/plan.md) — arquitectura
  prevista, límites y validación.
- [Tareas de implementación](../../specs/001-inicio-consultorio-psicologico/tasks.md) — pasos de
  ejecución, dependencias y validaciones.
- [Investigación](../../specs/001-inicio-consultorio-psicologico/research.md) — decisiones y
  alternativas evaluadas.
- [Modelo de datos](../../specs/001-inicio-consultorio-psicologico/data-model.md) — entidades y
  reglas de validación.
- [Contrato de interfaz](../../specs/001-inicio-consultorio-psicologico/contracts/home-page-ui.md) —
  regiones, perfiles, citas y accesibilidad.
- [Guía de validación](../../specs/001-inicio-consultorio-psicologico/quickstart.md) — escenarios
  manuales y comprobaciones automatizadas.
- [Checklist de requisitos](../../specs/001-inicio-consultorio-psicologico/checklists/requirements.md)
  — revisión de calidad de la especificación.

## Estado de implementación

La página se implementa en el repositorio independiente `okWebPage/`; el código fuente no se
duplica en este vault.

- **Marca:** el PNG se reutiliza en el encabezado, el hero y el favicon.
- **Navegación:** encabezado sticky, enlaces ligeros y destinos con margen para no quedar ocultos
  al navegar.
- **Hero:** espaciado y tipografía más compactos en pantallas grandes, con diseño adaptable.
- **Acciones:** botones de hero y citas de 298 × 50 px en escritorio; se adaptan al espacio
  disponible en móvil.
- **Psic. Pablo Acosta:** servicios, horarios, duración, costo, pagos, requisitos, ubicación,
  condiciones, enlaces y retrato aparecen únicamente en su tarjeta.
- **Psic. Samantha Uribe:** retrato, servicios, turnos, costo, pagos, facturación, requisitos,
  ubicación, condiciones y redes aparecen únicamente en su tarjeta.
- **Contacto:** cada tarjeta reúne WhatsApp y los enlaces sociales confirmados; cada número está
  asociado a su profesional.
- **Contenido pendiente:** las especialidades de Samantha siguen pendientes de confirmación.

### Archivos de implementación

- [Página principal](../../okWebPage/app/page.tsx)
- [Estilos y diseño adaptable](../../okWebPage/app/globals.css)
- [Metadatos y favicon](../../okWebPage/app/layout.tsx)
- [Contenido del consultorio](../../okWebPage/app/data/clinic-content.ts)

**Validación más reciente:** `npm run lint` y `npm run build` completados correctamente en
`okWebPage/`.

## Flujo de trabajo

Los cambios de requisitos y diseño se realizan en los enlaces anteriores mediante el flujo de
Spec Kit. La implementación de la página pertenece al repositorio `okWebPage`; este panel no copia
ni reemplaza su código fuente.
