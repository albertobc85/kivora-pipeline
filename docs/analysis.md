# KIV-100 · Análisis del pipeline de ventas

Respuesta a las 4 preguntas de [KIV-100](tickets/KIV-100.md). Refleja el código y los datos del 1 al 3 de septiembre de 2026 (commit `11258ce`). No se ha modificado `kivora/`, `sql/` ni `tests/`.

**Resumen:** el pipeline se ejecuta y es repetible, pero `daily_sales` incumple el contrato. Da **7840,72 €** y deberían ser **7905,15 €**. Los tests no lo detectan y el `CLAUDE.md` heredado era casi todo falso.

**Referencias:** `[M]` = comprobado con el SQL real en SQLite en memoria; `[S]` = lo mismo con filas sintéticas. Los comandos están al final.

---

## Pregunta 1: flujo de `data/inbox/` a `output/`

### Hechos comprobados

| # | Paso | Archivo y función | Evidencia |
|---|---|---|---|
| 0 | `tasks.py run` lanza `python -m kivora` | `tasks.py` `run` → `_module` | `tasks.py:42-44`, `19-21` |
| 1 | Lee `--inbox`, `--reference`, `--out` y llama a `run` | `kivora/__main__.py` `main` | `:19-27` |
| 2 | Crea `output/` y borra `warehouse.db` si existe | `kivora/pipeline.py` `run` | `:27-32` |
| 3 | Crea `raw_orders`, `raw_customers` y `raw_payments`, todo TEXT | `kivora/ingest.py` `load_inbox`, `_create` | `:14-22` |
| 4 | Recorre las carpetas de día en orden y carga los 3 CSV, añadiendo `_day`. Si falta un CSV, lo salta sin avisar | `ingest.py` `load_inbox` | `:23-34` |
| 5 | Carga `fx_rates.csv` en `ref_fx_rates` | `ingest.py` `load_reference` | `:37-42` |
| 6 | Ejecuta los 3 SQL en orden | `pipeline.py` `run` | `:13`, `:36-37` |
| 6a | `stg_orders`: `DISTINCT`, importe a REAL, `order_date` = 10 primeros caracteres de `created_at` (UTC) | `sql/staging.sql` | `:4-15` |
| 6b | `stg_customers`: `DISTINCT` | `sql/staging.sql` | `:17-24` |
| 6c | `stg_payments`: importe a REAL, sin deduplicar | `sql/staging.sql` | `:26-35` |
| 6d | `daily_sales`: pedidos ⨝ pagos `captured` ⨝ clientes, sin cancelados, agrupado por día y país | `sql/daily_sales.sql` | `:5-19` |
| 6e | `top_customers`: 10 clientes por importe | `sql/top_customers.sql` | `:4-16` |
| 7 | Exporta `daily_sales.csv` y `top_customers.csv` | `pipeline.py` `export_table` | `:17-23`, `:38-39` |
| 8 | Cierra la base e imprime el resumen | `pipeline.py` `run` | `:40-45` |

- `ref_fx_rates` se carga pero ningún SQL la usa (los 3 archivos de `sql/` no la mencionan).
- `check.py` no forma parte del flujo; se lanza aparte (`tasks.py:52-54`).
- Con los datos actuales entran 70 filas de pedidos y quedan 68 en staging `[M]`.

---

## Pregunta 2: contrato `daily_sales`, regla por regla

Líneas de `docs/data-contracts/daily_sales.md`.

| Regla (línea) | ¿Se cumple? | Evidencia y dato concreto |
|---|---|---|
| Fichero `output/daily_sales.csv` (5) | ✅ Sí | `pipeline.py:39`; el fichero existente coincide con lo que genera el SQL actual `[M]` |
| Una fila por día y país (9) | ⚠️ Sí con estos datos, pero es frágil | `GROUP BY` en `daily_sales.sql:18`. Si un cliente cambia de país, un pedido sale en ES **y** en FR `[S]` |
| `sales_date` en formato `AAAA-MM-DD` (15) | ✅ Sí | `staging.sql:14` |
| Día en `Europe/Madrid` (15) | ❌ No | `staging.sql:14` corta la fecha UTC. K-10053 (`09-01T22:10:55Z`) es del **09-02**; K-10054 (`09-01T23:35:33Z`) del 09-02; K-10055 (`09-02T22:47:11Z`) del 09-03; K-10056 (`09-03T23:05:49Z`) del **09-04**, un día que no aparece en la salida `[M]` |
| `country`; si falta, `UNKNOWN` (16) | ❌ No | `daily_sales.sql:8` no sustituye el vacío. C007 y C019 no tienen país (`2026-09-01/customers.csv:8,20`). `output/daily_sales.csv:2` es `2026-09-01,,3,314.95` |
| `orders_count` = número de ventas (17) | ⚠️ Sí con estos datos (67), pero es frágil | `COUNT(*)` en `daily_sales.sql:9`. Con dos pagos `captured` cuenta 2 `[S]`; en el inbox no hay ningún caso `[M]` |
| `gross_amount` en EUR (18, 31-33) | ❌ No | `daily_sales.sql:10` suma sin convertir. K-10002 es de 163,17 **GBP** (`2026-09-01/orders.csv:3`) y suma 163,17 en vez de 190,91 €. Afecta a 8 pedidos GBP y 7 USD `[M]` |
| `gross_amount` con dos decimales (18) | ❌ No en el formato | `output/daily_sales.csv:6` es `2026-09-01,PT,1,201.0` |
| Se usa la **última versión** del pedido (22) | ❌ No (no demostrable con el inbox) | `staging.sql:6` solo quita filas idénticas; `updated_at` no se usa. Un pedido modificado cuenta 2 veces `[S]`. En el inbox ningún `order_id` tiene dos versiones distintas `[M]`; K-10059 y K-10060 se repiten idénticos y se deduplican bien |
| No cancelado (24) | ❌ No si hay versiones (no demostrable con el inbox) | `daily_sales.sql:17` filtra fila a fila. Confirmado y luego cancelado sigue contando 1 venta `[S]`. En el inbox los 68 pedidos están `confirmed` `[M]` |
| Al menos un pago `captured` (25) | ✅ Sí | `daily_sales.sql:12-14`. K-10062 solo tiene pagos `failed` (`2026-09-02/payments.csv:22-23`) y queda fuera `[M]` |
| Cada venta cuenta una sola vez (27) | ❌ No en general (no demostrable con el inbox) | El `JOIN` multiplica por cada pago `captured`: 10 € salen como 20 € `[S]` |
| Moneda desconocida: no usar e informar (34-35) | ❌ No (no demostrable con el inbox) | Un pedido en JPY se suma como si fueran euros, sin aviso `[S]`. El inbox solo tiene EUR, GBP y USD `[M]` |
| Suma de `gross_amount` = suma de ventas en EUR (39-40) | ❌ No | 7840,72 frente a 7905,15 (−64,43) `[M]` |
| Dos ejecuciones dan el mismo fichero (41) | ✅ Sí con estos datos | Dos ejecuciones en memoria dan CSV idénticos `[M]`; `ORDER BY` en `daily_sales.sql:19` |

**Efecto por fila** (extracto `[M]`):

| Día, país | Actual | Según contrato |
|---|---|---|
| 09-01 ES | 15 / 1675,06 | 14 / 1567,14 |
| 09-01 GB | 3 / 325,25 | 3 / 380,54 |
| 09-02 US | 5 / 615,08 | 6 / 691,50 |
| 09-03 GB | 2 / 148,67 | 1 / 67,08 |
| 09-04 GB | no existe | 1 / 106,87 |

### Inferencias
- El valor "según contrato" redondea **cada pedido** antes de sumar. Las líneas 31-33 admiten esta lectura, pero no la fijan del todo.
- `daily_sales.sql:15-16` usa un `JOIN` interno: un pedido sin cliente desaparece de las ventas `[S]`. El contrato no lo regula, pero rompería la garantía de la suma. No ocurre en el inbox `[M]`.
- `top_customers` no tiene contrato, pero tampoco convierte: C004 sale con 947,72 y son 871,88 €; C025 debería ir por delante de C016 `[M]`.

---

## Pregunta 3: tests (`tests/test_pipeline.py`)

| Test (línea) | Qué comprueba de verdad | Limitación |
|---|---|---|
| `test_pipeline_generates_daily_sales` (41-44) | Que hay al menos una fila | No mira ningún valor |
| `test_sales_dates_are_iso` (47-50) | El formato de `sales_date` | No mira la zona horaria; pasaría con 0 filas |
| `test_exact_duplicate_orders_counted_once` (53-63) | Dos filas idénticas en el mismo CSV cuentan 1 | Solo mira `rows[0]["orders_count"]`; no cubre versiones distintas |
| `test_gross_matches_source_total` (66-75) | Que el total coincide con la suma **sin convertir** | `:73` no fija la cifra: calcula `expected` sumando `o[6]` sin convertir, igual que el SQL (hoy 7840,72 en ambos). Inferencia: corregir la conversión a EUR lo haría fallar |

| Prioridad | Caso importante sin cubrir |
|---|---|
| 1 | Conversión GBP/USD a EUR |
| 2 | Día en `Europe/Madrid` (por ejemplo K-10053) |
| 3 | Última versión del pedido, incluida la cancelación posterior |
| 4 | Dos pagos `captured` para un pedido |
| 5 | País vacío → `UNKNOWN` |
| 6 | Moneda fuera de la tabla: se excluye y se informa |
| 7 | Cliente modificado (no duplicar) o ausente (no perder la venta) |
| 8 | Pedido solo con pagos `failed` o cancelado |
| 9 | Dos ejecuciones dan el mismo fichero; dos decimales |
| 10 | `top_customers`, `check.py` y la interfaz `python -m kivora` no tienen ningún test |

**Resultado actual:** `uv run python tasks.py test` → `4 passed` (ejecutado por Alberto). Que pasen no demuestra que se cumpla el contrato.

---

## Pregunta 4: documentación

### `CLAUDE.md`

La tabla evalúa el `CLAUDE.md` heredado (commit `11258ce`), sustituido después como parte de KIV-100.

| Línea | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 1, 3 | Pipeline diario de ventas | ✅ Cierto | `README.md:3-14` |
| 5, 10 | Encabezados | Sin afirmación | |
| 7 | `python run.py` | ❌ Falso | `python run.py` → `can't open file`, exit 2. Es `python tasks.py run` (`tasks.py:42`) |
| 8 | `python -m unittest discover tests` | ❌ Falso | Resultado: `Ran 0 tests`, `NO TESTS RAN`, exit 5. Se usa pytest (`tasks.py:47-49`) |
| 12 | Los importes ya vienen en euros | ❌ Falso y peligroso | `docs/sources.md:23,48`; K-10002 es GBP |
| 13 | SQL en `queries/` | ❌ Falso | `ls queries` → no existe; está en `sql/` (`pipeline.py:10`) |
| 14 | Salida en `output/` | ✅ Cierto | `__main__.py:23` (por defecto) |

### `README.md`

| Líneas | Afirmación | Veredicto | Evidencia |
|---|---|---|---|
| 1-6 | Banner, título, enunciado en `assignment.md` | ✅ Existen | `git ls-files` |
| 8-11 | Tienda con clientes en Europa, GB y US; carpeta diaria | ✅ Cierto en los datos | `2026-09-01/customers.csv`; `data/inbox/` |
| 13-18 | Dos tablas; contrato de `daily_sales` | ✅ Cierto | `pipeline.py:14` |
| 19 | Los 10 clientes que más han comprado | ❌ Impreciso | Suma monedas mezcladas (`top_customers.sql:8`); cambia el orden de C016 y C025 `[M]` |
| 21-22 | El equipo usa Claude Code | No comprobable | |
| 26 | El pipeline funciona con los días 1-3 | ⚠️ Engañoso | Genera salida, pero incumple el contrato (pregunta 2) |
| 27-29 | Ticket abierto KIV-100 | ✅ Cierto | `docs/tickets/` solo tiene ese |
| 31-35 | `deliver 1` y `deliver 2` | ✅ Coincide con código y ficheros | `tasks.py:68-94`; `git ls-files deliveries` (no ejecutado) |
| 38 | Una sola vez y en orden | ✅ Según el código | `tasks.py:74-76`, `85-88` |
| 39 | Lo nuevo se incorpora con commit | Norma de equipo | `deliver` no hace commit (`tasks.py:89-94`) |
| 43-44 | Requisitos; `uv` descarga Python 3.12 | ✅ Cierto | `.python-version:1`; `tasks.py setup` → `Python 3.12.15 OK` con el Python descargado por `uv` (verificación humana 8). `pyproject.toml:6` admite ≥3.11 |
| 46-50 | `uv sync`, `setup`, `run`, `test` | ✅ Cierto | `uv sync --check` → `Would make no changes`; `run` y `setup` → verificación humana 7 y 8; `test` → `4 passed` |
| 53-55 | Mismas órdenes en los 3 sistemas | No comprobado | Solo dispongo de Windows |
| 61-63, 65-66 | `setup`, `run`, `test`, `deliver`, `reset` | ✅ Cierto según el código | `tasks.py:24-49`, `57-94` |
| 64 | `check`: comprobaciones básicas | ✅ Cierto, muy básicas | `check.py:17-30`: ficheros, columnas e importes negativos |
| 70-71 | Plataforma lo lanza así; interfaz fija | Parcial | La fijación consta en `__main__.py:5-6`; cómo lo lanza Plataforma no es comprobable |
| 74, 77 | Orden y valores por defecto | ✅ Cierto | `__main__.py:19-24` |
| 81-88 | Estructura de `kivora/` y `sql/` | ✅ Cierto | `ingest.py:1`, `pipeline.py:1`, `check.py:1` |
| 89 | Tests con pytest | ✅ Cierto | `pyproject.toml:12-14` |
| 90-99 | `data/`, `deliveries/`, `docs/`, ficheros raíz | ✅ Existen | `git ls-files` |
| 91 | `inbox` no se modifica nunca | ⚠️ Norma; matiz | `ingest.py:29` solo lee, pero `deliver` añade carpetas (`tasks.py:89-90`) |
| 102-103 | Solo biblioteca estándar, `tzdata` y `pytest` | ⚠️ Dependencias ciertas; uso no | `pyproject.toml:7-14`. El pipeline no hace ninguna conversión horaria (`staging.sql:14`) |

### Qué falta

| Dónde | Falta |
|---|---|
| `CLAUDE.md` | Comandos reales (`uv sync`, `tasks.py run`, `test`, `check`) |
| `CLAUDE.md` | No modificar `data/inbox/` (`docs/sources.md:10-11`) |
| `CLAUDE.md` | Interfaz `python -m kivora` intocable (`README.md:70-71`) |
| `CLAUDE.md` | Enlaces al contrato y a `sources.md` |
| `CLAUDE.md` | Reglas de datos: UTC → Madrid, conversión FX, cargas incrementales, varios pagos por pedido |
| `README.md` y `CLAUDE.md` | Aviso de que hoy se incumple el contrato y de que los tests en verde no lo garantizan |
| `README.md` | Documentación o contrato de `top_customers` |

**Observación fuera del alcance pedido** (solo vi los nombres con `git ls-files`): las entregas de `deliveries/` incluyen `refunds.json`, que ni `sources.md` ni `ingest.py:6-11` contemplan.

---

## Comandos para reproducir

Desde la raíz, con `uv run python -B` (no escribe nada en el repositorio).

`[M]`:
```python
import sqlite3; from pathlib import Path; from kivora import ingest
c = sqlite3.connect(":memory:")
ingest.load_inbox(c, "data/inbox"); ingest.load_reference(c, "data/reference")
for s in ["staging", "daily_sales", "top_customers"]:
    c.executescript(Path(f"sql/{s}.sql").read_text(encoding="utf-8"))
q = lambda s: c.execute(s).fetchall()
print(q("select round(sum(gross_amount),2), sum(orders_count) from daily_sales"))  # (7840.72, 67)
paid = "exists(select 1 from stg_payments p where p.order_id=o.order_id and p.status='captured')"
print(q(f"""select round(sum(round(total_amount*rate_to_eur,2)),2) from stg_orders o
  join ref_fx_rates using(currency) where status<>'cancelled' and {paid}"""))      # 7905.15
print(q(f"""select order_id, created_at, date(created_at,'+2 hours') from stg_orders o
  where date(created_at,'+2 hours')<>order_date and {paid}"""))  # K-10053..K-10056 (+2 h = Madrid en septiembre)
```

`[S]`: mismas tablas `raw_*` y mismo SQL, con un pedido de 10 € insertado a mano.

| Caso | Resultado de `daily_sales` |
|---|---|
| Confirmado y luego cancelado | 1 venta, 10 € |
| Modificado (nuevo `updated_at`) | 2 ventas, 20 € |
| Dos pagos `captured` | 2 ventas, 20 € |
| Cliente cambia de ES a FR | una fila ES y otra FR |
| Moneda JPY | 1 venta, 10 € |
| Cliente inexistente | sin filas |

---

## Verificación humana

Comprobaciones hechas por Alberto sobre afirmaciones de este análisis. Las 8 coinciden con el análisis.

| # | Comando o archivo | Resultado |
|---|---|---|
| 1 | `uv run python run.py` | `can't open file 'run.py'` |
| 2 | `uv run python -m unittest discover tests` | `Ran 0 tests`, `NO TESTS RAN` |
| 3 | `data/inbox/2026-09-01/orders.csv:3` | `K-10002,C021,2026-09-01T18:35:50Z,2026-09-01T18:35:50Z,confirmed,GBP,163.17` |
| 4 | `output/daily_sales.csv:2` | `2026-09-01,,3,314.95` |
| 5 | `data/inbox/2026-09-01/orders.csv:19` | K-10053, `created_at` `2026-09-01T22:10:55Z` |
| 6 | `tests/test_pipeline.py:73` | `expected` suma `o[6]` (importe en moneda original) sin convertir: el test no fija 7840.72 a mano, lo calcula igual que el SQL |
| 7 | `uv run python tasks.py run` | `Días procesados: 3 (2026-09-01 .. 2026-09-03)`, `Pedidos en staging: 68`, `Salida en output/: daily_sales.csv, top_customers.csv` |
| 8 | `uv run python tasks.py setup` | `Python 3.12.15 OK. Dependencias OK.`, con el Python que `uv` descargó en `AppData\Roaming\uv\python\cpython-3.12` |

Además: `uv run python tasks.py test` → `4 passed`.
