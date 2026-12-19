# Web personal de Ignacio Monclús López

Sitio estático creado con **Jekyll** (basado en el tema [al-folio](https://github.com/alshedivat/al-folio)) y publicado en GitHub Pages:

🌐 **https://imonclus.github.io/al-folio-main/**

---

## Cómo editar y publicar cambios

El proceso habitual consta de 4 pasos:

1. **Edita o crea el archivo** que corresponda en tu carpeta del proyecto (ver guía rápida abajo).
2. **Previsualiza en local *(opcional)***: abre **Docker Desktop** y ejecuta `start_portfolio.bat`. En unos segundos se abrirá tu navegador en `http://localhost:8080/al-folio-main/` y podrás ver los cambios en tiempo real. Pulsa `Ctrl + C` en la consola para detener el servidor.
3. **Sube los cambios**: ejecuta `subir_cambios.bat`, escribe un mensaje breve describiendo lo que has cambiado y pulsa `Enter`. El script guarda todo (`git add` + `git commit`) y lo sube a GitHub (`git push`).
4. **Espera ~1 minuto**: GitHub Actions (`.github/workflows/deploy.yml`) compilará y publicará automáticamente la nueva versión en `https://imonclus.github.io/al-folio-main/`.

> **Edición rápida sin ordenador ni Docker:** para cambios pequeños de texto también puedes abrir el archivo directamente en GitHub, pulsar el icono de editar (lápiz) y guardar el *commit* en la rama `main`. La web se actualizará automáticamente en ~1 minuto.

---

## Qué archivo modificar según lo que quieras cambiar

| Qué quieres cambiar | Dónde editar | Notas rápidas |
| :--- | :--- | :--- |
| **Página de inicio** | `_pages/about.md` | Tu foto de perfil está en `assets/img/prof_pic.jpg`. |
| **Nuevo artículo en el blog** | `_posts/AAAA-MM-DD-titulo.md` | Copia uno existente y cambia fecha, `title` y `description`. |
| **Publicaciones** | `_bibliography/papers.bib` | Añade un bloque `@misc{...}`. Usa `selected = {true}` para mostrarlo también en Inicio y guarda su miniatura en `assets/img/publication_preview/`. |
| **Sección Trabajo / Cursos** | `_teachings/` | Crea o edita un `.md` con `layout: course`, `title`, `year`, `term`, etc. |
| **Recursos EDU** | `_recursos_tac/` | Cada `.md` es una categoría (con `title`, `id` y `order`). Se compilan solos en el buscador. |
| **PLE** | `_ple_ignacio/` | Igual que Recursos EDU (`title`, `id`, `order`). Las imágenes van en `assets/img/ple-ignacio/`. |
| **Otras webs** | `_pages/altres-webs.md` | Tabla en Markdown con enlaces externos. |
| **Menú superior** | `_pages/*.md` | Aparecen las páginas con `nav: true`, ordenadas por `nav_order`. Para un enlace externo basta añadir `redirect: https://...`. |
| **Redes sociales y CV** | `_data/socials.yml` | El archivo del CV está en `assets/pdf/example_pdf.pdf`. |
| **Ajustes generales** | `_config.yml` | Nombre, título del blog, descripción, tema oscuro, Google Analytics, etc. |

### Ejemplo mínimo de un artículo nuevo en `_posts/`

Guárdalo como `_posts/2026-09-15-mi-articulo.md`:

```markdown
---
layout: post
title: Título del artículo
date: 2026-09-15 09:00:00+0200
description: Breve resumen que aparece en el listado del blog
---

Texto del artículo en **Markdown**.
```

---

## Estructura del proyecto

- `_pages/` — Páginas principales y elementos del menú superior.
- `_posts/` — Artículos del blog.
- `_bibliography/papers.bib` — Publicaciones en formato BibTeX.
- `_teachings/` — Cursos de la sección *Trabajo*.
- `_recursos_tac/` y `_ple_ignacio/` — Fichas en Markdown que alimentan los buscadores de *Recursos EDU* y *PLE* (`assets/json/*.json`).
- `_data/socials.yml` — Enlaces sociales y CV.
- `assets/` — Imágenes, PDF del CV, estilos y scripts.
- `_layouts/`, `_includes/`, `_sass/`, `_scripts/`, `_plugins/` — Plantilla y diseño de Jekyll.
- `.github/workflows/deploy.yml` — Publicación automática en GitHub Pages.
