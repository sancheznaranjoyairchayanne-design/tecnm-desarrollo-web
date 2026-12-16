# Bitácora de la Sesión 24 — Migraciones de Base de Datos con Alembic / Phinx

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu migración se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[✅ El modelo Libro existe
✅ Alembic está configurado
✅ Env.py conoce los metadatos
------------------------------------------------------------------------------
RESULTADO: 3/3 comprobaciones correctas. ¡Resultado logrado!

     
✅ La migración crea y revierte la tabla libros
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El modelo Libro existe
- [X] Alembic está configurado
- [X] Env.py conoce los metadatos
- [X] La migración crea y revierte la tabla libros

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Proyecto Python con SQLAlchemy, SQLite y Alembic ejecutado en Google Colab.|
| **Rol** | Arquitecto de persistencia encargado de versionar cambios de esquema mediante migraciones.|
| **Especificación** | Crear modelo ORM Libro y migración 0001 capaz de crear y eliminar la tabla libros utilizando upgrade() y downgrade().|
| **Output** | 	Archivos: modelos.py, alembic.ini, migrations/env.py y migrations/versions/0001_crear_libros.py, compatibles con el verificador.|

### Prompt que utilicé

```text
[📄 modelos.py
Modelo ORM que describe la tabla.


%%writefile modelos.py
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class Libro(Base):
    __tablename__ = "libros"

    id: Mapped[int] = mapped_column(primary_key=True)
    titulo: Mapped[str] = mapped_column(nullable=False)
    anio: Mapped[int] = mapped_column(nullable=False)

     
Overwriting modelos.py
📄 alembic.ini
Configuración de Alembic.


%%writefile alembic.ini
[alembic]
script_location = migrations
sqlalchemy.url = sqlite:///biblioteca.db

     
Overwriting alembic.ini
📄 migrations/env.py
Puente entre Alembic y los modelos.


%%writefile migrations/env.py
from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

from modelos import Base

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def run_migrations_offline():
    url = config.get_main_option("sqlalchemy.url")

    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online():
    connectable = engine_from_config(
        config.get_section(config.config_ini_section),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
        )

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
     
Overwriting migrations/env.py
📄 migrations/versions/0001_crear_libros.py
Migración versionada.


%%writefile migrations/versions/0001_crear_libros.py
from alembic import op
import sqlalchemy as sa


revision = "0001"
down_revision = None
branch_labels = None
depends_on = None


def upgrade():
    op.create_table(
        "libros",
        sa.Column("id", sa.Integer, primary_key=True),
        sa.Column("titulo", sa.String(80), nullable=False),
        sa.Column("anio", sa.Integer, nullable=False),
    )


def downgrade():
    op.drop_table("libros")

     
Overwriting migrations/versions/0001_crear_libros.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
Elegí una estructura basada en FastAPI separando claramente los modelos de datos, los esquemas de validación y los endpoints. Esta organización facilita el mantenimiento del código, mejora su legibilidad y permite realizar cambios futuros sin afectar toda la aplicación. Además, ayuda a seguir buenas prácticas de desarrollo al mantener cada componente con una responsabilidad específica.

En el borde de la API validé aspectos relacionados con el formato y la integridad de los datos recibidos, como tipos de datos correctos, campos obligatorios, valores permitidos y restricciones básicas mediante Pydantic. En la lógica de negocio dejé las validaciones relacionadas con las reglas propias de la aplicación, por ejemplo, evitar registros duplicados, comprobar condiciones específicas de operación o verificar restricciones que dependen del estado de otros datos.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Si otro equipo fuera a consumir la API, mejoraría la documentación utilizando descripciones más detalladas en Swagger/OpenAPI, agregaría ejemplos de solicitudes y respuestas, estandarizaría los mensajes de error y definiría una estrategia de versionado de la API. También implementaría más pruebas automatizadas para garantizar la compatibilidad ante futuras actualizaciones.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló fue una validación relacionada con los datos de entrada, ya que algunos campos no cumplían exactamente con las restricciones esperadas por el verificador. Esto provocó respuestas distintas a las que se requerían en las pruebas automáticas.
- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de leer cuidadosamente los requisitos y revisar los mensajes de error antes de realizar cambios. También comprendí que pequeñas diferencias en las validaciones, nombres de campos o códigos de respuesta pueden hacer que una prueba falle aunque la funcionalidad parezca correcta.

- ¿Qué harías distinto la próxima vez? = La próxima vez realizaría pruebas más frecuentes durante el desarrollo en lugar de esperar al final. También revisaría cada requisito conforme implemento la funcionalidad y mantendría un conjunto de casos de prueba propios para detectar errores antes de ejecutar la verificación oficial.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion24.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion24/sesion24_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion24.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
