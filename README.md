# ec-gov-procurement-dw

Data Warehouse académico sobre la contratación pública del **gobierno central
del Ecuador** (Presidencia de la República, ministerios e institutos que
dependen de ellos), para el proyecto integrador de Business Intelligence
(ISWD743, FIS-EPN). Metodología HEFESTO y modelado dimensional de Kimball.
Equipo: **Grupo 5**.

> Proyecto universitario independiente. No está afiliado ni respaldado por
> SERCOP ni por ninguna entidad pública.

## Instrucciones vigentes

Mandan los PDF del profesor: la guía general del proyecto y la guía de cada
hito (guardados localmente en `Instrucciones_Curso/`, ignorada por git). Para
cada hito manda su guía específica sobre la general.

- Plan y calendario: [docs/PLAN.md](docs/PLAN.md)
- Directrices del profesor y su estado:
  [docs/requisitos-del-profesor.md](docs/requisitos-del-profesor.md)
- Decisiones vigentes: [docs/adr/](docs/adr/README.md)

## Estado actual

| Hito | Contenido | Estado |
|---|---|---|
| H1 | Perfil del sector y matriz de tres preguntas | Entregado (8/11/2026) |
| H2 | Adquisición y calidad de datos en Power BI: fuentes conectadas y diagnóstico, sin corregir | Entregado (21/11/2026) |
| H3 | Modelo dimensional en Power BI, documento de diseño, bitácora y presentación | Entregado y presentado (22/11/2026) |
| H4 | ETL de un comando hacia PostgreSQL (`stg` y `dw`), carga inicial e incremental, SCD tipo 2 | Siguiente; sin guía detallada |
| H5 | OLAP, tablero y modelo analítico | Sin guía detallada |
| H6 | Entrega final y defensa | Sin guía detallada |

Lo que existe hoy:

- **Power BI (H2 y H3):** las consultas M (`.pq`) de las fuentes y del modelo
  están en [reports/powerbi/](reports/powerbi/), con sus runbooks en
  [docs/h2/](docs/h2/) y [docs/h3/](docs/h3/). El modelo tiene un hecho,
  `FactContratacion` (un proceso de contratación del gobierno central de 2021
  a 2025), y tres dimensiones: `DimTiempo`, `DimEntidad` y `DimMetodo`
  ([diseño](docs/h3/diseno-dimensional.md)). Los `.pbix` no se versionan:
  pesan cientos de MB y se entregan por el aula virtual
  ([ADR 0005](docs/adr/0005-hitos-2-y-3-power-bi.md)).
- **Clasificación de entidades:** semilla en [warehouse/seeds/](warehouse/seeds/),
  que da el tipo de entidad (dimensión de P1, P2 y P3).
- **DDL de respaldo:** [warehouse/ddl/001_dw_schema.sql](warehouse/ddl/001_dw_schema.sql),
  las cuatro tablas del modelo en el esquema `dw`, ejecutado en un PostgreSQL
  17.12 desechable. Es el punto de partida del H4, no una base en uso.
- **Scripts auxiliares** en [scripts/](scripts/) (solo biblioteca estándar):
  reconocimiento y perfilado de SERCOP, descarga de fuentes, semilla de
  entidades, controles esperados del modelo y generación de los entregables.
  Las pruebas de [tests/unit/](tests/unit/) los cubren con datos sintéticos.
- **Entregables finales** de cada hito en [deliverables/](deliverables/README.md).

Todavía **no** existe: ETL del DW, base de datos con datos cargados, esquemas
`stg` y `audit` con tablas, SCD tipo 2, OLAP ni el modelo analítico. Las
carpetas de `src/ec_gov_procurement_dw/`, `notebooks/` y `tests/integration/`
son esqueleto del H4 en adelante.

## Caso de estudio

- **Sector:** gobierno central completo, no una institución. Quedan fuera los
  GAD y sus empresas, las empresas públicas y otras funciones del Estado
  ([ADR 0001](docs/adr/0001-alcance.md)).
- **Periodo:** 2021–2025, años calendario completos, por la fecha del release.
- **Fuentes:** datos abiertos de contratación pública de SERCOP (OCDS, licencia
  CC BY 3.0 Ecuador) y el catálogo de instituciones del sector público del
  MDEP, que clasifica a las entidades compradoras. Inventario completo en
  [docs/h2/fuentes.csv](docs/h2/fuentes.csv).
- **Preguntas de negocio:** monto adjudicado por año, método y tipo de entidad
  (P1, descriptiva); métodos con mayor desviación entre adjudicado y estimado
  (P2, diagnóstica); proyección mensual del monto adjudicado del primer
  semestre de 2026 (P3, predictiva).

## Arquitectura

Hitos 2 y 3 (implementado, en Power BI):

```
SERCOP (ZIP anuales) + catálogo MDEP --> Power Query (limpieza documentada) --> FactContratacion + Dim…
        data/datos_crudos/ (local)          reports/powerbi/h3/queries/          modelo estrella en Power BI
```

Desde el Hito 4 (diseño, no implementado):

```
data/ (crudos) --> stg --> ETL (Python y SQL) --> dw --> OLAP, Power BI, modelo analítico
                         audit: bitácora de cargas y filas rechazadas
```

Principios: los archivos descargados son evidencia inmutable; dimensiones
antes que hechos; cargas idempotentes; cada carga deja bitácora; el tablero
lee solo del esquema `dw`; no se versionan datasets completos ni secretos.

## Estructura del repositorio

```
├─ AGENTS.md, CLAUDE.md       # reglas para asistentes de IA
├─ CONTRIBUTING.md            # flujo de trabajo del equipo
├─ pyproject.toml, uv.lock    # entorno con uv: Python 3.14, ruff y pytest
├─ .github/                   # CODEOWNERS, plantillas, CI y Dependabot
├─ docs/
│  ├─ PLAN.md, requisitos-del-profesor.md
│  ├─ uso-de-ia.md            # registro del uso de IA (lo exige el profesor)
│  ├─ glosario.md             # términos del proyecto, cada uno con su fuente
│  ├─ adr/                    # decisiones vigentes
│  ├─ requirements/           # Hito 1
│  ├─ sources/                # reconocimiento de la fuente (resúmenes sin registros)
│  ├─ h2/                     # adquisición, perfilado, libro de calidad y runbook
│  ├─ h3/                     # diseño dimensional, bitácora y runbooks
│  └─ design/  etl/  validation/  dashboards/   # hitos siguientes (vacíos)
├─ reports/powerbi/h2|h3/     # consultas M (.pq) de Power BI
├─ warehouse/
│  ├─ ddl/                    # DDL de respaldo del esquema dw
│  └─ seeds/                  # clasificación de entidades
├─ scripts/                   # auxiliares; no son el ETL
├─ src/ec_gov_procurement_dw/ # extract, snapshot, load, quality (vacíos, H4)
├─ notebooks/                 # modelo analítico (vacío, H5)
├─ tests/                     # unit (scripts); integration y fixtures vacíos
├─ deliverables/              # entregas por hito (h1 a h6) y plantilla
└─ data/                      # ignorado por git
```

## Verificación local

```bash
uv sync --locked
uv run ruff check
uv run ruff format --check
uv run pytest -q
```

Son los mismos pasos que corre el CI en Linux y Windows en cada PR (ver
[CONTRIBUTING.md](CONTRIBUTING.md#verificación-local)).

## Cómo contribuir

Lee [CONTRIBUTING.md](CONTRIBUTING.md). Si usas un asistente de IA, este debe
seguir [AGENTS.md](AGENTS.md) y debes anotar su uso en
[docs/uso-de-ia.md](docs/uso-de-ia.md).

## Licencia

Todos los derechos reservados. Ver [LICENSE](LICENSE). Se puede reconsiderar
una licencia abierta al cierre del proyecto.
