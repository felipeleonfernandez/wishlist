# Constitución — Wish list backend

1. **Stack mínimo.** Solo Python 3.13+, FastAPI, pytest y Ruff. Ninguna dependencia nueva en `pyproject.toml` sin aprobación previa.

2. **La spec manda.** Todo cambio de comportamiento parte de una spec en `specs/`. Si código y spec se contradicen, se para y se pregunta; la spec solo se edita por petición explícita.

3. **Lógica separada de la interfaz.** Las rutas solo validan la entrada, llaman a la lógica y devuelven la respuesta. Los módulos de lógica no importan `fastapi`.

4. **Sin tests no está terminado.** Cada criterio de aceptación de la spec tiene al menos un test. `uv run pytest` y `uv run ruff check` pasan antes de cada merge.

5. **Persistencia simple y aislada.** Los datos se guardan en un archivo SQLite con `sqlite3` estándar, sin ORM. Solo un módulo accede a él, y los tests usan una base temporal.

6. **Código en inglés, mensajes en español.** Identificadores, archivos y rutas de la API en inglés; todo texto que lea el usuario, incluidos los errores, en español.
