# Handoff — Apuntes FP Informática

## Resumen
Directorio curado de recursos educativos para la familia FP Informática y Comunicaciones. SPA estática, sin servidor, sin registro, sin publicidad.

## Estado actual
- Rama: `main`, HEAD `d3c33ce` (Create CNAME). Working tree limpio.
- `recursos.json`: **472 recursos**, ~294 KB, válido JSON.
- Módulos cubiertos: DAM, DAW, ASIR, SMR, FPB, CE (Ciberseguridad/IA-BigData), ESO, Bachillerato, General, Virtualización, APIs.
- Tipos: apuntes, recursos, cheatsheets, juegos, retos, cursos, libros, jueces, podcasts, concursos, herramientas de diseño.

## URLs
| URL | Tipo |
|-----|------|
| https://apuntesfpinformatica.es | Web oficial (CNAME) |
| https://sergarb1.github.io/apuntesfpinformatica/ | GitHub Pages mirror |
| https://mejoratudocencia.es | Web hermana |

## Stack
`index.html` = Vue 3 (CDN) + Tailwind 3.4 (CDN) + Lucide (CDN). Los datos vienen de `recursos.json` vía `fetch`. Sin build step, sin package manager. `vendor/` guarda fallbacks locales de los CDN.

## Archivos del repo
- `index.html` — UI + app Vue (script final)
- `recursos.json` — BD de recursos (fuente de verdad)
- `README.md` — docs públicas
- `AGENTS.md` — instrucciones de agente
- `HANDOFF.md` — este documento
- `CNAME`, `logo.png`, `favicon.*`, `icon-*.png`, `apple-touch-icon.png`, `site.webmanifest`, `vendor/`

## Cómo añadir un recurso
1. Abrir `recursos.json` y agregar un objeto antes del `]` final.
2. Campos obligatorios: Título, URL, Descripción, Etiquetas, Modulos. Opcionales: Autor, Github, Twitter, Licencia, FechaPublicacion.
3. Etiquetas: `{MODULO}-{TIPO}`. Tipos válidos: APUNTES, APUNTES-OTROS, RECURSOS, CHEATSHEETS, JUEGOS, RETOS, CURSOS, LIBROS, JUECES, PODCASTS, CONCURSOS, HERRAMIENTAS-DISENO. Especiales: MAQUINAS-Y-CONTENEDORES, APIS-PUBLICAS, ESPECIALIZACION-SEGURIDAD-RECURSOS.
4. Validar: `python3 -m json.tool recursos.json > /dev/null`
5. `git add recursos.json && git commit -m "feat: añadir recursos" && git push` → despliegue automático en ambas URLs.

## Despliegue
GitHub Actions despliega push a `main` en `apuntesfpinformatica.es` y `sergarb1.github.io/apuntesfpinformatica/`.

## Enlaces candidatos pendiente de añadir a `recursos.json`
| URL | Módulos sugeridos | Tipo sugerido | Estado |
|-----|-------------------|---------------|--------|
| https://sergarb1.github.io/sqlab/ | GBD, BDA | RECURSOS | pendiente |
| https://molab.marimo.io/github/koaning/wigglystuff/blob/main/demos/tangle_latex.py/wasm?utm_source=instagram | PRG | RECURSOS | pendiente |
| https://mistikedu.notion.site/Sistemas-Operativos-... | ISO, SOM, SOR | APUNTES-OTROS | pendiente |
| https://pclab.eniun.com/ | FHW, MME, MMSCI, SI | RECURSOS | pendiente |
| https://itsfoss.com/tools/raid-calculator/ | ASO, ISO, SOM, SOR | RECURSOS | pendiente |
| https://network-emulator.io/ | IMRT, PAR, RAL, SI | RECURSOS | pendiente |
| containerlab.net | maquinas | MAQUINAS-Y-CONTENEDORES | pendiente |
| https://eloyfpinformatica.github.io/LMSGI/ | LGM | APUNTES | pendiente |
| https://pshenok.github.io/server-survival/ | ASO, ISO | RECURSOS | pendiente |
| https://molab.marimo.io/github/koaning/https://sergar | — | — | **ROTO/truncado** |

## Contexto de la última sesión (chat)
- Java PRG (DAM/DAW): 8 h/semana. Consejo docente: mejor menos bien aprendido que más mal.
- Formación IA-agentes: https://sergarb1.github.io/FormacionIA-Agentes/
- protocol-explorer-alpha.vercel.app (protocolos Internet visuales)
- pclab.eniun.com (simulador montaje PC, compartido por Andrea L.)
- https://mara1978-val.github.io/SimuladorJava/
- Plantilla apuntes estáticos: https://github.com/GGEdu/EduPress (Obsidian + Digital Garden + Vercel). Alternativas comentadas: MkDocs, Astro+Starlight, GitBook, Notion.

## Próximos pasos sugeridos
1. Revisar y validar los enlaces candidatos de la tabla anterior.
2. Añadir los válidos a `recursos.json` respetando etiquetas {MODULO}-{TIPO}.
3. Si el conteo crece mucho, actualizar el badge "467+" del README.
4. Mantener `recursos.json` como única fuente de verdad; no commitear JS (va por CDN).
