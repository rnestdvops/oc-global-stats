# SPEC — Add-on `global_stats` para Commons Farm — v1

**Propósito de este documento:** brief completo para Claude Code. Sesión 1 construye el módulo en un repo nuevo (`oc-global-stats`). Sesión 2 construye los hooks en `adaptant.co` usando este mismo documento como contrato de interfaz. Las dos sesiones no se ven entre sí — este documento es lo único que comparten.

**Documento de contexto:** `OC_Catalogo_FuentesExternas_Contexto.md` (catálogo de fuentes, dimensionamiento, diseño enchufable). Leer primero.

---

## 1. Objetivo

Construir un módulo opcional ("add-on") de Commons Farm que sincroniza estadísticas públicas de organismos multilaterales, bancos centrales y agencias nacionales hacia un esquema Postgres propio, y expone esa información al pipeline de RAG del OC solo cuando un switch a nivel dominio está activado.

Nombre de trabajo del add-on: `global_stats`. Candidato de nombre de producto: Commons Atlas (en evaluación, no usar en código).

---

## 2. Principios de diseño (no negociables)

1. **Cero dependencia dura desde el core.** Ningún componente del datamart del cliente ni del pipeline central puede tener foreign keys, imports obligatorios ni chequeos de existencia asumidos hacia `global_stats`. Módulo ausente = el commons se comporta como si la posibilidad nunca hubiera existido.
2. **El switch vive a nivel dominio.** Booleano `global_stats_enabled` por dominio (dominio = entidad legal). El switch se resuelve en `false` también cuando el esquema no existe físicamente — nunca error, siempre degradación silenciosa.
3. **Amplitud organización, siempre.** Todo el contenido del esquema es dato público: amplitud de audiencia nivel 1 (organización). Fuera del modelo de cuatro niveles, fuera de `grant_estrategico`, sin claims OIDC propios.
4. **Almacenar, no consultar en vivo.** Sincronización programada. Única excepción: verificación puntual de tipo de cambio cuando el caché supera el umbral de frescura (ver 6.2).
5. **Atribución obligatoria.** Toda observación conserva organismo fuente y período. Las respuestas que usen este dato deben poder citar ambos.

---

## 3. Esquema `global_stats`

Convenciones: fechas `YYYY-MM-DD`, numéricos sin separadores de miles ni símbolos de moneda, ids legibles con prefijo.

```sql
CREATE SCHEMA IF NOT EXISTS global_stats;

-- Catálogo de fuentes
CREATE TABLE global_stats.fuente (
  fuente_id       TEXT PRIMARY KEY,          -- ej. 'wb', 'bcra', 'bccr', 'datosgobar', 'secmca'
  nombre          TEXT NOT NULL,             -- ej. 'World Bank Indicators API'
  organismo       TEXT NOT NULL,             -- ej. 'Banco Mundial'
  url_base        TEXT NOT NULL,
  requiere_auth   BOOLEAN NOT NULL DEFAULT FALSE,
  cadencia        TEXT NOT NULL CHECK (cadencia IN ('diaria','semanal','mensual')),
  umbral_frescura_horas INTEGER NOT NULL,    -- 48 para diarias, 240 para mensuales, 960 para anuales
  activa          BOOLEAN NOT NULL DEFAULT TRUE
);

-- Catálogo de indicadores (la unidad que el RAG busca)
CREATE TABLE global_stats.indicador (
  indicador_id    TEXT PRIMARY KEY,          -- 'ind-{fuente}-{codigo}', ej. 'ind-wb-NY.GDP.MKTP.CD'
  fuente_id       TEXT NOT NULL REFERENCES global_stats.fuente(fuente_id),
  codigo_fuente   TEXT NOT NULL,             -- código nativo en la API de origen
  nombre_es       TEXT NOT NULL,
  descripcion_es  TEXT NOT NULL,             -- texto que se embebe para búsqueda semántica
  categoria       TEXT NOT NULL CHECK (categoria IN ('macro','cambiario','comercio','laboral','innovacion','regional')),
  unidad          TEXT,
  frecuencia      TEXT NOT NULL CHECK (frecuencia IN ('D','M','Q','A')),
  embedding       VECTOR(1536)               -- pgvector, sobre nombre_es + descripcion_es
);

-- Geografías (países y agregados)
CREATE TABLE global_stats.geografia (
  geo_id          TEXT PRIMARY KEY,          -- ISO3 para países ('ARG','URY','CRI'), códigos propios para agregados ('CA-SICA','WLD','LAC')
  nombre_es       TEXT NOT NULL,
  tipo            TEXT NOT NULL CHECK (tipo IN ('pais','agregado'))
);

-- Observaciones (la tabla grande — <1M filas con el scope acotado)
CREATE TABLE global_stats.observacion (
  indicador_id    TEXT NOT NULL REFERENCES global_stats.indicador(indicador_id),
  geo_id          TEXT NOT NULL REFERENCES global_stats.geografia(geo_id),
  periodo         DATE NOT NULL,             -- primer día del período (mes, trimestre o año)
  valor           NUMERIC NOT NULL,
  vintage         DATE NOT NULL,             -- fecha en que la fuente publicó/revisó el valor
  PRIMARY KEY (indicador_id, geo_id, periodo)
);
CREATE INDEX ON global_stats.observacion (geo_id, periodo);

-- Registro de sincronizaciones
CREATE TABLE global_stats.sync_log (
  sync_id         BIGSERIAL PRIMARY KEY,
  fuente_id       TEXT NOT NULL REFERENCES global_stats.fuente(fuente_id),
  inicio          TIMESTAMPTZ NOT NULL,
  fin             TIMESTAMPTZ,
  estado          TEXT NOT NULL CHECK (estado IN ('ok','error','sin_cambios')),
  filas_upsert    INTEGER NOT NULL DEFAULT 0,
  detalle         TEXT
);
```

**El switch** vive en el esquema del cliente, no en `global_stats` (regla 1 invertida es válida: el core puede tener una columna propia que el módulo lee, el módulo no puede exigir nada del core):

```sql
ALTER TABLE public.dominio ADD COLUMN IF NOT EXISTS global_stats_enabled BOOLEAN NOT NULL DEFAULT FALSE;
```

---

## 4. Fuentes — Fase 1 (solo las sin fricción o con registro trivial)

| fuente_id | Fuente | Auth | Cadencia | Geografías | Indicadores objetivo |
|---|---|---|---|---|---|
| `wb` | World Bank Indicators API v2 | Ninguna | mensual | ARG, URY, CRI, agregados CA-SICA/LAC/WLD | ~40 (PBI, PBI pc, inflación, comercio %PBI, desempleo, etc.) |
| `datosgobar` | datos.gob.ar Series de Tiempo | Ninguna | semanal | ARG | ~30 (IPC, EMAE, comercio exterior, empleo, pobreza) |
| `bcra` | BCRA Estadísticas v3.0 + Cambiarias | Ninguna | diaria | ARG | ~15 (TC oficial, reservas, base monetaria, tasas) |
| `bccr` | BCCR SDDE | Email + token (env vars `BCCR_EMAIL`, `BCCR_TOKEN`) | diaria | CRI | ~10 (TC colón, IPC, TPM, IMAE) |
| `ckan_uy` | catalogodatos.gub.uy (CKAN datastore) | Ninguna | semanal | URY | ~10 (los datasets BCU/INE que resulten consultables vía datastore_search) |

Fase 2 (fuera de scope de la sesión 1, dejar la estructura preparada): FRED, UN Comtrade agregado, ILOSTAT, SECMCA, CEPALSTAT.

**Regla de oro Comtrade (para cuando llegue Fase 2):** nunca sync permanente a nivel producto (HS6). Solo total agregado o HS2.

---

## 5. Sincronización

- Un script por fuente en `sync/{fuente_id}.py`, todos con la misma interfaz: `sync(desde: date | None) -> SyncResult`.
- Idempotente: upsert por PK, re-ejecutar no duplica.
- Antes de bajar, consultar disponibilidad (último período publicado); si no hay período nuevo, registrar `sin_cambios` y salir.
- Backfill inicial: 15 años para diarias, 25 para mensuales/anuales.
- Orquestación fase 1: cron simple (GitHub Actions scheduled o Supabase pg_cron). Temporal queda para cuando el módulo corra en el stack OC Open.
- Todo sync escribe en `sync_log`. Un sync que falla no interrumpe los demás.

---

## 6. Contrato de interfaz para los hooks (sesión 2, repo `adaptant.co`)

### 6.1 Hook de retrieval

```
esta_habilitado(dominio_id) -> bool
  -- true solo si: columna global_stats_enabled = true Y el esquema global_stats existe Y
  -- hay al menos una fuente activa con sync ok dentro de su umbral de frescura

buscar_indicadores(pregunta: str, k: int = 5) -> [indicador_id]
  -- búsqueda vectorial sobre indicador.embedding

obtener_serie(indicador_id, geo_id, desde: date, hasta: date) -> [(periodo, valor, vintage)]
  -- excluye fuentes cuya última sync ok supera su umbral_frescura_horas
```

En el grafo de LangGraph: nodo condicional que solo se instancia si `esta_habilitado()` es true, corriendo en paralelo a la búsqueda sobre el datamart del cliente.

### 6.2 Hook de síntesis

- El contexto de sistema incluye la descripción de la capacidad **solo** cuando el switch está prendido. Apagado, el modelo no sabe que existe.
- Toda cita de dato externo lleva: organismo + período del dato + vintage cuando el rezago supera 6 meses. Formato sugerido: `(Banco Mundial, 2024)`.
- Excepción cache-first: si la pregunta pide tipo de cambio actual y la observación más reciente supera el umbral de frescura, se permite una llamada puntual en vivo a la API del banco central correspondiente antes de responder. Es el único caso de acceso en vivo.

---

## 7. Plan de trabajo — sesión 1 (repo `oc-global-stats`)

- **Fase 1:** estructura del repo, migraciones del esquema, seed de `fuente` y `geografia`. Verificar: esquema creado en Supabase.
- **Fase 2:** sync `wb` completo (catálogo de indicadores + backfill + embeddings). Verificar: consulta SQL devuelve PBI de ARG/URY/CRI con historia.
- **Fase 3:** sync `bcra` y `bccr` (diarias). Verificar: TC del día presente en `observacion`.
- **Fase 4:** sync `datosgobar` y `ckan_uy`. Verificar: IPC Argentina mensual e indicadores Uruguay presentes.
- **Fase 5:** orquestación cron + sync_log + README con instrucciones de deploy y variables de entorno.

Criterio de cierre de la sesión 1: las cinco fuentes con al menos una sync ok, `observacion` poblada, y una consulta de demostración que cruce TC BCRA + TC BCCR + inflación WB en un solo SELECT.

---

## 8. Fuera de scope de esta spec

- Fuentes Fase 2 (FRED, Comtrade, ILOSTAT, SECMCA, CEPALSTAT).
- Descomposición del switch por categoría (`global_stats_macro`, etc.) — la estructura lo permite, no se implementa ahora.
- Agentes C4b sobre contexto externo (registro condicional descripto en el catálogo, sección 5) — llegan después de que los hooks de la sesión 2 estén validados.
- UI: el add-on no tiene interfaz propia; se consume vía Commons Chat.
