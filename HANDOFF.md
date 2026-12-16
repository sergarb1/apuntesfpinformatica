# Handoff — Apuntes FP Informática

## Resumen
Directorio curado de recursos educativos para la familia FP Informática y Comunicaciones. SPA estática, sin servidor, sin registro, sin publicidad.

## Estado actual
- Rama: `main`, HEAD `83361dd` (tras añadir SimuladorJava de Mara).
- Commits de la sesión: `7244da9` (9 recursos) + `83361dd` (SimuladorJava).
- `recursos.json`: **482 recursos**, ~300 KB, válido JSON (pendiente +1 con Protocol Explorer).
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

## Recursos añadidos el 2026-12-16
- SQLab — SQL interactivo (`sergarb1.github.io/sqlab/`) → GBD, BDA
- Marimo Wasm Notebook (`molab.marimo.io/.../wigglystuff`) → PRG
- Apuntes SO Notion (mistikedu) → ISO, SOM, SOR
- PCLab simulador montaje PC → FHW, MME, MMSCI, SI
- Calculadora RAID (It's FOSS) → ASO, ISO, SOM, SOR
- Network Emulator → IMRT, PAR, RAL, SI
- Containerlab → maquinas
- Apuntes LMSGI (eloyfpinformatica) → LGM
- Server Survival (pshenok) → ASO, ISO
- SimuladorJava (Mara) → PRG
- Protocol Explorer (`protocol-explorer-alpha.vercel.app`) → IMRT, PAR, RAL, SI

## Incidencias conocidas
- `https://molab.marimo.io/github/koaning/https://sergar` → **ROTO/truncado** (doble esquema), descartado.
- **Duplicados preexistentes** en `recursos.json` (revisar; NO son de esta sesión):
  - `https://javascript.espaciolatino.com/` — 2 entradas ("JS desde cero" y "Crea tu web: Javascript básico").
  - `https://victorponz.github.io/` — 2 entradas (Symfony/DWES y Java/PRG).
  - `https://manu-perez-alfonso.github.io/modulos/01-Servidor/` — 2 entradas a la MISMA URL (DWES y DAW); el de DAW parece mal etiquetado (la ruta `01-Servidor` es de DWES).
- `rtk` **no está instalado** en este equipo; los comandos con prefijo `rtk` fallan. Usar comandos normales.

## Contexto de la última sesión (chat)
- Java PRG (DAM/DAW): 8 h/semana. Consejo docente: mejor menos bien aprendido que más mal.
- Formación IA-agentes: https://sergarb1.github.io/FormacionIA-Agentes/ (ya en recursos.json).
- Plantilla apuntes estáticos: https://github.com/GGEdu/EduPress (Obsidian + Digital Garden + Vercel). Alternativas comentadas: MkDocs, Astro+Starlight, GitBook, Notion.

## Próximos pasos sugeridos
1. Revisar los 3 duplicados preexistentes y fusionar/corregir URL (especialmente el de manu-perez DAW).
2. Si el conteo crece mucho, actualizar el badge "467+" del README.
3. Mantener `recursos.json` como única fuente de verdad; no commitear JS (va por CDN).
