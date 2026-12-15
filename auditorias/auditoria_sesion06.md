# Bitácora de la Sesión 06 — Validación Estricta, Constraints y Params Query/Body

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]




---

## 1. Resultado al que llegué

**Resultado esperado:** Tus límites de negocio responderán así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 6 casos · app.py
==============================================================================
✅ 01. Un libro dentro de los límites se crea
✅ 02. Un título demasiado corto produce 422
✅ 03. Un año fuera de rango produce 422
✅ 04. Un precio no positivo produce 422
✅ 05. El límite de paginación debe ser al menos 1
✅ 06. Un límite válido responde 200
------------------------------------------------------------------------------
RESULTADO: 6/6 casos correctos. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Un libro dentro de los límites se crea → HTTP 201
- [X] Un título demasiado corto produce 422 → HTTP 422
- [X] Un año fuera de rango produce 422 → HTTP 422
- [X] Un precio no positivo produce 422 → HTTP 422
- [X] El límite de paginación debe ser al menos 1 → HTTP 422
- [X] Un límite válido responde 200 → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	-Aplicación REST desarrollada con FastAPI y Pydantic en Google Colab. El entorno utiliza Python 3.13 y validación automática de datos mediante modelos y parámetros declarativos. |
| **Rol** | 	-Actuar como desarrollador backend encargado de implementar reglas de negocio en el servidor, garantizando que las entradas cumplan las restricciones definidas antes de procesar las solicitudes.|
| **Especificación** | -Crear el endpoint POST /api/libros para registrar libros y GET /api/libros para listarlos. El campo titulo debe tener entre 3 y 80 caracteres, anio debe estar entre 1450 y 2100 y precio debe ser mayor que 0. El parámetro limite del listado debe aceptar valores entre 1 y 100. Los datos válidos deben devolver HTTP 201 o HTTP 200 según corresponda, y los inválidos HTTP 422.|
| **Output** |	-Respuestas en formato JSON. Para operaciones exitosas se devolverán los datos del libro o la lista solicitada; para entradas inválidas se devolverá un error HTTP 422 generado automáticamente por FastAPI.|

### Prompt que utilicé

```text
[Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, Query, status
from pydantic import BaseModel, Field

app = FastAPI(title="Tus límites de negocio responderán así")

libros = []

class Libro(BaseModel):
    titulo: str = Field(min_length=3, max_length=80)
    anio: int = Field(ge=1450, le=2100)
    precio: float = Field(gt=0)


@app.post("/api/libros", status_code=status.HTTP_201_CREATED)
def crear_libro(libro: Libro):
    nuevo = {
        "id": len(libros) + 1,
        **libro.model_dump()
    }
    libros.append(nuevo)
    return nuevo


@app.get("/api/libros")
def listar_libros(
    limite: int = Query(default=10, ge=1, le=100)
):
    return libros[:limite]

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Decidí utilizar un modelo de datos con Pydantic para representar los libros, ya que permite centralizar las reglas de validación y aprovechar las capacidades automáticas de FastAPI. Además, separé el endpoint de creación (POST) del endpoint de consulta (GET) para mantener una API clara y alineada con los principios REST
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé que el título tuviera una longitud adecuada, que el año estuviera dentro de un rango válido, que el precio fuera positivo y que el parámetro límite respetara los valores permitidos. La lógica de negocio se encargó únicamente de registrar y devolver los libros, confiando en que los datos ya habían sido validados previamente.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Agregaría persistencia con una base de datos, documentación más detallada de los campos, paginación avanzada y respuestas estandarizadas para facilitar la integración con otros sistemas.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer problema apareció en las validaciones de entrada, especialmente en los campos que requerían restricciones numéricas y de longitud. Algunos valores que debían generar error eran aceptados inicialmente por la API.

- ¿Qué aprendiste al corregirlo? = Aprendí que FastAPI y Pydantic permiten aplicar validaciones muy precisas con poco código. También comprendí la importancia de definir correctamente los límites de negocio para evitar datos inconsistentes.

- ¿Qué harías distinto la próxima vez? = Definiría desde el inicio todas las restricciones antes de implementar los endpoints y realizaría pruebas de validación desde las primeras etapas del desarrollo para detectar errores más rápidamente.

> 

## 6. Evidencia

- **Commit:** [https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion06.md]
- **Cuaderno ejecutado:** ==============================================================================
VERIFICACIÓN DEL RESULTADO · 6 casos · app.py
==============================================================================
✅ 01. Un libro dentro de los límites se crea
✅ 02. Un título demasiado corto produce 422
✅ 03. Un año fuera de rango produce 422
✅ 04. Un precio no positivo produce 422
✅ 05. El límite de paginación debe ser al menos 1
✅ 06. Un límite válido responde 200
------------------------------------------------------------------------------
RESULTADO: 6/6 casos correctos. ¡Resultado logrado!
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion06.html

---
**Firma digital:** [Usancheznaranjoyairchayanne-design]
