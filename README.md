# gabrielgorenroig.github.io

Sitio personal, hecho con Jekyll sobre el tema [al-folio](https://github.com/alshedivat/al-folio) y publicado con GitHub Pages.
Este archivo es la referencia de cómo está organizado el contenido y de cómo editarlo.
No se publica en el sitio (está en `exclude` en `_config.yml`).

## Dónde está cada cosa

| Contenido | Archivo(s) | Se muestra en |
|---|---|---|
| Texto de presentación, foto | `_pages/about.md` | landing (`/`) |
| Noticias | `_news/*.md` (+ posts con `news: true`) | landing (5 a la vista, el resto con scroll) y `/news/` |
| Charlas y posters | `_data/talks.yml` | landing, sección "Talks" |
| Publicaciones | `_bibliography/papers.bib` | `/publications/` |
| Blog | `_posts/*.md` (borradores en `_drafts/`) | `/blog/` |

La landing se arma en `_layouts/about.liquid`; la cantidad de noticias visibles se cambia con `announcements.limit` en `_pages/about.md`. Con `announcements.scrollable: true`, las más viejas quedan dentro de una caja con scroll (la altura la calcula un script en `_includes/news.liquid`); con `false`, solo se muestran esas.

## Noticias

Hay tres modalidades. Todas aparecen en la misma lista de noticias, ordenadas por fecha (`_includes/news.liquid`).

### 1. Noticia corta (inline)

Archivo en `_news/`, con `inline: true`. El texto completo aparece en la lista; no hay página propia enlazada.

```markdown
---
layout: post
date: 2025-06-21
inline: true
related_posts: false
---

Texto de la noticia, con [links](https://...) y _itálicas_.
```

### 2. Noticia larga con página en `/news/` (`inline: false`)

Archivo en `_news/`, con `inline: false`. En la lista aparece el primer párrafo seguido de "Read more →", que lleva a `/news/<nombre-del-archivo>/` con el texto completo.

```markdown
---
layout: post
title: Título que aparece en la página completa
date: 2025-10-07
inline: false
related_posts: false
---

Primer párrafo: esto es lo que se ve en la lista.

Resto: solo en la página completa.
```

Usarla para algo más largo que una noticia corta, pero que no tiene sentido como entrada del blog.

### 3. Blog post que además es noticia (`news: true`)

Archivo en `_posts/` (nombre `AAAA-MM-DD-titulo.md`) con `news: true`. Es un post normal del blog: aparece en `/blog/`, con su URL `/blog/AAAA/titulo/`, tags, archivo por año, RSS, etc. Además aparece en la lista de noticias con el primer párrafo y "Read more →" hacia el post.

```markdown
---
layout: post
title: Título del post
date: 2025-10-07
news: true
tags: [teaching]
---

Primer párrafo: esto es lo que se ve en la lista de noticias.

Resto del post...
```

Hay un post de ejemplo con todos los campos comentados en `_drafts/ejemplo-de-post.md`. Lo que está en `_drafts/` no se publica; para usarlo, copiarlo a `_posts/` con fecha en el nombre. Para ver los borradores en el preview: `bundle exec jekyll serve --drafts`.

### Diferencias entre las modalidades 2 y 3

Las dos usan la misma plantilla (`_layouts/post.liquid`) y en la lista de noticias se ven igual. Cambia dónde vive la página completa:

| | 2. `_news/` + `inline: false` | 3. `_posts/` + `news: true` |
|---|---|---|
| URL | `/news/<archivo>/` | `/blog/AAAA/<titulo>/` |
| Aparece en `/blog/` | no | sí |
| Año, tags y categorías enlazados | no | sí |
| Archivo por año/tag, RSS, related posts | no | sí |

### Detalles comunes

- **Extracto:** por defecto es el primer párrafo (hasta la primera línea en blanco). Para cortar en otro lugar, agregar `excerpt_separator: <!--more-->` al front matter y poner `<!--more-->` en el texto.
- **Título:** en la lista de noticias nunca se muestra; solo en la página completa. Si falta `title:`, Jekyll inventa uno a partir del nombre del archivo, así que en las modalidades 2 y 3 conviene ponerlo siempre.
- **Fecha:** el orden lo da el campo `date:`. Desde diciembre de 2026 la lista muestra solo mes y año (`'%b %Y'` en `_includes/news.liquid`; en la página completa de una noticia, `'%B %Y'` en `_layouts/post.liquid`). Los archivos de noticias anteriores conservan el día exacto en `date:`, así que para volver a mostrarlo alcanza con poner otra vez `'%b %d, %Y'` en esas dos plantillas. Las noticias cargadas desde el CV, que solo tiene el mes, llevan día 01 (o 02 para desempatar el orden dentro del mes).

## Charlas y posters

Una entrada por charla en `_data/talks.yml`, de la más reciente a la más vieja (se muestran en el orden del archivo):

```yaml
- date: Jul 2025            # texto libre, se muestra tal cual
  title: Arboreal Coreflections
  event: Topos Institute Seminar
  location: Berkeley, California, USA   # opcional
  poster: true              # opcional: agrega la etiqueta "POSTER"
  links:                    # opcional
    - label: recording
      url: https://www.youtube.com/watch?v=...
```

Los links pueden ser externos o rutas del sitio (por ejemplo `/assets/pdf/poster.pdf`).

## Publicaciones

Entradas BibTeX en `_bibliography/papers.bib`, procesadas por jekyll-scholar con la plantilla `_layouts/bib.liquid`. Campos propios del tema: `arxiv`, `selected`, `pdf`, `slides`, etc. (ver `filtered_bibtex_keywords` en `_config.yml`).

## Research interests

Se activan con `research_interests: true` en el front matter de `_pages/about.md`. Cada interés es un archivo Markdown en `_research_interests/` (colección sin páginas propias, ver `collections` en `_config.yml`); el include `_includes/research_interests.liquid` los muestra en el orden alfabético de los nombres de archivo (por eso llevan prefijo numérico: `0-`, `1-`, …) como bloques desplegables.

```markdown
---
title: Emergence   # título del bloque desplegable (el orden lo da el nombre del archivo)
---
Texto en Markdown...
```

- **Texto sin colapsar**: un archivo con `collapsible: false` (y sin `title`) se muestra como párrafo normal en la posición que le corresponda por su nombre. `0-intro.md` es la introducción de la sección; por su prefijo `0-` va antes de todos los bloques desplegables.
- **Matemática**: usar `$$...$$` también en línea (por ejemplo `$$\mathcal{C}^\text{op}$$`); con `$...$` simples kramdown puede interpretar `_` o `*` como énfasis.
- Agregar un interés nuevo = crear un archivo nuevo. Cambios en `_config.yml` requieren reiniciar el servidor.

## Preview local

```bash
bundle exec jekyll serve --livereload
```

El sitio queda en http://localhost:4000. Al guardar cambios en el contenido, la página se regenera y se recarga sola. Los cambios en `_config.yml` requieren reiniciar el servidor.

Si Ruby tiene variables de gems de otro entorno, puede hacer falta `unset GEM_HOME GEM_PATH BUNDLE_PATH` antes. `Gemfile.lock` está en `.gitignore`: en un worktree nuevo hay que copiarlo desde el checkout principal.

## Borradores y notas de redacción (rama local `drafts`)

La rama `drafts` es **local y nunca se pushea**. Sirve para posts y notas **nuevos** (borradores de blog, ideas, esquemas de noticias, versiones largas de textos) que no deben ser accesibles desde GitHub antes de publicarlos. El contenido que ya está en `main` se edita en `main`, no en `drafts`.

- Tiene configurado `branch.drafts.pushRemote = no_push`, así que `git push` desde ahí falla en lugar de publicar. Si hay que recrear la configuración:
  ```bash
  git config branch.drafts.pushRemote no_push
  ```
- Los borradores de posts van en `_drafts/` y las notas sueltas en `_notes/` (Jekyll ignora las carpetas con `_` que no son colecciones, así que no se publican aunque lleguen a `main`).
- **No mergear `drafts` a `main`**: eso subiría todos los borradores y el historial de cada uno.

### Carpeta separada para `drafts` (worktree)

`drafts` vive abierta en su propia carpeta, `../sitio-DRAFTS/` (al lado de este repo), para no cambiar de rama:

| Carpeta | Rama | Preview |
|---|---|---|
| `gabrielgorenroig.github.io/` | `main` | `localhost:4000` (`jekyll` en `.claude/launch.json`) |
| `sitio-DRAFTS/` | `drafts` | `localhost:4001`, con `--drafts` (`jekyll-drafts`) |

Para recrearla: `git worktree add "../sitio-DRAFTS" drafts` y copiar `Gemfile.lock` (está en `.gitignore`) desde el checkout principal. `git worktree list` muestra los worktrees; `git worktree remove ../sitio-DRAFTS` la elimina sin borrar la rama.

### Flujo

- **Escribir**: en `sitio-DRAFTS/` (rama `drafts`), con el preview del puerto 4001.
- **Publicar un post**, desde la carpeta principal (`main`):
  ```bash
  git checkout drafts -- _posts/AAAA-MM-DD-titulo.md
  git commit -m "Publish: titulo"
  git push
  ```
  (Si el borrador estaba en `_drafts/`, moverlo a `_posts/` con fecha en el nombre.) Sube una sola versión final, sin el historial de borradores.
- **Traer lo nuevo de `main` a `drafts`**: desde `sitio-DRAFTS/`, `git merge main`.
- La rama no tiene respaldo remoto: si se pierde el disco, se pierden los borradores.
