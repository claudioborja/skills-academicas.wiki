# Documentación

El README principal explica cómo instalar, ejecutar y distribuir la colección. La guía del orquestador describe el orden de intervención cuando participan varias especialidades. El catálogo reúne las fichas generadas desde cada `SKILL.md`. [README principal](https://github.com/claudioborja/skills-academicas/blob/main/README.md), [guía del orquestador](https://github.com/claudioborja/skills-academicas/wiki/Orquestador) y [catálogo agrupado](https://github.com/claudioborja/skills-academicas/wiki/Catalogo).

## Rutas rápidas

| Necesidad | Punto de entrada |
| --- | --- |
| Proyecto integral o alcance incierto | [`editor-en-jefe`](https://github.com/claudioborja/skills-academicas/wiki/editor-en-jefe) |
| Tesis que seguirá siendo tesis | [`constructor-tesis-academica`](https://github.com/claudioborja/skills-academicas/wiki/constructor-tesis-academica) |
| Transformar tesis en libro | [`convertidor-tesis-a-libro`](https://github.com/claudioborja/skills-academicas/wiki/convertidor-tesis-a-libro) |
| Controlar admisibilidad, front matter o prepublicación de un libro | [`gestor-control-editorial-libros`](https://github.com/claudioborja/skills-academicas/wiki/gestor-control-editorial-libros) |
| Artículo científico | [`redaccion-articulo-cientifico-imryd`](https://github.com/claudioborja/skills-academicas/wiki/redaccion-articulo-cientifico-imryd) |
| Revisión Kitchenham | [`revision-sistematica-kitchenham`](https://github.com/claudioborja/skills-academicas/wiki/revision-sistematica-kitchenham) |
| Reporte PRISMA | [`revision-sistematica-prisma`](https://github.com/claudioborja/skills-academicas/wiki/revision-sistematica-prisma) |
| Verificar resultados antes de publicarlos | [`verificador-resultados-investigacion`](https://github.com/claudioborja/skills-academicas/wiki/verificador-resultados-investigacion) |
| Redactar o reescribir prosa académica | [`gestor-redaccion-latinoamerica`](https://github.com/claudioborja/skills-academicas/wiki/gestor-redaccion-latinoamerica) |
| Pulir la voz o la fluidez de un borrador | [`humanizador`](https://github.com/claudioborja/skills-academicas/wiki/humanizador) |
| Diseñar y entregar un libro Word editable | [`disenador-maquetador-word`](https://github.com/claudioborja/skills-academicas/wiki/disenador-maquetador-word) → [`maquetacion-academica-preentrega`](https://github.com/claudioborja/skills-academicas/wiki/maquetacion-academica-preentrega) |

Si ya tienes un borrador, `$humanizador` puede revisar su ritmo y su voz sin modificar las citas, los datos ni el sentido. En un flujo de redacción, esa revisión se hace sobre la prosa redactada o reescrita. Las restricciones se eligen según el género del pasaje. [Restricciones generales y narrativas](https://github.com/claudioborja/skills-academicas/blob/main/humanizador/references/prohibiciones-de-escritura.md) y [restricciones de no ficción](https://github.com/claudioborja/skills-academicas/blob/main/humanizador/references/prohibiciones-de-no-ficcion.md).

## Guías transversales

- [Orquestador académico editorial](https://github.com/claudioborja/skills-academicas/wiki/Orquestador)
- [Catálogo de skills](https://github.com/claudioborja/skills-academicas/wiki/Catalogo)
- [Mapa de responsabilidades](https://github.com/claudioborja/skills-academicas/blob/main/editor-en-jefe/references/mapa-responsabilidades.md)
- [Portabilidad y validación](https://github.com/claudioborja/skills-academicas/blob/main/editor-en-jefe/references/portabilidad.md)
- [Producción editorial eficiente y criterios de entrega](https://github.com/claudioborja/skills-academicas/blob/main/editor-en-jefe/references/produccion-editorial-eficiente.md)
- [Revisión sistemática PRISMA](https://github.com/claudioborja/skills-academicas/blob/main/revision-sistematica-prisma/SKILL.md)
- [Fuentes oficiales PRISMA](https://github.com/claudioborja/skills-academicas/blob/main/revision-sistematica-prisma/references/fuentes-oficiales.md)
- [Diseño y maquetación profesional en Word](https://github.com/claudioborja/skills-academicas/blob/main/disenador-maquetador-word/SKILL.md)
- [Contribuciones, autoría y metadatos](https://github.com/claudioborja/skills-academicas/blob/main/gestor-contribuciones-autoria/SKILL.md)
- [Control editorial de libros](https://github.com/claudioborja/skills-academicas/blob/main/gestor-control-editorial-libros/SKILL.md)
- [Verificación de resultados e informes de intervención](https://github.com/claudioborja/skills-academicas/blob/main/verificador-resultados-investigacion/SKILL.md)
- [Organización proporcional del proyecto de libro](https://github.com/claudioborja/skills-academicas/blob/main/planificador-obra-academica/references/estructura-directorios-libro.md)
- [Instalación y distribución de la colección](https://github.com/claudioborja/skills-academicas/blob/main/README.md)

El catálogo reúne 36 skills. Cada ficha muestra la invocación, los límites, la relación con otras especialidades y los recursos disponibles. También reproduce los comandos documentados en el `SKILL.md`, que contiene las instrucciones normativas. El generador actualiza las fichas. El README principal y esta guía se editan a mano.

Kitchenham orienta el método de las revisiones sistemáticas en ingeniería de software. PRISMA orienta el reporte y exige declarar por separado el método utilizado.

CRediT describe las contribuciones. La política del destino establece los criterios de autoría y los esquemas técnicos determinan la exportación. En la verificación de resultados, las herramientas reproducen operaciones y comprueban la consistencia. El juicio metodológico, disciplinar e interpretativo corresponde a la revisión humana.

Los flujos de Word generan documentos nativos con Python y comprueban su OOXML. Para la inspección visual final, usa Microsoft Word u otro motor autorizado expresamente. El flujo prescinde de LibreOffice.

La reutilización de evidencia y la revisión integrada forman parte del proceso editorial. En esta colección se aplican sin una implementación RAG o SQLite. Cualquier ahorro de tokens requiere medición y la aceptación corresponde a la editorial.
