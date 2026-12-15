# Bitácora de la Sesión 03 — Headers, Content-Type y Negociación de Contenido

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Santoyo Sanchez]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [10/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu API negociará el formato exactamente así

> ==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. POST válido en JSON
✅ 02. POST en texto plano se rechaza con 415
✅ 03. GET que pide XML se rechaza con 406
✅ 04. GET que acepta JSON responde 200
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!

```text
[La API debe validar correctamente los encabezados HTTP relacionados con la negociación de contenido y responder con los códigos de estado apropiados según el tipo de contenido enviado o solicitado por el cliente.
- 
La implementación validó correctamente los encabezados Content-Type y Accept. Las solicitudes con contenido JSON fueron aceptadas, mientras que aquellas con formatos no soportados fueron rechazadas utilizando los códigos HTTP correspondientes.
]
```

## 2. Criterios de aceptación

- [X] POST válido en JSON → HTTP 201
- [X] POST en texto plano se rechaza con 415 → HTTP 415
- [X] GET que pide XML se rechaza con 406 → HTTP 406
- [X] GET que acepta JSON responde 200 → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando FastAPI y Python 3.x en Google Colab, con control de versiones mediante GitHub. |
| **Rol** | La IA actuó como asesor técnico especializado en el diseño de APIs REST y validación de protocolos HTTP. |
| **Especificación** | Implementar validaciones para los encabezados HTTP Content-Type y Accept, aceptando únicamente JSON y devolviendo códigos HTTP 201, 200, 406 y 415 según corresponda. |
| **Output** | API funcional con negociación de contenido y respuestas alineadas con las buenas prácticas REST. |

### Prompt que utilicé

```text
Actúa como un desarrollador backend experto en FastAPI. Implementa una API REST que valide los encabezados Content-Type y Accept. Debe aceptar únicamente solicitudes JSON, rechazar formatos no soportados con código 415 y responder con 406 cuando el cliente solicite un formato que la API no pueda producir. Implementa las respuestas siguiendo las buenas prácticas HTTP."


%%writefile app.py

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from pydantic import BaseModel

app = FastAPI(title="API Libros")

libros = []


class Libro(BaseModel):
    titulo: str
    anio: int


@app.middleware("http")
async def negociar(request: Request, call_next):

    if request.url.path == "/api/libros" and request.method == "POST":
        tipo = request.headers.get("content-type", "").split(";")[0]

        if tipo != "application/json":
            return JSONResponse(
                {"detail": "Usa JSON"},
                status_code=415
            )

    if request.url.path == "/api/libros" and request.method == "GET":
        accept = request.headers.get("accept", "*/*")

        if "application/xml" in accept and "application/json" not in accept:
            return JSONResponse(
                {"detail": "No aceptable"},
                status_code=406
            )

    return await call_next(request)


@app.post("/api/libros", status_code=201)
async def crear_libro(libro: Libro):

    nuevo = {
        "id": len(libros) + 1,
        "titulo": libro.titulo,
        "anio": libro.anio
    }

    libros.append(nuevo)
    return nuevo


@app.get("/api/libros")
async def listar_libros():
    return libros

     
Overwriting app.py
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Se utilizó una API sencilla basada en FastAPI con validación explícita de encabezados HTTP. Esta estructura permite comprender claramente el funcionamiento de la negociación de contenido sin agregar complejidad innecesaria relacionada con bases de datos o autenticación.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API se validaron los encabezados Content-Type y Accept, asegurando que únicamente se procesaran solicitudes compatibles con JSON. La lógica de negocio se enfocó exclusivamente en procesar y devolver información cuando las condiciones de los encabezados eran válidas.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Agregaría soporte para más formatos de respuesta, como XML, implementaría versionado de la API, generaría documentación adicional mediante OpenAPI y establecería estándares uniformes para el manejo de errores.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = Inicialmente falló la prueba relacionada con el encabezado Accept, ya que la API respondía con un error genérico en lugar del código HTTP 406 requerido
- ¿Qué aprendiste al corregirlo? = 
Aprendí la diferencia entre la validación del contenido enviado por el cliente (Content-Type) y la validación del contenido solicitado por el cliente (Accept). También comprendí la importancia de utilizar los códigos HTTP adecuados para cada situación.
- ¿Qué harías distinto la próxima vez? = Definiría desde el inicio las reglas de negociación de contenido y los códigos de error esperados antes de implementar los endpoints, reduciendo el tiempo de depuración.

> 

## 6. Evidencia

- **Commit:** [https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion03/sesion03_laboratorio.ipynb]
- **Cuaderno ejecutado:==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. POST válido en JSON
✅ 02. POST en texto plano se rechaza con 415
✅ 03. GET que pide XML se rechaza con 406
✅ 04. GET que acepta JSON responde 200
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!
  <img width="626" height="167" alt="image" src="https://github.com/user-attachments/assets/19ca703f-8363-4f49-a899-35df66c35f52" />

- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion03.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
