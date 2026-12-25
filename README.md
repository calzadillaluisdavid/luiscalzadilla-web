# Luis Calzadilla — Web Personal y Portafolio (`luiscalzadilla.com`)

Mi sitio web personal y portafolio técnico **Luis David Calzadilla Romero**, diseñado con estética **Bento Box en modo oscuro**, rendimiento ultraligero (sin frameworks pesados ni base de datos) y despliegue continuo automatizado hacia un VPS Linux.

---

## Características principales

* **Diseño Bento Box adaptable:** Cuadrícula modular construida con CSS3 Grid y variables CSS nativas, 100% responsive para escritorio, tablet y móvil.
* **Rendimiento y cero dependencias:** HTML5 semántico, CSS3 puro, tipografía nativa del sistema, favicon SVG en línea y menos de 20 líneas de JavaScript Vanilla (copiado rápido de correo y año dinámico).
* **SEO Técnico integrado:** Metadatos canónicos, Open Graph para redes sociales, datos estructurados **JSON-LD (`Schema.org / Person`)**, `robots.txt` y `sitemap.xml`.
* **Despliegue Continuo (CI/CD):** Sincronización automática con **GitHub Actions** y `rsync` sobre SSH hacia Nginx con compresión Gzip, caché de 30 días y HTTPS (Let's Encrypt).

---

## Estructura del proyecto

```text
luiscalzadilla-web/
├── .github/workflows/deploy.yml  # Despliegue automático al VPS en cada push a main
├── index.html                    # Estructura semántica, SEO y JSON-LD
├── styles.css                    # Variables CSS, diseño Bento Box y media queries
├── robots.txt                    # Directivas de rastreo para buscadores
└── sitemap.xml                   # Mapa del sitio para Google Search Console
```

## Autor

**Luis David Calzadilla Romero**\
Web en producción: <https://luiscalzadilla.com>