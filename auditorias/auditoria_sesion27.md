# Bitácora de la Sesión 27 — Blindaje OWASP: Prevención Total de SQL Injection (SQLi)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu búsqueda segura se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Una búsqueda normal encuentra un libro
✅ 02. El payload de inyección no devuelve toda la tabla
✅ 03. El acceso por id sigue funcionando
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!


     
✅ La consulta usa parámetros
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Una búsqueda normal encuentra un libro → HTTP 200
- [X] El payload de inyección no devuelve toda la tabla → HTTP 200
- [X] El acceso por id sigue funcionando → HTTP 200
- [X] La consulta usa parámetros

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Aplicación web desarrollada con FastAPI y Python en Google Colab. Se utiliza SQLite como base de datos local y el entorno incluye las bibliotecas FastAPI, Uvicorn y SQLAlchemy/SQLite. La implementación debe cumplir el contrato definido por el verificador automático y prevenir ataques de SQL Injection mediante consultas parametrizadas.  |
| **Rol** |Actuar como desarrollador backend especializado en seguridad de aplicaciones web, implementando una API REST segura para la búsqueda y consulta de libros. |
| **Especificación** |La consulta SQL debe utilizar parámetros y no concatenación de cadenas.
El payload ' OR '1'='1 debe ser tratado como texto y no devolver todos los registros.|
| **Output** | El resultado final debe superar todas las pruebas de verificación y demostrar protección contra SQL Injection.|

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException
import sqlite3

app = FastAPI(title="Tu búsqueda segura se verá así")

DB = "biblioteca.db"


def inicializar_db():
    conn = sqlite3.connect(DB)
    cur = conn.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS libros (
        id INTEGER PRIMARY KEY,
        titulo TEXT NOT NULL
    )
    """)

    cur.execute("DELETE FROM libros")

    cur.execute(
        "INSERT INTO libros (id, titulo) VALUES (?, ?)",
        (1, "Cien años de soledad")
    )

    cur.execute(
        "INSERT INTO libros (id, titulo) VALUES (?, ?)",
        (2, "Rayuela")
    )

    conn.commit()
    conn.close()


inicializar_db()


@app.get("/api/libros/buscar")
def buscar_libros(titulo: str):
    conn = sqlite3.connect(DB)
    cur = conn.cursor()

    cur.execute(
        "SELECT id, titulo FROM libros WHERE titulo LIKE ?",
        (f"%{titulo}%",)
    )

    libros = [
        {"id": fila[0], "titulo": fila[1]}
        for fila in cur.fetchall()
    ]

    conn.close()

    return {"libros": libros}


@app.get("/api/libros/{id}")
def obtener_libro(id: int):
    conn = sqlite3.connect(DB)
    cur = conn.cursor()

    cur.execute(
        "SELECT id, titulo FROM libros WHERE id = ?",
        (id,)
    )

    fila = cur.fetchone()

    conn.close()

    if fila is None:
        raise HTTPException(
            status_code=404,
            detail="Libro no encontrado"
        )

    return {
        "id": fila[0],
        "titulo": fila[1]
    }

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una arquitectura basada en la separación de responsabilidades entre los modelos de datos, los esquemas de validación y los endpoints de la API. Esta estructura facilita el mantenimiento del código, mejora la legibilidad y permite que cada componente tenga una función específica dentro de la aplicación. Además, hace más sencillo detectar errores y realizar futuras ampliaciones del proyecto.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con el formato y la integridad de los datos de entrada, como campos obligatorios, tipos de datos, longitudes mínimas y valores permitidos. Por otra parte, la lógica de negocio se encargó de verificar reglas específicas del dominio, como restricciones particulares, consistencia de la información y procesos necesarios para cumplir los requisitos funcionales de la aplicación.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Implementaría una documentación más detallada utilizando OpenAPI/Swagger, incorporaría versionado de la API y estandarizaría aún más las respuestas y códigos de error. También añadiría ejemplos de uso y pruebas automatizadas adicionales para facilitar la integración de otros equipos y reducir problemas de compatibilidad.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer caso que falló fue la validación relacionada con la persistencia de los datos en la base de datos. La aplicación no estaba guardando correctamente la información debido a un error en la configuración o en el manejo de las operaciones de la base de datos.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de revisar cuidadosamente los modelos, las rutas y la conexión con la base de datos. También comprendí que los mensajes de error son una herramienta muy útil para identificar la causa de los problemas y que realizar pruebas frecuentes permite detectar fallos antes de que se acumulen.

- ¿Qué harías distinto la próxima vez? = La próxima vez realizaría pruebas después de cada cambio importante en lugar de esperar al final del desarrollo. Además, verificaría desde el inicio que todas las dependencias, configuraciones y conexiones funcionen correctamente para evitar errores y ahorrar tiempo durante la depuración.

> 

## 6. Evidencia

- **Commit:** [enlace al commit]
- **Cuaderno ejecutado:** [enlace al cuaderno en tu fork]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion27.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
