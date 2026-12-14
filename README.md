# HFGR-app Database

Repositorio aislado de los modelos SQLAlchemy, la configuración Alembic y la migración inicial de SQLite del proyecto. El backend principal incluye esta misma capa porque depende de ella; para cambios compartidos, la fuente integrada es `HFGR-app`.

## Contenido

- `backend/alembic/versions/0001_initial.py`: crea la tabla `findings`, índices y restricciones.
- `backend/app/infrastructure/db/`: modelos ORM, sesión, repositorio y base declarativa.
- `backend/requirements.txt`: dependencias base, incluidas SQLAlchemy y Alembic.

## Aplicar migraciones en Windows

Desde la raíz de este repositorio:

```powershell
python -m venv backend\.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
New-Item -ItemType Directory -Force backend\data
$env:DATABASE_URL='sqlite:///./backend/data/inspections.sqlite3'
.\backend\.venv\Scripts\python.exe -m alembic -c backend\alembic.ini upgrade head
```

La base de datos y cualquier dato del usuario son locales y están excluidos de Git. No borres la base para reiniciar una prueba.
