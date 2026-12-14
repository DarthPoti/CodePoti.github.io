# CodePoti

Web de CodePoti, by DarthPoti: plugins gratis para OBS (Censortron, Movetron, Qualitron, EfectotronFX, Alertatron, Clipatron, Sonatron) y diseño para streamers.

Sitio estático (HTML + CSS + JS, sin dependencias). Se publica con GitHub Pages en https://darthpoti.github.io

## Archivos
- `index.html`: toda la web (portada y página de plugins en `#plugins`)
- `avatar.webp`, `logo.webp`: imágenes de marca
- `img/`: imágenes de los proyectos y vídeo del Stinger
- `.nojekyll`: indica a GitHub Pages que sirva los archivos tal cual

Las descargas de los plugins apuntan siempre a GitHub Releases.

## SEO (V1.0, by DarthPoti)
- `robots.txt` y `sitemap.xml`: dejan entrar a los buscadores y les dicen qué páginas hay (español en `/`, inglés en `/?lang=en`).
- `og-image.jpg` (1200×630): imagen que sale al compartir el enlace en redes. `apple-touch-icon.png`: icono al guardar la web en el móvil.
- En `index.html`: título y descripción con palabras clave, etiquetas hreflang (es/en), Open Graph y Twitter, y datos estructurados (JSON-LD) de CodePoti, DarthPoti, Censortron, Movetron, Qualitron, EfectotronFX, Alertatron, Clipatron y Sonatron.
- `?lang=en` fuerza el inglés; el script pone el canonical y el título según el idioma. Los buscadores ven siempre el español en `/`.
- Al publicar un plugin nuevo: añadir su bloque `SoftwareApplication` al JSON-LD y actualizar `lastmod` en `sitemap.xml`.
