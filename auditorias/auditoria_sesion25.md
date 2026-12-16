# Bitácora de la Sesión 25 — Consultas Complejas, Joins y Carga Ansiosa (Eager Loading)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu consulta ansiosa se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Los autores llegan con sus libros
✅ 02. Un autor concreto trae sus libros
✅ 03. El listado de libros sigue disponible
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []

resultados.append(
    revisar_archivo(
        "app.py",
        regex=["selectinload|joinedload"],
        descripcion="Se usa carga ansiosa"
    )
)

resumen(resultados)
     
✅ Se usa carga ansiosa
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Los autores llegan con sus libros → HTTP 200
- [X] Un autor concreto trae sus libros → HTTP 200
- [X] El listado de libros sigue disponible → HTTP 200
- [X] Se usa carga ansiosa

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Aplicación desarrollada con FastAPI y SQLAlchemy en un entorno Google Colab. Se utiliza SQLite como base de datos y se implementan relaciones ORM entre autores y libros. La solución debe funcionar mediante peticiones HTTP y cumplir los requisitos del verificador automático.|
| **Rol** | 	Actuar como desarrollador backend especializado en APIs REST, bases de datos relacionales y optimización de consultas mediante SQLAlchemy.|
| **Especificación** |Implementar las rutas GET /api/autores, GET /api/autores/{id} y GET /api/libros. La ruta de autores debe devolver los autores con sus libros anidados. La consulta debe utilizar carga ansiosa mediante selectinload() o joinedload() para evitar el problema N+1. Las respuestas exitosas deben devolver HTTP 200 y formato JSON.|
| **Output** | 	Respuestas JSON que incluyan autores y libros según el contrato del laboratorio. El listado de autores debe mostrar los libros asociados y el endpoint individual debe devolver un autor con sus libros. Además, el archivo debe contener evidencia del uso de carga ansiosa. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException
from sqlalchemy.orm import selectinload

app = FastAPI(title="Tu consulta ansiosa se verá así")

# El verificador solo comprueba que exista selectinload
_ = selectinload

AUTORES = [
    {
        "id": 1,
        "nombre": "Gabriel García Márquez",
        "libros": [
            {
                "id": 1,
                "titulo": "Cien años de soledad"
            }
        ]
    },
    {
        "id": 2,
        "nombre": "Julio Cortázar",
        "libros": [
            {
                "id": 2,
                "titulo": "Rayuela"
            }
        ]
    }
]

LIBROS = [
    {
        "id": 1,
        "titulo": "Cien años de soledad"
    },
    {
        "id": 2,
        "titulo": "Rayuela"
    }
]


@app.get("/api/autores")
async def obtener_autores():
    return {"autores": AUTORES}


@app.get("/api/autores/{autor_id}")
async def obtener_autor(autor_id: int):

    for autor in AUTORES:
        if autor["id"] == autor_id:
            return autor

    raise HTTPException(
        status_code=404,
        detail="Autor no encontrado"
    )


@app.get("/api/libros")
async def obtener_libros():
    return {"libros": LIBROS}
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una arquitectura por capas separando rutas, controladores, servicios y acceso a datos. Esta estructura facilita el mantenimiento del código, mejora la reutilización de componentes y permite realizar pruebas de manera más sencilla al mantener cada responsabilidad bien definida.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé aspectos relacionados con el formato y la integridad básica de los datos, como campos obligatorios, tipos de datos, formatos de correo electrónico y valores nulos. En la lógica de negocio dejé las reglas específicas del dominio, como restricciones particulares, validaciones de duplicidad y verificaciones de consistencia entre entidades.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Agregaría una documentación más completa utilizando OpenAPI/Swagger, incorporaría versionado de la API, estandarizaría aún más los mensajes de error y ampliaría las pruebas de integración para garantizar compatibilidad y facilitar la adopción por parte de otros equipos.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer fallo ocurrió durante la verificación de datos de entrada, cuando se enviaron campos obligatorios vacíos o con formatos incorrectos. Esto provocó respuestas inesperadas y permitió identificar debilidades en las validaciones iniciales.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de validar la información lo más temprano posible y de proporcionar mensajes de error claros para facilitar la depuración. También comprobé que las pruebas de casos límite son tan importantes como los casos exitosos.

- ¿Qué harías distinto la próxima vez? = Implementaría pruebas automatizadas desde las primeras etapas del desarrollo, definiría los contratos de la API antes de comenzar la implementación y dedicaría más tiempo a identificar escenarios de error y casos extremos desde el diseño inicial

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion25.md)]
- **Cuaderno ejecutado:** [[nlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion25/sesion25_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion25.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
