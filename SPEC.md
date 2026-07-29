# SPEC — Toolkit de Archivos

> Piezas 9–13 del plan. **Un solo proyecto modular**, no scripts sueltos: comparten el código de lectura/escritura de documentos.
> Contexto general y bitácora: ver `PORTAFOLIO.md` en la carpeta padre (`~/portafolio/`).

---

## Objetivo

Un CLI en Python que convierte entre formatos de documento y extrae estructura/metadata, pensado para trabajo diario real: pasar de un formato a otro sin abrir cinco programas, y ver de un vistazo qué contiene un archivo.

## Alcance

**Dentro:**
- Conversión Word ↔ PDF
- Conversión Excel → CSV, y entre CSV / JSON / Parquet
- Conversión `.txt` → `.docx` detectando títulos y subtítulos por heurísticas (mayúsculas, tabulaciones, numeración)
- Conversión `.txt` → PDF con formato explicativo, y `.txt` → gráfico visual del tema (mapa/esquema del contenido)
- Extracción de títulos, headings, metadata y estructura para generar un preview rápido de cualquier archivo soportado

**Fuera (por ahora):**
- OCR de documentos escaneados
- Edición de PDFs (eso es el proyecto "Editor de PDF", pieza 7)
- Interfaz gráfica — este es CLI puro

## Stack

- Python 3.11+
- **CLI:** Typer (subcomandos, ayuda automática, buena UX)
- **Gestión de deps:** uv, instalable con `uv tool install` / pipx
- **Documentos:** `python-docx` (Word), `pypdf` (PDF), LibreOffice headless (`soffice`) para conversiones fieles Word↔PDF, `reportlab` para generar PDFs desde cero
- **Datos:** `pandas` + `pyarrow` (Parquet), `openpyxl` (Excel)
- **Visual:** `graphviz` o `matplotlib` para el mapa del tema
- **Salida en terminal:** `rich` (tablas y previews bonitos)

## Estructura de carpetas

```
toolkit-archivos/
├── src/toolkit_archivos/
│   ├── __init__.py
│   ├── cli.py              # punto de entrada Typer, registra subcomandos
│   ├── core/
│   │   ├── lectores.py     # leer docx, pdf, txt, xlsx, csv -> modelo interno
│   │   ├── escritores.py   # modelo interno -> docx, pdf, csv, json, parquet
│   │   └── modelo.py       # Documento, Seccion, Bloque (representación común)
│   ├── comandos/
│   │   ├── convertir.py    # word<->pdf, excel->csv, csv/json/parquet
│   │   ├── txt2docx.py     # heurísticas de títulos
│   │   ├── txt2pdf.py      # PDF explicativo
│   │   ├── txt2mapa.py     # gráfico visual del tema
│   │   └── preview.py      # extractor de títulos/atributos
│   └── utils/
│       ├── heuristicas.py  # detección de títulos por mayúsculas/tabs/numeración
│       └── deteccion.py    # inferir tipo de archivo
├── tests/
│   ├── fixtures/           # archivos de ejemplo de cada formato
│   └── test_*.py
├── Dockerfile
├── run.sh
├── pyproject.toml
└── README.md
```

## Modelo interno (clave del diseño)

Todo pasa por una representación común para no escribir N×M conversores:

```
Documento
├── metadata: dict (título, autor, fechas, páginas, tamaño…)
└── secciones: list[Seccion]
    ├── nivel: int (1 = título, 2 = subtítulo, …)
    ├── texto: str
    └── bloques: list[Bloque]  (parrafo | tabla | lista | imagen)
```

Cada lector produce un `Documento`; cada escritor lo consume. Agregar un formato nuevo = un lector o un escritor, nada más.

## Comandos del CLI

```bash
tka convertir entrada.docx salida.pdf        # detecta formatos por extensión
tka convertir datos.xlsx datos.csv           # con --hoja para elegir hoja
tka convertir datos.csv datos.parquet

tka txt2docx notas.txt notas.docx            # --heuristica mayusculas|tabs|numeracion|auto
tka txt2pdf notas.txt notas.pdf              # --plantilla simple|explicativa
tka txt2mapa notas.txt mapa.png              # --formato png|svg

tka preview archivo.pdf                      # tabla en terminal con estructura y metadata
tka preview carpeta/ --recursivo             # preview de varios archivos
```

Flags globales: `--verbose`, `--salida-json` (para encadenar con otros scripts).

## Detalle de las heurísticas de títulos (`txt2docx`)

Detectar nivel de encabezado en texto plano según:

1. **Mayúsculas:** línea corta (< 80 caracteres), enteramente en mayúsculas, sin punto final → título nivel 1.
2. **Tabulaciones/indentación:** el nivel de indentación mapea a nivel de heading (0 tabs = nivel 1, 1 tab = nivel 2, …).
3. **Numeración:** patrones tipo `1.`, `1.1`, `I.`, `A)` → nivel según profundidad de la numeración.
4. **`auto`:** analiza el archivo completo, decide qué heurística predomina y la aplica; si hay empate, combina.

Debe reportar en `--verbose` qué heurística eligió y cuántos títulos detectó de cada nivel.

## Criterios de aceptación

- [ ] `tka --help` lista todos los subcomandos con descripciones claras.
- [ ] Cada conversión funciona en ambos sentidos donde aplique, con archivos de prueba reales en `tests/fixtures/`.
- [ ] `txt2docx` con `--heuristica auto` acierta en al menos 3 archivos de prueba con estilos distintos.
- [ ] `preview` muestra metadata y estructura para docx, pdf, txt, xlsx y csv.
- [ ] Errores claros y accionables cuando el archivo no existe, está corrupto o el formato no se soporta (nada de tracebacks crudos al usuario).
- [ ] `docker build` y `./run.sh` funcionan desde cero en una máquina limpia.
- [ ] Tests pasan con `pytest`.
- [ ] README con ejemplos de cada comando y un GIF o capturas del `preview`.

## Orden de implementación (con commits sugeridos)

1. `chore: estructura base del proyecto y pyproject` — esqueleto, deps, Typer con un comando dummy.
2. `feat(core): modelo interno Documento/Seccion/Bloque`
3. `feat(core): lectores txt y docx`
4. `feat(core): escritores docx y pdf`
5. `feat(convertir): word <-> pdf via soffice`
6. `feat(convertir): excel->csv y csv/json/parquet`
7. `feat(heuristicas): deteccion de titulos por mayusculas/tabs/numeracion`
8. `feat(txt2docx): conversion con titulos detectados`
9. `feat(txt2pdf): plantilla explicativa`
10. `feat(preview): extractor de titulos y metadata con rich`
11. `feat(txt2mapa): grafico visual del tema`
12. `test: fixtures y pruebas de cada conversor`
13. `chore: Dockerfile, run.sh y README`

Verificar corriendo cada comando con archivos reales antes de cada commit.

## Notas para Claude

- No inventes formatos ni comandos extra: si algo no está en el alcance, anótalo en `AVANCE.md` como idea futura.
- Prioriza mensajes de error útiles; este toolkit es para uso diario, la UX del CLI importa.
- Al terminar cada bloque de la lista de arriba, actualiza la bitácora de este proyecto en `PORTAFOLIO.md` (carpeta padre).
