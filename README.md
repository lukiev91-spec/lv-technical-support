# LEVULA TI | Lucas Vargas - Soporte técnico informático

Portafolio personal de Lucas Vargas, técnico de soporte IT. Proyecto realizado para el curso de Frontend Developer de Coderhouse.

## Sitio publicado

- Vercel: https://lv-technical-support.vercel.app
- GitHub Pages: https://lukiev91-spec.github.io/lv-technical-support/

## Páginas

- **Inicio:** presentación, servicios y galería (carousel).
- **Sobre mí:** experiencia y habilidades (acordeón).
- **Soporte:** soporte remoto y presencial.
- **Hardware:** diagnóstico e instalación de periféricos.
- **Administración:** usuarios, permisos, software y backups.

## Tecnologías

- HTML5 semántico con SEO on-page (title, meta description y keywords únicos por página) y alt descriptivos
- CSS3: Flexbox, CSS Grid con `grid-template-areas` y media queries (mobile-first)
- SCSS con arquitectura en partials (`utilities/`, `base/`, `layout/`, `components/`) y `main.scss` como punto de entrada: variables, mixins, `@extend` y operadores
- Bootstrap 5.3 (vía CDN): navbar responsiva, carousel y acordeón
- AOS (Animate On Scroll) para animaciones al hacer scroll
- Google Fonts (Rajdhani)

## Estructura

```
index.html
pages/
assets/              (imágenes y logo)
styles/
  style.css          (CSS compilado, no se edita a mano)
scss/
  main.scss          (único punto de entrada)
  utilities/         _variables, _mixins, _placeholders
  base/              _reset, _base, _tipografia
  layout/            _header, _nav, _contenido, _grid, _footer
  components/        _figura, _servicios, _galeria, _acordeon
```

## Compilar el SCSS

```
npx sass scss/main.scss styles/style.css --no-source-map
```
