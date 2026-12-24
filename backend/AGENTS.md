# AGENTS.md — Wish list backend

## Proyecto
API que será consumida para gestionar las operaciones relativas a una aplicación que funciona como una lista de deseos, permitiendo leer, añadir, editar o eliminar productos o elementos de la lista de deseos.

## Comandos
Ejecutar siempre desde `backend/`.
- Instalar dependencias: `uv sync`
- Ejecutar (desarrollo, con recarga): `uv run fastapi dev app/main.py`
- Ejecutar (producción): `uv run fastapi run app/main.py`
- Tests: `uv run pytest`
- Lint: `uv run ruff check`
- Formato: `uv run ruff format`

## Estilo y convenciones
- Python 3.13+, type hints en todas las funciones públicas.
- El stack es FastAPI, con pytest y Ruff para desarrollo.
- Identificadores en inglés; mensajes de usuario en español.

## Reglas
- No añadir dependencias sin preguntar.
- No modifiques archivos dentro de `specs/` salvo petición explícita.
- Lee `docs/constitution.md` y la spec activa antes de tocar código.

## Al terminar cualquier tarea
- Ejecutar tests
- Ejecutar lint