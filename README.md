# Web personal de Ignacio Monclús López

Sitio estático creado con **Jekyll** (basado en el tema [al-folio](https://github.com/alshedivat/al-folio)) y publicado en GitHub Pages:

🌐 **https://imonclus.github.io/al-folio-main/**

## Estructura del contenido

- `_pages/` — Páginas principales del sitio (`about.md`, `blog.md`, `publications.md`, `teaching.md`, `recursos-tac.md`, `ple-ignacio.md`, `altres-webs.md`, etc.).
- `_posts/` — Artículos del blog.
- `_bibliography/papers.bib` — Publicaciones en formato BibTeX.
- `_teachings/` — Cursos y materiales de la sección *Trabajo*.
- `_recursos_tac/` — Fichas de la sección *Recursos EDU* (compiladas en `assets/json/recursos-tac.json`).
- `_ple_ignacio/` — Secciones del *PLE* (compiladas en `assets/json/ple-ignacio.json`).
- `_data/` — Redes sociales (`socials.yml`) y citas de Google Scholar (`citations.yml`).
- `assets/` — Imágenes, CV en PDF, estilos y scripts.

## Uso diario (Windows)

- **Vista previa local**: ejecuta `start_portfolio.bat` (requiere Docker Desktop abierto). La web se abrirá en `http://localhost:8080/al-folio-main/`.
- **Publicar cambios**: ejecuta `subir_cambios.bat` para hacer `commit` y `push` a `main`. GitHub Actions compilará y publicará automáticamente el sitio mediante `.github/workflows/deploy.yml`.
