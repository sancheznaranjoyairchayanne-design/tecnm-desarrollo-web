# Bitácora de la Sesión 23 — Operaciones CRUD Transaccionales y Async Sessions

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu CRUD asíncrono se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
✅ La persistencia es asíncrona
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", regex=["AsyncSession|async_sessionmaker|aiosqlite"], descripcion="La persistencia es asíncrona"))
resumen(resultados)

     
✅ La persistencia es asíncrona
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!

## 2. Criterios de aceptación

- [X] Crear un libro → HTTP 201
- [X] Listar los libros → HTTP 200
- [X] Actualizar el libro → HTTP 200
- [X] Eliminar el libro → HTTP 204
- [X] El libro eliminado ya no existe → HTTP 404
- [X] La persistencia es asíncrona

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	Desarrollo de una API REST utilizando FastAPI, SQLAlchemy Async y SQLite con el controlador aiosqlite. El entorno de ejecución es Google Colab con Python 3.x. La aplicación debe emplear programación asíncrona mediante async/await, crear automáticamente la base de datos al iniciar y cumplir los códigos HTTP definidos por el contrato de verificación.|
| **Rol** | 	Actuar como desarrollador backend especializado en FastAPI y persistencia de datos asíncrona, diseñando e implementando un CRUD completo para la entidad Libro siguiendo buenas prácticas de manejo de sesiones, transacciones y errores HTTP. |
| **Especificación** | Implementar los endpoints: POST /api/libros para crear libros (201), GET /api/libros para listar libros (200), GET /api/libros/{id} para consultar un libro (200 o 404), PUT /api/libros/{id} para actualizar un libro (200 o 404) y DELETE /api/libros/{id} para eliminar un libro (204 o 404). Utilizar AsyncSession, create_async_engine y sqlite+aiosqlite. Los datos de entrada incluirán titulo y anio. La aplicación deberá devolver respuestas JSON válidas y gestionar correctamente los registros inexistentes mediante HTTP 404. |
| **Output** | Archivo app.py funcional que implemente el CRUD asíncrono completo, genere automáticamente la tabla al iniciar la aplicación y supere todas las pruebas del verificador, incluyendo persistencia asíncrona, respuestas HTTP correctas y operaciones CRUD totalmente funcionales.|

### Prompt que utilicé

```text
📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException, Response, status
from pydantic import BaseModel
from sqlalchemy import Integer, String, select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine
)

app = FastAPI(title="Tu CRUD asíncrono se verá así")

DATABASE_URL = "sqlite+aiosqlite:///./biblioteca.db"

engine = create_async_engine(
    DATABASE_URL,
    echo=False
)

SessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False
)


class Base(DeclarativeBase):
    pass


class Libro(Base):
    __tablename__ = "libros"

    id: Mapped[int] = mapped_column(
        Integer,
        primary_key=True,
        autoincrement=True
    )
    titulo: Mapped[str] = mapped_column(String)
    anio: Mapped[int] = mapped_column(Integer)


class LibroSchema(BaseModel):
    titulo: str
    anio: int


@app.on_event("startup")
async def startup():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)


@app.post("/api/libros", status_code=201)
async def crear_libro(libro: LibroSchema):

    async with SessionLocal() as session:
        nuevo = Libro(
            titulo=libro.titulo,
            anio=libro.anio
        )

        session.add(nuevo)

        await session.commit()
        await session.refresh(nuevo)

        return {
            "id": nuevo.id,
            "titulo": nuevo.titulo,
            "anio": nuevo.anio
        }


@app.get("/api/libros")
async def listar_libros():

    async with SessionLocal() as session:
        resultado = await session.execute(
            select(Libro)
        )

        libros = resultado.scalars().all()

        return {
            "libros": [
                {
                    "id": libro.id,
                    "titulo": libro.titulo,
                    "anio": libro.anio
                }
                for libro in libros
            ]
        }


@app.get("/api/libros/{libro_id}")
async def obtener_libro(libro_id: int):

    async with SessionLocal() as session:
        libro = await session.get(
            Libro,
            libro_id
        )

        if libro is None:
            raise HTTPException(
                status_code=404,
                detail="Libro no encontrado"
            )

        return {
            "id": libro.id,
            "titulo": libro.titulo,
            "anio": libro.anio
        }


@app.put("/api/libros/{libro_id}")
async def actualizar_libro(
    libro_id: int,
    datos: LibroSchema
):

    async with SessionLocal() as session:
        libro = await session.get(
            Libro,
            libro_id
        )

        if libro is None:
            raise HTTPException(
                status_code=404,
                detail="Libro no encontrado"
            )

        libro.titulo = datos.titulo
        libro.anio = datos.anio

        await session.commit()
        await session.refresh(libro)

        return {
            "id": libro.id,
            "titulo": libro.titulo,
            "anio": libro.anio
        }


@app.delete(
    "/api/libros/{libro_id}",
    status_code=204
)
async def eliminar_libro(libro_id: int):

    async with SessionLocal() as session:
        libro = await session.get(
            Libro,
            libro_id
        )

        if libro is None:
            raise HTTPException(
                status_code=404,
                detail="Libro no encontrado"
            )

        await session.delete(libro)
        await session.commit()

        return Response(
            status_code=status.HTTP_204_NO_CONTENT
        )
     
Overwriting app.py
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura sencilla basada en FastAPI, SQLAlchemy asíncrono y SQLite. Separé el modelo de base de datos de los modelos Pydantic para mantener una mejor organización y facilitar la validación de datos. También utilicé rutas independientes para cada operación CRUD porque hacen que la API sea más clara y fácil de mantener.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé que los datos recibidos tuvieran el formato correcto mediante Pydantic, especialmente los campos titulo y anio. La lógica de negocio se encargó de verificar la existencia de un libro antes de actualizarlo o eliminarlo, devolviendo un error 404 cuando el registro no existe.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría documentación más completa utilizando OpenAPI, mensajes de error más detallados y versionado de la API. También implementaría autenticación y pruebas automatizadas para garantizar que futuras modificaciones no afecten a los consumidores externos.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que presentó problemas fue la creación del libro mediante el endpoint POST. La aplicación devolvía un error interno porque la configuración asíncrona de la base de datos requería ajustes para que las sesiones y las operaciones de persistencia funcionaran correctamente
- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de utilizar AsyncSession, await y create_async_engine de forma consistente en toda la aplicación. También comprendí que pequeños detalles en la configuración pueden provocar errores que impiden cumplir el contrato esperado por el verificador.

- ¿Qué harías distinto la próxima vez? = Primero ejecutaría pruebas individuales para cada endpoint antes de correr la verificación completa. Además, revisaría desde el inicio los códigos de respuesta HTTP esperados y activaría registros de depuración para identificar los errores con mayor rapidez.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion23.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion23/sesion23_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion23.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
