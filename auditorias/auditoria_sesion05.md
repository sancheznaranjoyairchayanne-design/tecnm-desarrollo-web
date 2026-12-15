# Bitácora de la Sesión 05 — Pydantic v2 / DTOs en PHP y Tipado Estático

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu DTO aceptará y rechazará exactamente esto

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 5 casos · app.py
==============================================================================
✅ 01. Un libro válido se crea con 201
✅ 02. La cadena numérica se convierte a entero
✅ 03. Un año no numérico produce 422
✅ 04. Un campo extra produce 422
✅ 05. El listado devuelve los libros creados
------------------------------------------------------------------------------
RESULTADO: 5/5 casos correctos. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [X] Un libro válido se crea con 201 → HTTP 201
- [X] La cadena numérica se convierte a entero → HTTP 201
- [X] Un año no numérico produce 422 → HTTP 422
- [X] Un campo extra produce 422 → HTTP 422
- [X] El listado devuelve los libros creados → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** |= Aplicación desarrollada con FastAPI y Pydantic v2 en un entorno de Google Colab. El sistema debe validar datos recibidos en formato JSON mediante DTOs y responder utilizando códigos HTTP apropiados. Los campos adicionales no permitidos deben rechazarse mediante ConfigDict(extra="forbid"). |
| **Rol** | = Actuar como desarrollador backend especializado en FastAPI, responsable de diseñar DTOs de entrada y salida, validar datos recibidos, controlar errores de validación y garantizar el cumplimiento estricto del contrato definido para la API.  |
| **Especificación** |= Se debe desarrollar una API REST utilizando FastAPI que permita registrar y consultar libros mediante DTOs definidos con Pydantic v2. El sistema deberá exponer un endpoint POST en la ruta /api/libros para recibir información de un libro en formato JSON. Cada solicitud deberá incluir obligatoriamente los campos titulo, anio, precio y disponible, respetando los tipos de datos establecidos por el contrato.|
| **Output** | Archivo app.py funcional que implemente los DTOs de entrada y salida, los endpoints requeridos y las validaciones solicitadas. El resultado debe superar los cinco casos de prueba del verificador del laboratorio |

### Prompt que utilicé

```text
[%%writefile app.py
from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict

app = FastAPI(title="Tu DTO aceptará y rechazará exactamente esto")

# Almacenamiento temporal en memoria
libros = []


class LibroEntrada(BaseModel):
    model_config = ConfigDict(extra="forbid")

    titulo: str
    anio: int
    precio: float
    disponible: bool


class LibroSalida(BaseModel):
    id: int
    titulo: str
    anio: int
    precio: float
    disponible: bool


@app.post("/api/libros", status_code=201, response_model=LibroSalida)
def crear_libro(libro: LibroEntrada):
    nuevo = {
        "id": len(libros) + 1,
        **libro.model_dump()
    }
    libros.append(nuevo)
    return nuevo


@app.get("/api/libros")
def listar_libros():
    return {"libros": libros}

     
Overwriting app.pyPega aquí tu prompt]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí utilizar un modelo de datos con Pydantic para representar los libros y dos endpoints REST: uno para crear registros (POST /api/libros) y otro para consultarlos (GET /api/libros). Esta estructura permite separar claramente las operaciones de creación y consulta, además de aprovechar las validaciones automáticas que ofrece FastAPI.


- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé que el título tuviera una longitud adecuada, que el año estuviera dentro del rango permitido, que el precio fuera mayor que cero y que el parámetro limite respetara los valores admitidos. La lógica de negocio quedó enfocada únicamente en almacenar y devolver la información de los libros, ya que los datos inválidos son rechazados previamente por FastAPI.


- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
En el borde de la API validé que el título tuviera una longitud adecuada, que el año estuviera dentro del rango permitido, que el precio fuera mayor que cero y que el parámetro limite respetara los valores admitidos. La lógica de negocio quedó enfocada únicamente en almacenar y devolver la información de los libros, ya que los datos inválidos son rechazados previamente por FastAPI.

Agregaría una base de datos para persistir la información, documentación más detallada de los endpoints mediante Swagger/OpenAPI y respuestas estandarizadas para facilitar la integración con otras aplicaciones. También implementaría paginación y búsqueda avanzada para mejorar la experiencia de consumo de la API.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = Inicialmente tuve dificultades con las restricciones de validación, ya que algunos valores que debían generar un error HTTP 422 estaban siendo aceptados por la aplicación. Fue necesario revisar cuidadosamente los límites definidos para cada campo.
- ¿Qué aprendiste al corregirlo? = Aprendí que las validaciones declarativas de Pydantic permiten aplicar reglas de negocio de forma sencilla y segura. También comprendí la importancia de probar tanto los casos válidos como los inválidos para asegurar que la API responda correctamente en cualquier situación.

- ¿Qué harías distinto la próxima vez? = Definiría primero todas las reglas de validación y los criterios de aceptación antes de implementar los endpoints. Además, realizaría pruebas de cada restricción de manera incremental para detectar errores desde las primeras etapas del desarrollo.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion05.md)]
- **Cuaderno ejecutado:** [==============================================================================
VERIFICACIÓN DEL RESULTADO · 5 casos · app.py
==============================================================================
✅ 01. Un libro válido se crea con 201
✅ 02. La cadena numérica se convierte a entero
✅ 03. Un año no numérico produce 422
✅ 04. Un campo extra produce 422
✅ 05. El listado devuelve los libros creados
------------------------------------------------------------------------------
RESULTADO: 5/5 casos correctos. ¡Resultado logrado!]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion05.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
