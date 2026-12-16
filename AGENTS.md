<!-- headroom:rtk-instructions -->
# RTK (Rust Token Killer) - Token-Optimized Commands

When running shell commands, **always prefix with `rtk`**. This reduces context
usage by 60-90% with zero behavior change. If rtk has no filter for a command,
it passes through unchanged — so it is always safe to use.

## Key Commands
```bash
# Git (59-80% savings)
rtk git status          rtk git diff            rtk git log

# Files & Search (60-75% savings)
rtk ls <path>           rtk read <file>         rtk grep <pattern>
rtk find <pattern>      rtk diff <file>

# Build & Lint (80-90% savings)
rtk prettier --check    rtk mypy                rtk ruff check

# Analysis (70-90% savings)
rtk err <cmd>           rtk log <file>          rtk json <file>
rtk summary <cmd>       rtk deps                rtk env

# GitHub (26-87% savings)
rtk gh pr view <n>      rtk gh run list         rtk gh issue list
```

## Rules
- In command chains, prefix each segment: `rtk git add . && rtk git commit -m "msg"`
- For debugging, use raw command without rtk prefix
- `rtk proxy <cmd>` runs command without filtering but tracks usage
<!-- /headroom:rtk-instructions -->

<!-- headroom:project-instructions -->
# Apuntes FP Informática - Project Guide

## URLs
- **Official**: https://apuntesfpinformatica.es (CNAME presente en repo)
- **GitHub Pages**: https://sergarb1.github.io/apuntesfpinformatica/
- **Web hermana**: https://mejoratudocencia.es

## Structure
- `index.html` — Vue 3 SPA (CDN) + Tailwind CSS 3.4 (CDN) + Lucide Icons (CDN). No build step, no package manager. Abre directamente en el navegador. Vue app en bloque `<script>` final (líneas ~254-508).
- `recursos.json` — Base de datos de recursos (~294 KB, 472 recursos). Fuente de verdad de la UI. Ruta: repo raíz.
- `logo.png`, `favicon.*`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` — assets estáticos.
- `vendor/` — fallbacks locales de CDN (Vue, Lucide, Tailwind).
- `README.md` — documentación del proyecto.
- `AGENTS.md` — instrucciones de agente (este archivo).
- `CNAME` — dominio apuntesfpinformatica.es.
- `.gitignore` — ignora `*.js` salvo `!recursos.json`; ignora `.codegraph/` y `.serena/`.

## Deploy
Push a `main` → GitHub Actions despliega automáticamente a ambas URLs.

## Common Tasks

### Add a resource
Edita `recursos.json` y añade un objeto antes del cierre `]`. Campos: Título, URL, Descripción, Autor, Github, Twitter, Licencia, Etiquetas, FechaPublicacion, Modulos.

### Tagging conventions
Formato: `{MODULO}-{TIPO}` (ej. `PRG-APUNTES`).
- Tipos: APUNTES, APUNTES-OTROS, RECURSOS, CHEATSHEETS, JUEGOS, RETOS, CURSOS, LIBROS, JUECES, PODCASTS, CONCURSOS, HERRAMIENTAS-DISENO.
- Especiales: MAQUINAS-Y-CONTENEDORES, APIS-PUBLICAS, ESPECIALIZACION-SEGURIDAD-RECURSOS.
- Mapas de nombre legible en `index.html`: `moduleNames` y `categoryNames`.

### Edit UI
Edita `index.html`. Los datos se cargan con `fetch("recursos.json")` en `onMounted`. No hay paso de build.

### Validate JSON
`python3 -m json.tool recursos.json > /dev/null`

## Context from latest session (chat / update pendiente)
- Java (PRG, DAM/DAW): 8 h/semana. Consejo: mejor menos bien aprendido que más mal.
- Formación IA-agentes: https://sergarb1.github.io/FormacionIA-Agentes/
- protocol-explorer-alpha.vercel.app (visual protocolos Internet)
- pclab.eniun.com (simulador montaje PC, compartido por Andrea L.)
- https://mara1978-val.github.io/SimuladorJava/
- Plantilla apuntes: https://github.com/GGEdu/EduPress (Obsidian + Digital Garden + Vercel); alternativas MkDocs, Astro+Starlight, GitBook, Notion.

## Candidate resources to review / add (de última actualización)
Revisar cada URL antes de añadir a `recursos.json` con etiquetas {MODULO}-{TIPO}:
- https://molab.marimo.io/github/koaning/https://sergar → **ROTO/truncado** (doble esquema), revisar
- https://sergarb1.github.io/sqlab/ → SQLab (SQL)
- https://molab.marimo.io/github/koaning/wigglystuff/blob/main/demos/tangle_latex.py/wasm?utm_source=instagram → marimo wasm notebook
- https://mistikedu.notion.site/Sistemas-Operativos-... → Notion: apuntes Sistemas Operativos
- https://pclab.eniun.com/ → simulador montaje PC
- https://itsfoss.com/tools/raid-calculator/ → calculadora RAID
- https://network-emulator.io/ → emulador de redes
- containerlab.net → containerlab
- https://eloyfpinformatica.github.io/LMSGI/ → apuntes LMSGI
- https://pshenok.github.io/server-survival/ → server-survival
<!-- /headroom:project-instructions -->
