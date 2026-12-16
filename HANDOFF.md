# Handoff — Apuntes FP Informática

## Resumen
Directorio curado de recursos educativos para la familia FP Informática y Comunicaciones. SPA estática, sin servidor, sin registro, sin publicidad.

## Estado actual
- Rama: `main`.
- `recursos.json`: **505 recursos**, ~305 KB, válido JSON.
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

## Recursos añadidos el 2026-12-16 (36 netos)
Tanda 1: SQLab, Marimo Wasm, Notion SO (mistikedu), PCLab, Calculadora RAID, Network Emulator, Containerlab, Apuntes LMSGI (eloy), Server Survival, SimuladorJava (Mara), Protocol Explorer.
Tanda 2: MDN, roadmap.sh, Exercism, LeetCode, SQLZoo, dbdiagram.io, Regex101, DevDocs, The Odin Project, Full Stack Open, TryHackMe, Profesional Review, Figma, Tailwind CSS, Google Fonts, Can I Use, W3C Validator, INCIBE, TodoFP, OWASP Top 10, HackerRank, web.dev, Hugging Face Learn, FormacionIA-Agentes (GitHub), FormacionIA-Productividad (GitHub).

## Incidencias conocidas
- `https://molab.marimo.io/github/koaning/https://sergar` → **ROTO/truncado** (doble esquema), descartado.
- Duplicados preexistentes limpiados el 2026-12-16:
  - `javascript.espaciolatino.com` → fusionado en "JS desde cero".
  - `victorponz.github.io` → fusionado en una entrada (Symfony/DWES + Java/PRG).
  - `manu-perez-alfonso.../01-Servidor/` → eliminada la entrada DAW mal etiquetada (se mantiene DWES).
- Tags heredados con tipo no estándar (preexistentes, no tocados): `apis-PUBLICAS`, `maquinas-Y-CONTENEDORES`, `hosting-GRATUITO`.
- `rtk` **no está instalado** en este equipo; los comandos con prefijo `rtk` fallan. Usar comandos normales.

## Contexto de la última sesión (chat)
- Java PRG (DAM/DAW): 8 h/semana. Consejo docente: mejor menos bien aprendido que más mal.
- Formación IA-agentes: https://sergarb1.github.io/FormacionIA-Agentes/ (ya en recursos.json como FormacionIADocentes) y repos https://github.com/sergarb1/FormacionIA-Agentes y https://github.com/sergarb1/FormacionIA-Productividad (añadidos).
- Plantilla apuntes estáticos: https://github.com/GGEdu/EduPress (Obsidian + Digital Garden + Vercel). Alternativas: MkDocs, Astro+Starlight, GitBook, Notion.

## Próximos pasos sugeridos
1. Si el conteo crece mucho, actualizar el badge "467+" del README.
2. Opcional: normalizar los tags heredados con tipo no estándar (apis-PUBLICAS, maquinas-Y-CONTENEDORES, hosting-GRATUITO).
3. Mantener `recursos.json` como única fuente de verdad; no commitear JS (va por CDN).
