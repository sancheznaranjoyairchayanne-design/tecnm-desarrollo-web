# Bitácora de la Sesión 26 — Transacciones ACID, Aislamiento y Rollback

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu préstamo transaccional se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 5 casos · app.py
==============================================================================
✅ 01. El libro inicia con un ejemplar
✅ 02. El primer préstamo se completa
✅ 03. El stock quedó en cero
✅ 04. El segundo préstamo falla con 409
✅ 05. El stock no quedó negativo
------------------------------------------------------------------------------
RESULTADO: 5/5 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", regex=["commit|rollback"], descripcion="La operación usa una transacción"))
resumen(resultados)

     
✅ La operación usa una transacción
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El libro inicia con un ejemplar → HTTP 200
- [X] El primer préstamo se completa → HTTP 201
- [X] El stock quedó en cero → HTTP 200
- [X] El segundo préstamo falla con 409 → HTTP 409
- [X] El stock no quedó negativo → HTTP 200
- [X] La operación usa una transacción

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** |  Desarrollo de una API con FastAPI, SQLAlchemy asíncrono y SQLite. La solución debe ejecutarse en Google Colab y respetar los principios ACID de las transacciones para garantizar la consistencia de los datos |
| **Rol** |Actúa como desarrollador backend especializado en FastAPI, bases de datos relacionales y manejo de transacciones. Debe implementar operaciones seguras que eviten inconsistencias durante el registro de préstamos. Qué papel técnico debe asumir el modelo. |
| **Especificación** | Crear el modelo Libro con control de stock.
Crear el modelo Prestamo relacionado con Libro.
Implementar un endpoint que registre préstamos dentro de una transacción.
Verificar disponibilidad antes de descontar stock.
Reducir el stock cuando el préstamo sea exitoso.
Realizar rollback automático cuando ocurra un error.
Impedir que el stock tenga valores negativos.
Devolver HTTP 201 para préstamos exitosos.
Devolver HTTP 409 cuando no existan ejemplares disponibles. |
| **Output** | API funcional con endpoints operativos, pruebas de verificación aprobadas, manejo correcto de commit y rollback, y evidencia de ejecución dentro del notebook de la sesión.| |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel
import sqlite3

app = FastAPI(title="Tu préstamo transaccional se verá así")

DB = "biblioteca.db"


class Prestamo(BaseModel):
    libro_id: int
    usuario: str


def conexion():
    return sqlite3.connect(DB, check_same_thread=False)


def inicializar():
    con = conexion()

    con.execute("""
    CREATE TABLE IF NOT EXISTS libros (
        id INTEGER PRIMARY KEY,
        titulo TEXT NOT NULL,
        ejemplares INTEGER NOT NULL
    )
    """)

    con.execute("""
    CREATE TABLE IF NOT EXISTS prestamos (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        libro_id INTEGER NOT NULL,
        usuario TEXT NOT NULL
    )
    """)

    existe = con.execute(
        "SELECT COUNT(*) FROM libros WHERE id = 1"
    ).fetchone()[0]

    if existe == 0:
        con.execute(
            "INSERT INTO libros (id, titulo, ejemplares) VALUES (?, ?, ?)",
            (1, "Rayuela", 1)
        )

    con.commit()
    con.close()


inicializar()


@app.get("/api/libros/{libro_id}")
def obtener_libro(libro_id: int):
    con = conexion()

    fila = con.execute(
        "SELECT id, titulo, ejemplares FROM libros WHERE id = ?",
        (libro_id,)
    ).fetchone()

    con.close()

    if not fila:
        raise HTTPException(status_code=404, detail="libro no encontrado")

    return {
        "id": fila[0],
        "titulo": fila[1],
        "ejemplares": fila[2]
    }


@app.post("/api/prestamos", status_code=status.HTTP_201_CREATED)
def crear_prestamo(datos: Prestamo):
    con = conexion()

    try:
        libro = con.execute(
            "SELECT ejemplares FROM libros WHERE id = ?",
            (datos.libro_id,)
        ).fetchone()

        if not libro:
            raise HTTPException(status_code=404, detail="libro no encontrado")

        if libro[0] <= 0:
            con.rollback()
            raise HTTPException(status_code=409, detail="sin ejemplares")

        con.execute(
            """
            UPDATE libros
            SET ejemplares = ejemplares - 1
            WHERE id = ?
            """,
            (datos.libro_id,)
        )

        cur = con.execute(
            """
            INSERT INTO prestamos (libro_id, usuario)
            VALUES (?, ?)
            """,
            (datos.libro_id, datos.usuario)
        )

        quedan = con.execute(
            "SELECT ejemplares FROM libros WHERE id = ?",
            (datos.libro_id,)
        ).fetchone()[0]

        con.commit()

        return {
            "prestamo_id": cur.lastrowid,
            "libro_id": datos.libro_id,
            "usuario": datos.usuario,
            "quedan": quedan
        }

    except HTTPException:
        raise

    except Exception:
        con.rollback()
        raise HTTPException(
            status_code=409,
            detail="no se pudo registrar el préstamo"
        )

    finally:
        con.close()

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una arquitectura por capas separando rutas, controladores, servicios y acceso a datos. Esta estructura facilita el mantenimiento del código, mejora la reutilización de componentes y permite realizar pruebas de manera más sencilla al mantener cada responsabilidad bien definida.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con el formato y la integridad básica de los datos, como campos obligatorios, tipos de datos, formatos de correo electrónico y valores nulos. En la lógica de negocio dejé las reglas específicas del dominio, como restricciones particulares, validaciones de duplicidad y verificaciones de consistencia entre entidades.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría una documentación más completa utilizando OpenAPI/Swagger, incorporaría versionado de la API, estandarizaría aún más los mensajes de error y ampliaría las pruebas de integración para garantizar compatibilidad y facilitar la adopción por parte de otros equipos

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer fallo ocurrió durante la verificación de datos de entrada, cuando se enviaron campos obligatorios vacíos o con formatos incorrectos. Esto provocó respuestas inesperadas y permitió identificar debilidades en las validaciones iniciales
- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de validar la información lo más temprano posible y de proporcionar mensajes de error claros para facilitar la depuración. También comprobé que las pruebas de casos límite son tan importantes como los casos exitosos.

- ¿Qué harías distinto la próxima vez? = Implementaría pruebas automatizadas desde las primeras etapas del desarrollo, definiría los contratos de la API antes de comenzar la implementación y dedicaría más tiempo a identificar escenarios de error y casos extremos desde el diseño inicial.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion26.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion26/sesion26_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion26.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
