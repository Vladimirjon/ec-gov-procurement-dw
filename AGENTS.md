# Instrucciones del repositorio

Proyecto universitario de Data Warehouse (HEFESTO + Kimball) sobre contratación
pública del gobierno central del Ecuador: Presidencia de la República,
ministerios e institutos que dependen de ellos (sector completo). Los GAD y
sus empresas están fuera de alcance. Es académico e independiente; no tiene
relación con SERCOP ni con ninguna entidad.

## Estado actual
Hito 1 entregado (8/11/2026), Hito 2 entregado (21/11/2026) e Hito 3
entregado y presentado (22/11/2026). El siguiente es el Hito 4, todavía sin
guía detallada. Los hitos 2 y 3 se hicieron en Power BI (ver
[ADR 0005](docs/adr/0005-hitos-2-y-3-power-bi.md)): el repositorio guarda sus
consultas M en `reports/powerbi/`, sus runbooks y evidencia en `docs/h2/` y
`docs/h3/`, la semilla de entidades en `warehouse/seeds/` y un DDL de respaldo
del esquema `dw` en `warehouse/ddl/`; los `.pbix` no se versionan. Los scripts
auxiliares de `scripts/` usan solo biblioteca estándar. El entorno se declara
en `pyproject.toml` y `uv.lock` (Python 3.14, sin dependencias de ejecución;
`ruff` y `pytest` como dependencias de desarrollo). Las pruebas de
`tests/unit/` cubren los scripts de Python con datos sintéticos, y el CI de
GitHub Actions (`.github/workflows/ci.yml`) corre lint y pruebas en Linux y
Windows en cada PR. No hay ETL del DW ni base de datos con datos cargados.
No afirmes ni documentes funcionalidad que no exista.

## Instrucciones vigentes
Mandan los PDF del profesor (guía del proyecto y guías de los hitos 1, 2 y 3),
en `Instrucciones_Curso/` (local, con su texto en `_md/`). Para cada hito manda
su guía específica sobre la guía general. **Hitos 2 y 3:** se hacen en Power BI
Desktop con Power Query; PostgreSQL, `stg`, el DDL y Docker pasan al Hito 4. El
H2 se entrega como `.pbix` más un libro de Excel (Fuentes, Diccionario, Calidad,
Cobertura) y **solo diagnostica, no corrige**; el H3 aplica las correcciones y
construye el modelo (`Fact…`/`Dim…`), con documento de diseño PDF y
diapositivas. El plan por fases anterior y sus entregables (E0, F1 a F5) ya no
rigen. Resumen y estado en docs/requisitos-del-profesor.md
y docs/PLAN.md. Si algo de este repositorio contradice un PDF, manda el PDF.

## Orden de lectura
docs/PLAN.md, docs/requisitos-del-profesor.md, README.md y docs/adr/ antes de
cambiar nada. Los ADR de docs/adr/ son las decisiones vigentes.

## Límites
- Los archivos descargados son evidencia: nunca se modifican ni se
  sobrescriben; una nueva descarga es otra versión.
- `extract` no conoce el DW; `load` no conoce la API de la
  fuente; `quality` no depende de Power BI.
- Carga siempre dimensiones antes que hechos. Toda carga es idempotente y
  deja bitácora de filas cargadas y rechazadas.
- Los tableros leen solo del esquema `dw` (las vistas de reporte viven ahí);
  nunca de `stg` ni de la fuente.
- No inventes campos, endpoints ni comportamientos de la fuente. Usa solo lo
  observado y documentado en docs/sources/ o fixtures aprobados.

## Seguridad y datos
- No incluyas secretos, credenciales ni datasets completos en código, prompts,
  logs, pruebas ni documentación.
- Usa fixtures mínimos y sintéticos.

## Cambios que requieren aprobación del líder
Nuevas dependencias, nueva infraestructura o servicios, cambios de alcance o
de arquitectura, y cualquier decisión marcada como [CONFIRMAR] o [PENDIENTE].

## Verificación
Ejecuta después de cada cambio, desde la raíz del repositorio, los mismos
pasos que el CI, y reporta el resultado real, incluidos los fallos:

```bash
uv sync --locked
uv run ruff check
uv run ruff format --check
uv run pytest
```

`scripts/inspect_sercop_zip.py` y `scripts/profile_sercop_fields.py` son
evidencia: su SHA-256 está registrado en `docs/sources/`. No los reformatees
(ruff los excluye del formateador). Cambiar su contenido crea una versión
nueva que necesita aprobación del líder y un resumen nuevo en `docs/sources/`;
una prueba falla mientras el script no coincida con un hash registrado. Lo
que no cubran las pruebas, como el PowerShell de `scripts/`, se verifica a
mano y se dice así.

## Convenciones
Código y nombres técnicos en inglés. Documentos de entrega en español.
Commits con Conventional Commits. El flujo de
trabajo del equipo está en CONTRIBUTING.md.
