# Bitácora de la Sesión 08 — Respuestas Semánticas y Excepciones HTTP Personalizadas

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]



---

## 1. Resultado al que llegué

**Resultado esperado:** Tus errores se verán exactamente así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Un libro existente responde 200
✅ 02. Un libro inexistente responde 404 con sobre de error
✅ 03. Los datos inválidos responden 422 con sobre de error
✅ 04. Un libro válido sigue respondiendo 201
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Un libro existente responde 200 → HTTP 200
- [X] Un libro inexistente responde 404 con sobre de error → HTTP 404
- [X] Los datos inválidos responden 422 con sobre de error → HTTP 422
- [X] Un libro válido sigue respondiendo 201 → HTTP 201

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando FastAPI y Pydantic en un entorno Google Colab proporcionado por la asignatura DAB-2201. La solución debe cumplir estrictamente con el contrato definido por el verificador automático. No se permite devolver errores internos (HTTP 500) en los casos evaluados. Los errores deben responder mediante un formato JSON uniforme. |
| **Rol** | 	Actuar como desarrollador backend especializado en FastAPI, responsable de diseñar una API que implemente manejo de excepciones personalizadas, validación de datos y respuestas HTTP semánticas, manteniendo un contrato consistente para clientes y frontend.|
| **Especificación** | Implementar las rutas indicadas en el laboratorio utilizando FastAPI. Aplicar validaciones mediante Pydantic y parámetros tipados. Gestionar excepciones mediante manejadores personalizados que devuelvan respuestas JSON consistentes. Respetar los códigos HTTP apropiados (200, 201, 400, 404, 422, etc.) según cada caso definido por el contrato y evitar respuestas HTTP 500 durante las pruebas automatizadas.|
| **Output** | Código Python completo para ejecutar en Google Colab, incluyendo definiciones de modelos Pydantic, endpoints FastAPI, excepciones personalizadas, manejadores de errores y respuestas JSON con la estructura exacta exigida por el verificador automático. El resultado debe ser funcional, ejecutable y compatible con las pruebas del laboratorio.|

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from pydantic import BaseModel, Field

app = FastAPI(title="Tus errores se verán exactamente así")

libros = {
    1: {
        "id": 1,
        "titulo": "Rayuela",
        "anio": 1963
    }
}


class LibroCreate(BaseModel):
    titulo: str = Field(..., min_length=1)
    anio: int | None = None


class LibroNoEncontrado(Exception):
    def __init__(self, libro_id: int):
        self.libro_id = libro_id


@app.exception_handler(LibroNoEncontrado)
async def libro_no_encontrado_handler(request: Request, exc: LibroNoEncontrado):
    return JSONResponse(
        status_code=404,
        content={
            "error": {
                "codigo": "NO_ENCONTRADO",
                "mensaje": f"El libro {exc.libro_id} no existe"
            }
        }
    )


@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(
        status_code=422,
        content={
            "error": {
                "codigo": "VALIDACION",
                "mensaje": "Revisa los datos enviados"
            }
        }
    )


@app.get("/api/libros/{libro_id}")
def obtener_libro(libro_id: int):
    if libro_id not in libros:
        raise LibroNoEncontrado(libro_id)
    return libros[libro_id]


@app.post("/api/libros", status_code=status.HTTP_201_CREATED)
def crear_libro(libro: LibroCreate):
    nuevo_id = max(libros.keys()) + 1

    nuevo_libro = {
        "id": nuevo_id,
        "titulo": libro.titulo,
        "anio": libro.anio
    }

    libros[nuevo_id] = nuevo_libro
    return nuevo_libro
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura dividida en capas, separando claramente los modelos de datos, los endpoints de la API y la lógica de negocio. Esta organización me permitió mantener el código más ordenado, facilitar las pruebas y hacer que cada componente tuviera una responsabilidad específica.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé los tipos de datos, los campos obligatorios y los formatos de entrada mediante modelos de validación. En la lógica de negocio dejé las reglas relacionadas con el procesamiento de la información, las condiciones específicas del sistema y las verificaciones que dependen del estado de los datos.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Mejoraría la documentación de los endpoints, añadiría ejemplos más completos de solicitudes y respuestas, incorporaría versionado en la API y estandarizaría aún más los mensajes de error para facilitar la integración con otros sistemas.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló fue una validación relacionada con los datos de entrada, ya que algunos campos no cumplían con el formato esperado o no estaban siendo verificados correctamente antes de procesarse.
- ¿Qué aprendiste al corregirlo? = Aprendí la importancia de validar los datos desde el momento en que llegan a la API. También comprendí que los mensajes de error claros facilitan mucho la identificación y corrección de problemas durante el desarrollo y las pruebas.
- ¿Qué harías distinto la próxima vez? = Implementaría pruebas de validación desde las primeras etapas del desarrollo, revisaría más casos límite antes de ejecutar el verificador y documentaría las reglas de validación para evitar errores similares en futuras implementaciones.

> 

## 6. Evidencia

Commit: https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion08/sesion08_laboratorio.ipynb.
- **Cuaderno ejecutado:** [==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Un libro existente responde 200
✅ 02. Un libro inexistente responde 404 con sobre de error
✅ 03. Los datos inválidos responden 422 con sobre de error
✅ 04. Un libro válido sigue respondiendo 201
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion08.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
