# Valhalla — Auditoría de Software

## Descripción del proyecto

Valhalla es una landing page desarrollada para una startup de Medellín especializada en auditorías de calidad y seguridad de software para empresas latinoamericanas.

El objetivo del proyecto es presentar sus servicios, planes de precios, preguntas frecuentes y testimonios mediante una interfaz moderna, responsive y accesible.

## Información del desarrollador

- Nombre completo: [Tu nombre completo]
- Clan: [Tu clan]
- Cohorte: [Tu cohorte]
- Institución: Riwi

## Enlaces

- Repositorio: https://github.com/DxnielAZ/Valhalla-project
- Sitio web: https://github.com/DxnielAZ?tab=repositories

## Tecnologías utilizadas

- HTML5 semántico.
- CSS3 Vanilla.
- CSS Flexbox.
- CSS Grid.
- Tailwind CSS 3.4.17 mediante CDN.
- Google Fonts (Inter).
- Git y GitHub.
- GitHub Pages.

## Decisiones técnicas

### 1. HTML semántico y accesibilidad

Utilicé etiquetas semánticas como header, nav, main, section, article y footer para organizar el contenido y facilitar su interpretación por navegadores y tecnologías de asistencia.

También utilicé details y summary para implementar las preguntas frecuentes y la navegación móvil sin JavaScript adicional.

### 2. Diseño Mobile First

Desarrollé inicialmente los estilos para dispositivos móviles y posteriormente incorporé media queries de 768px y 1024px para adaptar la distribución a pantallas más grandes.

Utilicé Flexbox para la alineación de componentes y CSS Grid para organizar las secciones que requieren múltiples columnas.

### 3. Sistema de diseño reutilizable

Utilicé variables CSS mediante :root para centralizar los colores, tipografía, espaciados y bordes del proyecto.

Esta decisión facilita el mantenimiento del código y permite conservar una identidad visual consistente en todas las secciones.

## Plus A — Tailwind CSS

Implementé una sección de precios utilizando exclusivamente clases de Tailwind CSS.

La sección incluye tres planes:

| Plan | Precio mensual por repositorio |
|------|--------------------------------|
| Básico | 40 USD |
| Pro | 70 USD |
| Empresa | 110 USD |

Elegí Tailwind CSS por su sistema de clases utilitarias, sus variantes responsive y la facilidad para implementar estados interactivos.

Desactivé Preflight para evitar conflictos con los estilos existentes y personalicé theme.extend para reutilizar los colores, la tipografía y los bordes de Valhalla.

## Capturas de pantalla

### Versión móvil — 320 y 375px

![alt text](<Assets/Img/Screenshot From 2026-12-09 09-05-40.png>)

![alt text](image.png)


### Versión escritorio — 1440px

![alt text](<Assets/Img/Screenshot From 2026-12-09 08-58-29.png>)

### Validación W3C

![alt text](<Assets/Img/Pasted image.png>)

## Evaluación de rendimiento

Durante el desarrollo realicé una auditoría preliminar con Lighthouse antes de incorporar Tailwind CSS.

| Categoría | Puntuación |
|-----------|------------|
| Performance | 92 |
| Accessibility | 100 |
| Best Practices | 96 |
| SEO | 100 |

## Flujo de trabajo con Git

Utilicé GitHub Flow para separar las etapas del desarrollo mediante ramas y Pull Requests.

- main
- feature/semantic-html
- feature/css-layout
- feature/pricing
- docs/documentation

## Dificultades y soluciones

### Adaptación responsive

Fue necesario ajustar la distribución de los componentes para diferentes tamaños de pantalla. Utilicé Flexbox, Grid y media queries para resolverlo.

### Integración de Tailwind CSS

Para evitar conflictos con CSS Vanilla, desactivé Preflight y extendí la configuración de Tailwind con los colores del proyecto.

### Interactividad sin JavaScript adicional

Implementé la navegación móvil y las preguntas frecuentes mediante details y summary. Para los testimonios utilicé CSS Scroll Snap y enlaces internos.

## Declaración del uso de inteligencia artificial

Durante el desarrollo utilicé ChatGPT como herramienta de asistencia técnica para:

- Planificar la estructura del proyecto.
- Revisar y asistir en fragmentos de HTML y CSS.
- Corregir errores de implementación.
- Orientar la integración de Tailwind CSS.
- Interpretar los resultados de Lighthouse.
- Organizar el flujo de trabajo con Git y GitHub.
- Elaborar y revisar la documentación.

La asistencia incluyó la generación de bloques completos de código, posteriormente incorporados y revisados durante el desarrollo.

El registro de prompts y las reflexiones sobre su utilización se encuentran en PROMPTS.md.

## Limitaciones

Los formularios utilizan validación nativa de HTML5, pero no almacenan información debido a que el proyecto no cuenta con backend.

---

Valhalla.
Proyecto desarrollado para Riwi.