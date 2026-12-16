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
- `recursos.json` — Base de datos de recursos (~305 KB, 505 recursos). Fuente de verdad de la UI. Ruta: repo raíz.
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

## Context from latest session (chat / update 2026-12-16)
- Java (PRG, DAM/DAW): 8 h/semana. Consejo: mejor menos bien aprendido que más mal.
- Formación IA-agentes: https://sergarb1.github.io/FormacionIA-Agentes/ (ya en recursos.json)
- pclab.eniun.com, https://mara1978-val.github.io/SimuladorJava/ (ya añadidos 2026-12-16)
- Plantilla apuntes: https://github.com/GGEdu/EduPress (Obsidian + Digital Garden + Vercel); alternativas MkDocs, Astro+Starlight, GitBook, Notion.

## Recursos añadidos el 2026-12-16 (36 netos · total 505)
- Tanda 1 (11): SQLab, Marimo Wasm, Notion SO (mistikedu), PCLab, Calculadora RAID, Network Emulator, Containerlab, Apuntes LMSGI (eloy), Server Survival, SimuladorJava (Mara), Protocol Explorer.
- Tanda 2 (25): MDN, roadmap.sh, Exercism, LeetCode, SQLZoo, dbdiagram.io, Regex101, DevDocs, The Odin Project, Full Stack Open, TryHackMe, Profesional Review, Figma, Tailwind CSS, Google Fonts, Can I Use, W3C Validator, INCIBE, TodoFP, OWASP Top 10, HackerRank, web.dev, Hugging Face Learn, FormacionIA-Agentes (GitHub), FormacionIA-Productividad (GitHub).

## Pendiente / incidencias conocidas
- https://molab.marimo.io/github/koaning/https://sergar → **ROTO/truncado** (doble esquema), descartado.
- Duplicados preexistentes LIMPIADOS el 2026-12-16: fusionados/purgados javascript.espaciolatino.com, victorponz.github.io y manu-perez-alfonso.../01-Servidor (DAW mal etiquetado, eliminado).
- Tags heredados con tipo no estándar (preexistentes, no tocados): apis-PUBLICAS, maquinas-Y-CONTENEDORES, hosting-GRATUITO.
- `rtk` NO está instalado en este equipo; los comandos con prefijo `rtk` fallan. Usar comandos normales.
<!-- /headroom:project-instructions -->
