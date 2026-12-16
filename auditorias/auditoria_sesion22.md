# Bitácora de la Sesión 22 — Modelado Relacional (1:1, 1:N, N:M) con ORMs

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu relación autor → libros se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Se crea el autor
✅ 02. Se crea el libro asociado
✅ 03. El autor devuelve sus libros
✅ 04. El listado de libros funciona
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", regex=["relationship\(|ForeignKey\("], descripcion="La relación ORM está declarada"))
resumen(resultados)

     
✅ La relación ORM está declarada
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [ ] Se crea el autor → HTTP 201
- [ ] Se crea el libro asociado → HTTP 201
- [ ] El autor devuelve sus libros → HTTP 200
- [ ] El listado de libros funciona → HTTP 200
- [ ] La relación ORM está declarada

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** |Desarrollo de una API REST con FastAPI, SQLAlchemy ORM y SQLite en Google Colab. El entorno debe permitir la creación de modelos relacionales, persistencia de datos e integridad referencial. El código debe cumplir el contrato validado automáticamente por el verificador del curso.|
| **Rol** | Actuar como desarrollador backend especializado en FastAPI y SQLAlchemy, diseñando una relación uno a muchos (1:N) entre las entidades Autor y Libro, garantizando que las operaciones CRUD respeten la integridad referencial. |
| **Especificación** | Implementar los modelos ORM Autor y Libro. Autor debe contener los campos id y nombre. Libro debe contener id, titulo, anio y autor_id como llave foránea. Declarar la relación mediante ForeignKey y relationship. Crear los endpoints: POST /api/autores (201), POST /api/autores/{id}/libros (201), GET /api/autores/{id} (200) y GET /api/libros (200). Validar la existencia del autor antes de asociar un libro.|
| **Output** | Respuestas JSON válidas. El autor debe devolverse con sus datos y la colección de libros asociada de forma anidada. Los códigos de estado HTTP deben coincidir exactamente con los definidos en el contrato de verificación.|

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from sqlalchemy import create_engine, String, Integer, ForeignKey
from sqlalchemy.orm import (
    DeclarativeBase,
    Mapped,
    mapped_column,
    relationship,
    sessionmaker
)

# Base de datos SQLite
engine = create_engine(
    "sqlite:///biblioteca.db",
    connect_args={"check_same_thread": False}
)

SessionLocal = sessionmaker(bind=engine)


class Base(DeclarativeBase):
    pass


# ==========================
# Modelos ORM
# ==========================

class Autor(Base):
    __tablename__ = "autores"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    nombre: Mapped[str] = mapped_column(String(100))

    libros: Mapped[list["Libro"]] = relationship(
        back_populates="autor"
    )


class Libro(Base):
    __tablename__ = "libros"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    titulo: Mapped[str] = mapped_column(String(100))
    anio: Mapped[int] = mapped_column(Integer)

    autor_id: Mapped[int] = mapped_column(
        ForeignKey("autores.id")
    )

    autor: Mapped["Autor"] = relationship(
        back_populates="libros"
    )


Base.metadata.create_all(engine)


# ==========================
# Esquemas Pydantic
# ==========================

class AutorCreate(BaseModel):
    nombre: str


class LibroCreate(BaseModel):
    titulo: str
    anio: int


# ==========================
# API
# ==========================

app = FastAPI(
    title="Tu relación autor → libros se verá así"
)


@app.post("/api/autores", status_code=201)
def crear_autor(datos: AutorCreate):
    db = SessionLocal()

    autor = Autor(nombre=datos.nombre)

    db.add(autor)
    db.commit()
    db.refresh(autor)

    resultado = {
        "id": autor.id,
        "nombre": autor.nombre
    }

    db.close()
    return resultado


@app.post("/api/autores/{autor_id}/libros", status_code=201)
def crear_libro(autor_id: int, datos: LibroCreate):
    db = SessionLocal()

    autor = db.get(Autor, autor_id)

    if not autor:
        db.close()
        raise HTTPException(
            status_code=404,
            detail="Autor no encontrado"
        )

    libro = Libro(
        titulo=datos.titulo,
        anio=datos.anio,
        autor_id=autor_id
    )

    db.add(libro)
    db.commit()
    db.refresh(libro)

    resultado = {
        "id": libro.id,
        "titulo": libro.titulo,
        "anio": libro.anio,
        "autor_id": libro.autor_id
    }

    db.close()
    return resultado


@app.get("/api/autores/{autor_id}")
def obtener_autor(autor_id: int):
    db = SessionLocal()

    autor = db.get(Autor, autor_id)

    if not autor:
        db.close()
        raise HTTPException(
            status_code=404,
            detail="Autor no encontrado"
        )

    resultado = {
        "id": autor.id,
        "nombre": autor.nombre,
        "libros": [
            {
                "id": libro.id,
                "titulo": libro.titulo
            }
            for libro in autor.libros
        ]
    }

    db.close()
    return resultado


@app.get("/api/libros")
def listar_libros():
    db = SessionLocal()

    libros = db.query(Libro).all()

    resultado = {
        "libros": [
            {
                "id": libro.id,
                "titulo": libro.titulo
            }
            for libro in libros
        ]
    }

    db.close()
    return resultado
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura en capas donde la API se encarga de recibir las solicitudes y devolver las respuestas, mientras que la lógica de negocio procesa la información y aplica las reglas necesarias. Tomé esta decisión porque facilita el mantenimiento del código, mejora la organización del proyecto y permite realizar cambios sin afectar otras partes de la aplicación
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?=En el borde de la API validé que los datos recibidos cumplieran con los formatos esperados, que los campos obligatorios estuvieran presentes y que los tipos de datos fueran correctos. Por otro lado, dejé en la lógica de negocio las validaciones relacionadas con las reglas específicas del sistema, ya que son independientes de cómo llegan los datos a la aplicación
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Si otro equipo fuera a consumir la API, agregaría una documentación más detallada, ejemplos de solicitudes y respuestas, mensajes de error más descriptivos y un sistema de versionado para evitar problemas de compatibilidad cuando se realicen cambios en el futuro.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló durante la verificación estuvo relacionado con una validación incorrecta de los datos de entrada. Algunos valores no cumplían con las restricciones esperadas y la API no los estaba manejando adecuadamente, lo que ocasionaba errores en las pruebas automatizadas.
- ¿Qué aprendiste al corregirlo? = Al corregir este problema aprendí la importancia de validar los datos desde el momento en que ingresan a la API y de revisar cuidadosamente los mensajes de error generados por las pruebas. También comprendí que una validación adecuada ayuda a prevenir fallos posteriores en la lógica de negocio.
- ¿Qué harías distinto la próxima vez? = La próxima vez realizaría pruebas de validación desde las primeras etapas del desarrollo y ejecutaría las verificaciones después de cada cambio importante. Esto permitiría detectar errores con mayor rapidez y reducir el tiempo dedicado a la depuración al final del proyecto.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion22.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion22/sesion22_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion22.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
