# Kivora pipeline

Pipeline diario de ventas de una tienda online. Lee los CSV de `data/inbox/`
(una carpeta por día), los transforma con SQLite y escribe en `output/`
`daily_sales.csv` (ventas por día y país) y `top_customers.csv`.
Código en `kivora/`, transformaciones en `sql/`, tests (pytest) en `tests/`.

## Comandos

```bash
uv sync
uv run python tasks.py setup    # comprueba Python y dependencias
uv run python tasks.py run      # ejecuta el pipeline y escribe output/
uv run python tasks.py test     # tests
uv run python tasks.py check    # solo ficheros, columnas e importes negativos
uv run python tasks.py reset    # borra output/
```

`uv run python tasks.py deliver N` (N = 1 o 2) copia una entrega nueva en
`data/inbox/` y su ticket en `docs/tickets/`. Ejecútalo solo si te lo piden.

## Interfaz que no se puede cambiar

El equipo de Plataforma lanza el pipeline así:
```bash
uv run python -m kivora --inbox data/inbox --reference data/reference --out output
```
Las tres opciones tienen esos valores por defecto.

## No se toca nunca

- `data/inbox/`: lo que envía la tienda. Sus problemas se resuelven en el pipeline.
- `deliveries/`: entregas futuras que usa `tasks.py deliver`.

## Contrato y fuentes

- Contrato de `daily_sales`: `docs/data-contracts/daily_sales.md`
- Formato de las fuentes: `docs/sources.md`
- Tipos de cambio: `data/reference/fx_rates.csv`

Al transformar datos, ten presente:

- Los importes vienen en la moneda de cada pedido, no necesariamente en euros.
- Las marcas de tiempo vienen en UTC; el día de venta es el de `Europe/Madrid`.
- Cada carpeta trae registros nuevos o modificados, no una foto completa.
- Un pedido puede tener más de un pago.

## Defectos conocidos

Lee `docs/analysis.md` antes de cambiar nada. A fecha de KIV-100,
`daily_sales` incumple su contrato y los tests pasan igualmente.

## Forma de trabajar

- Si el ticket o el contrato no dicen algo, no lo decidas tú. Señálalo y pregunta.
- No reescribas la historia de Git. Nada de rebase, reset --hard, commit --amend ni push --force.

## Cuándo está terminado un trabajo

- `uv run python tasks.py test` y `uv run python tasks.py check` pasan.
- La salida se ha contrastado con el contrato: los tests en verde no bastan.
- La interfaz de `python -m kivora` sigue igual.
- `git status` no muestra cambios en `data/inbox/` ni en `deliveries/`.
- Si se corrige o aparece un defecto, `docs/analysis.md` queda actualizado.
