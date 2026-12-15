# davidtor.es

[![Deploy Jekyll site to Pages](https://github.com/lomuko/dator/actions/workflows/jekyll.yml/badge.svg)](https://github.com/lomuko/dator/actions/workflows/jekyll.yml)

Código fuente de mi web personal y blog técnico ([davidtor.es](https://davidtor.es)), construida con **Jekyll** y el tema **Minimal Mistakes**, desplegada en **GitHub Pages**.

## Contenido

* **Perfil profesional (ES / EN):** experiencia, trayectoria y CV descargable.
* **Blog técnico:** artículos sobre energía solar, domótica con Home Assistant, programación e inteligencia artificial.
* **Serie Solar Home (`_home-lab/`):** documentación paso a paso de mi instalación solar de 5,28 kWp con baterías LiFePO₄ DIY y [panel de datos reales](/solar-data/).

## Pipeline QA y DevSecOps

Cada `push` o `pull_request` sobre `master` ejecuta el workflow [.github/workflows/jekyll.yml](.github/workflows/jekyll.yml) con los siguientes controles antes de desplegar:

* **1. Lint (`lint`):** validación de sintaxis Markdown (`markdownlint-cli2` con `.markdownlint.json`), YAML (`_config.yml`, `_data/`, `.github/`) y JSON (`assets/cv/`, `.markdownlint.json`).
* **2. Seguridad (`security`):** escaneo de secretos con **Gitleaks**, permisos de mínimo privilegio (`contents: read` global; `pages: write` e `id-token: write` solo en `deploy`) y actualizaciones automáticas con **Dependabot** (`.github/dependabot.yml`).
* **3. Compilación y QA de enlaces (`build`):** compilación de producción (`JEKYLL_ENV=production`) y comprobación de enlaces internos e imágenes en `_site/` con **Lychee** (`--offline`).
* **4. Despliegue (`deploy`):** publicación en GitHub Pages en `push` a `master`, ejecución manual (`workflow_dispatch`) o de forma programada cada lunes (`schedule`) para publicar posts con fecha futura.

## Desarrollo local

Requisitos: Ruby 3.4+ y Bundler.

```bash
bundle install
bundle exec jekyll serve --livereload
```

Para ejecutar la validación de Markdown en local:

```bash
npx markdownlint-cli2 "*.md" "_posts/**/*.md" "_pages/**/*.md" "_home-lab/**/*.md"
```
