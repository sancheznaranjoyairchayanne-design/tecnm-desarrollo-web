# Bitácora de la Sesión 10 — Hito 1: Mock API RESTful con OpenAPI y Validation Harness

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu Mock API del Hito 1 se comportará así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 9 casos · app.py
==============================================================================
✅ 01. Listado inicial vacío
✅ 02. Creación válida
✅ 03. Consulta del libro creado
✅ 04. Actualización del libro
✅ 05. Eliminación del libro
✅ 06. El libro eliminado ya no existe
✅ 07. Validación de datos inválidos
✅ 08. Método no permitido
✅ 09. Contrato OpenAPI disponible
------------------------------------------------------------------------------
RESULTADO: 9/9 casos correctos. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [X] Listado inicial vacío → HTTP 200
- [X] Creación válida → HTTP 201
- [X] Consulta del libro creado → HTTP 200
- [X] Actualización del libro → HTTP 200
- [X] Eliminación del libro → HTTP 204
- [X] El libro eliminado ya no existe → HTTP 404
- [X] Validación de datos inválidos → HTTP 422
- [X] Método no permitido → HTTP 405
- [X] Contrato OpenAPI disponible → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** |	Desarrollo de una Mock API RESTful utilizando FastAPI en Google Colab. El almacenamiento se realiza en memoria mediante estructuras de datos de Python, sin utilizar bases de datos externas. El sistema debe cumplir el contrato definido por la sesión 10 y superar una suite automatizada de validación. |
| **Rol** | Arquitecto Backend especializado en APIs REST, responsable de diseñar e implementar endpoints seguros, consistentes y documentados, siguiendo buenas prácticas de desarrollo web y estándares HTTP.|
| **Especificación** | 	Implementar un CRUD completo sobre /api/libros con IDs generados por el servidor. Validar los campos titulo y anio mediante Pydantic. Gestionar correctamente los códigos HTTP 200, 201, 204, 404, 405 y 422. Generar automáticamente la documentación OpenAPI accesible en /openapi.json y evitar errores internos 500 en los casos previstos por la especificación.|
| **Output** |	Archivo app.py completamente funcional, capaz de satisfacer los nueve casos de prueba definidos por el Validation Harness y generar correctamente el esquema OpenAPI del recurso Libro. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException, Response, status
from pydantic import BaseModel, Field

app = FastAPI(title="Tu Mock API del Hito 1 se comportará así")


class Libro(BaseModel):
    titulo: str = Field(..., min_length=1)
    anio: int = Field(..., ge=1450)


class LibroRespuesta(Libro):
    id: int


libros = {}
siguiente_id = 1


@app.get("/api/libros")
def listar_libros():
    return {"libros": list(libros.values())}


@app.post("/api/libros", response_model=LibroRespuesta, status_code=201)
def crear_libro(libro: Libro):
    global siguiente_id

    nuevo = LibroRespuesta(
        id=siguiente_id,
        titulo=libro.titulo,
        anio=libro.anio
    )

    libros[siguiente_id] = nuevo
    siguiente_id += 1

    return nuevo


@app.get("/api/libros/{libro_id}", response_model=LibroRespuesta)
def obtener_libro(libro_id: int):
    if libro_id not in libros:
        raise HTTPException(
            status_code=404,
            detail="Libro no encontrado"
        )

    return libros[libro_id]


@app.put("/api/libros/{libro_id}", response_model=LibroRespuesta)
def actualizar_libro(libro_id: int, libro: Libro):
    if libro_id not in libros:
        raise HTTPException(
            status_code=404,
            detail="Libro no encontrado"
        )

    actualizado = LibroRespuesta(
        id=libro_id,
        titulo=libro.titulo,
        anio=libro.anio
    )

    libros[libro_id] = actualizado
    return actualizado


@app.delete("/api/libros/{libro_id}", status_code=204)
def eliminar_libro(libro_id: int):
    if libro_id not in libros:
        raise HTTPException(
            status_code=404,
            detail="Libro no encontrado"
        )

    del libros[libro_id]
    return Response(status_code=status.HTTP_204_NO_CONTENT)

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en capas, separando claramente los modelos de datos, las rutas de la API y la lógica de negocio. Esta organización facilita la lectura del código, el mantenimiento y la incorporación de nuevas funcionalidades sin afectar otras partes del sistema. Además, permite que cada componente tenga una responsabilidad específica.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con la entrada de datos, como tipos de datos, campos obligatorios, valores nulos y formatos incorrectos. En la lógica de negocio dejé las validaciones relacionadas con las reglas del sistema, por ejemplo verificar condiciones específicas, restricciones operativas y coherencia de la información antes de procesarla o almacenarla.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Mejoraría la documentación utilizando ejemplos más completos de solicitudes y respuestas, agregaría versionado a la API y estandarizaría aún más los mensajes de error. También implementaría mecanismos de autenticación y pruebas adicionales para garantizar una integración más sencilla y segura para otros equipos.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer caso que falló estuvo relacionado con la validación de los datos de entrada, ya que algunos valores no cumplían con las restricciones esperadas y el sistema no estaba manejando correctamente esa situación.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de validar la información desde las primeras capas de la aplicación y de realizar pruebas frecuentes durante el desarrollo. También comprendí que los mensajes de error claros facilitan mucho la identificación y corrección de problemas.

- ¿Qué harías distinto la próxima vez? = La próxima vez implementaría las validaciones desde el inicio del desarrollo y ejecutaría las pruebas de verificación de forma continua después de cada cambio importante. Esto ayudaría a detectar errores más rápido y reduciría el tiempo necesario para corregirlos.

> 

## 6. Evidencia

- **Commit:** [==============================================================================
VERIFICACIÓN DEL RESULTADO · 9 casos · app.py
==============================================================================
✅ 01. Listado inicial vacío
✅ 02. Creación válida
✅ 03. Consulta del libro creado
✅ 04. Actualización del libro
✅ 05. Eliminación del libro
✅ 06. El libro eliminado ya no existe
✅ 07. Validación de datos inválidos
✅ 08. Método no permitido
✅ 09. Contrato OpenAPI disponible
------------------------------------------------------------------------------
RESULTADO: 9/9 casos correctos. ¡Resultado logrado!]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion10/sesion10_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion10.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
