# Bitácora de la Sesión 07 — Especificación OpenAPI (Swagger) y ReDoc

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu contrato OpenAPI se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[- **Cuaderno ejecutado:** [==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. OpenAPI responde con metadatos
✅ 02. Swagger UI está disponible
✅ 03. ReDoc está disponible
✅ 04. El endpoint documentado responde
------------------------------------------------------------------------------]
```

## 2. Criterios de aceptación

- [X] OpenAPI responde con metadatos → HTTP 200
- [X] Swagger UI está disponible → HTTP 200
- [X] ReDoc está disponible → HTTP 200
- [X] El endpoint documentado responde → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	Desarrollo de una API REST utilizando FastAPI y Pydantic en Google Colab. La aplicación debe generar automáticamente la documentación OpenAPI 3.1.0 y exponer Swagger UI y ReDoc. El archivo principal es app.py y debe cumplir las validaciones del verificador del curso DAB-2201|
| **Rol** |Actuar como desarrollador backend especializado en FastAPI, diseñando una API documentada cuyo contrato OpenAPI refleje exactamente el comportamiento real de los endpoints.|
| **Especificación** | Crear una aplicación llamada Biblioteca API, versión 1.0.0, con descripción. Implementar el endpoint GET /api/libros que responda HTTP 200 con {"libros": []}. Definir el modelo Pydantic Libro para que aparezca documentado en components.schemas. Garantizar que /openapi.json, /docs y /redoc respondan correctamente. |
| **Output** | 	Archivo app.py funcional que genere automáticamente la especificación OpenAPI, incluya el esquema Libro en la documentación y permita superar los 4 casos de verificación del laboratorio.|

### Prompt que utilicé

```text
[ app.py
Archivo principal de la implementación.


%%writefile app.py
from typing import List

from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(
    title="Biblioteca API",
    version="1.0.0",
    description="API de libros del curso DAB-2201"
)

class Libro(BaseModel):
    id: int
    titulo: str
    autor: str

class ListaLibrosResponse(BaseModel):
    libros: List[Libro]

@app.get(
    "/api/libros",
    tags=["libros"],
    response_model=ListaLibrosResponse
)
def listar_libros():
    return {"libros": []}
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura sencilla basada en FastAPI con modelos Pydantic para representar los datos y definir las respuestas de la API. Separé el modelo Libro del modelo de respuesta ListaLibrosResponse para que la documentación OpenAPI mostrara claramente el esquema de los recursos y la estructura de las respuestas. Esta organización facilita la lectura del código, su mantenimiento y la generación automática de la documentación.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé la estructura de los datos mediante los modelos Pydantic, asegurando que los campos de un libro tuvieran los tipos correctos antes de ser procesados. También validé que el endpoint devolviera una respuesta con el formato esperado. La lógica de negocio se dejó fuera de este laboratorio, ya que el objetivo principal era documentar correctamente la API y generar el contrato OpenAPI; por ello, el endpoint únicamente devuelve una lista vacía de libros.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Si otro equipo fuera a consumir la API, agregaría ejemplos de solicitudes y respuestas, códigos de error documentados, descripciones más detalladas de los campos y versionamiento de la API. También implementaría persistencia de datos en una base de datos y endpoints adicionales para crear, consultar, actualizar y eliminar libros, garantizando una integración más completa y fácil de utilizar por otros desarrolladores.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = Durante el desarrollo del laboratorio no se presentaron errores críticos en la verificación final, ya que la aplicación cumplió correctamente con los requisitos establecidos. Sin embargo, uno de los aspectos que requirió mayor atención fue asegurar que el modelo Libro apareciera dentro de la documentación OpenAPI generada automáticamente por FastAPI
- ¿Qué aprendiste al corregirlo? = 
Aprendí que FastAPI genera la documentación OpenAPI a partir de los modelos de Pydantic y de las anotaciones de tipos utilizadas en los endpoints. También comprendí la importancia de definir correctamente los modelos de respuesta mediante response_model, ya que esto permite que Swagger UI y ReDoc documenten con precisión el comportamiento real de la API.
Además, observé que la documentación automática es una herramienta muy útil porque mantiene sincronizado el contrato de la API con la implementación del código, reduciendo errores y facilitando el trabajo de los consumidores de la API

- ¿Qué harías distinto la próxima vez? = = La próxima vez añadiría más ejemplos y descripciones a los modelos y endpoints para que la documentación generada sea aún más clara para otros desarrolladores. También incorporaría más rutas de prueba y validaciones adicionales para aprovechar mejor las capacidades de OpenAPI y garantizar que la API sea escalable y fácil de mantener conforme crezca el proyecto

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion07/sesion07_laboratorio.ipynb)]
- **Cuaderno ejecutado:** [==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. OpenAPI responde con metadatos
✅ 02. Swagger UI está disponible
✅ 03. ReDoc está disponible
✅ 04. El endpoint documentado responde
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion07.html

---
**Firma digital:** sancheznaranjoyairchayanne-design
