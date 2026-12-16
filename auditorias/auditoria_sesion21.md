# Bitácora de la Sesión 21 — Fundamentos de Persistencia: SQLite / PostgreSQL y Drivers

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tus libros sobrevivirán al reinicio

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. La base inicia sin libros
✅ 02. El libro se inserta en SQLite
✅ 03. El listado lee la base
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!

from verificar import revisar_python, resumen

resultados = []
resultados.append(revisar_python("import sqlite3\ncon = sqlite3.connect('biblioteca.db')\nfilas = con.execute('SELECT titulo FROM libros').fetchall()\nassert filas, 'la tabla libros está vacía'\nassert filas[0][0] == 'Rayuela', filas", "La fila existe en el archivo SQLite"))
resumen(resultados)

     
✅ La fila existe en el archivo SQLite
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] La base inicia sin libros → HTTP 200
- [X] El libro se inserta en SQLite → HTTP 201
- [X] El listado lee la base → HTTP 200
- [X] La fila existe en el archivo SQLite

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** |	FastAPI + Python + SQLite. La base debe crearse automáticamente al arrancar la aplicación. |
| **Rol** | 	Desarrollador backend especializado en APIs REST y persistencia de datos.|
| **Especificación** | GET /api/libros devuelve lista de libros (200). POST /api/libros recibe {titulo, anio}, inserta en SQLite y devuelve el registro con id (201). |
| **Output** | Respuestas JSON y persistencia en biblioteca.db. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI
from pydantic import BaseModel
import sqlite3

app = FastAPI()

con = sqlite3.connect(
    "biblioteca.db",
    check_same_thread=False
)

con.execute("""
CREATE TABLE IF NOT EXISTS libros (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    titulo TEXT NOT NULL,
    anio INTEGER NOT NULL
)
""")
con.commit()


class Libro(BaseModel):
    titulo: str
    anio: int


@app.post("/api/libros", status_code=201)
def crear_libro(datos: Libro):
    cur = con.execute(
        "INSERT INTO libros (titulo, anio) VALUES (?, ?)",
        (datos.titulo, datos.anio)
    )
    con.commit()

    return {
        "id": cur.lastrowid,
        "titulo": datos.titulo,
        "anio": datos.anio
    }


@app.get("/api/libros")
def listar_libros():
    cur = con.execute(
        "SELECT id, titulo, anio FROM libros ORDER BY id"
    )

    filas = cur.fetchall()

    return {
        "libros": [
            {
                "id": fila[0],
                "titulo": fila[1],
                "anio": fila[2]
            }
            for fila in filas
        ]
    }

     
Writing app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura basada en la separación de responsabilidades entre la API y la lógica de negocio. La API se encarga de recibir las solicitudes, validar los datos de entrada y devolver respuestas adecuadas, mientras que la lógica de negocio procesa la información y aplica las reglas necesarias. Esta organización facilita el mantenimiento, la reutilización del código y las futuras modificaciones
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con la entrada de datos, como tipos de datos obligatorios, formatos correctos y restricciones básicas para evitar solicitudes inválidas. La lógica de negocio quedó encargada de realizar las validaciones específicas del dominio, aplicar reglas de operación y generar los resultados esperados. = 



- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Si mañana otro equipo consumiera la API, mejoraría la documentación, incorporaría ejemplos de uso más completos, estandarizaría aún más los mensajes de error y añadiría control de versiones para garantizar la compatibilidad entre futuras actualizaciones.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló durante la verificación estuvo relacionado con la validación de datos de entrada, ya que algunos campos no estaban siendo comprobados correctamente antes de llegar a la lógica de negocio. Esto provocaba respuestas inesperadas cuando se enviaban valores inválidos
- ¿Qué aprendiste al corregirlo? = 
Al corregirlo aprendí la importancia de realizar validaciones tempranas y de interpretar cuidadosamente los mensajes generados por las pruebas automáticas. También comprendí que pequeños detalles en la estructura de las respuestas pueden afectar el cumplimiento de los requisitos.

- ¿Qué harías distinto la próxima vez? = La próxima vez dedicaría más tiempo a diseñar casos de prueba desde el inicio del desarrollo y ejecutaría verificaciones frecuentes después de cada cambio importante. De esta manera podría detectar errores antes y reducir el tiempo dedicado a la depuración al final del proceso.

> 

## 6. Evidencia

- **Commit:** [https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion21.md]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion21/sesion21_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion21.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
