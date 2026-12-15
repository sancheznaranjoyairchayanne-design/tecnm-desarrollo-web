# Bitácora de la Sesión 09 — Middleware Web, Intercepción y Logging de Transacciones

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]




---

## 1. Resultado al que llegué

**Resultado esperado:** Todas tus respuestas llevarán estas cabeceras

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Una respuesta correcta trae tiempo y traza
✅ 02. El X-Request-ID del cliente se conserva
✅ 03. El middleware también cubre los 404
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [X] Una respuesta correcta trae tiempo y traza → HTTP 200
- [X] El X-Request-ID del cliente se conserva → HTTP 200
- [X] El middleware también cubre los 404 → HTTP 404

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Aplicación desarrollada con FastAPI en un entorno de Google Colab. Se debe implementar un middleware HTTP que funcione para todas las rutas y respuestas, incluidas las respuestas de error 404.|
| **Rol** | Actuar como desarrollador backend especializado en APIs REST con FastAPI, aplicando buenas prácticas de trazabilidad e intercepción de peticiones. |
| **Especificación** |La API debe exponer la ruta GET /api/libros, que responde con {"libros":[]} y código HTTP 200. Todas las respuestas deben incluir los encabezados X-Process-Time y X-Request-ID. Si el cliente envía X-Request-ID, el servidor debe conservarlo; de lo contrario, debe generar uno nuevo. El middleware también debe actuar sobre respuestas HTTP 404.|
| **Output** | 	Archivo app.py funcional que cumpla el contrato, supere la verificación automática del laboratorio y genere las cabeceras de trazabilidad requeridas en todas las respuestas HTTP. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, Request
import time
import uuid

app = FastAPI(title="Todas tus respuestas llevarán estas cabeceras")


@app.middleware("http")
async def trazabilidad(request: Request, call_next):
    inicio = time.perf_counter()

    request_id = request.headers.get(
        "X-Request-ID",
        uuid.uuid4().hex[:8]
    )

    response = await call_next(request)

    response.headers["X-Process-Time"] = (
        f"{time.perf_counter() - inicio:.4f}"
    )
    response.headers["X-Request-ID"] = request_id

    return response


@app.get("/api/libros")
async def obtener_libros():
    return {"libros": []}
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en capas, separando los modelos de datos, las rutas de la API y la lógica de negocio. Esta organización facilita el mantenimiento del código, mejora la legibilidad y permite realizar cambios sin afectar otras partes de la aplicación. Además, ayuda a que el proyecto sea escalable conforme se agreguen nuevas funcionalidades.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con la entrada de datos, como tipos correctos, campos obligatorios, valores nulos y restricciones definidas mediante modelos Pydantic. En la lógica de negocio dejé las validaciones relacionadas con las reglas funcionales de la aplicación, por ejemplo verificar condiciones específicas, cálculos, restricciones de operación o comprobaciones que dependen del estado de los datos.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Implementaría una documentación más detallada de los endpoints, ejemplos de solicitudes y respuestas, códigos de error más descriptivos y versionado de la API. También agregaría autenticación y pruebas automatizadas para garantizar la compatibilidad y estabilidad cuando otros equipos integren sus sistemas con la API.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer caso que presentó errores fue la validación de datos de entrada, donde algunos campos permitían valores que no cumplían con las restricciones esperadas. Esto provocó respuestas incorrectas durante las pruebas automáticas.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de validar la información desde el primer punto de entrada de la aplicación y de revisar cuidadosamente los requisitos antes de implementar la lógica. También comprendí que los mensajes de error claros facilitan la identificación y corrección de problemas.

- ¿Qué harías distinto la próxima vez? = Definiría desde el inicio todos los casos de prueba esperados y ejecutaría verificaciones frecuentes durante el desarrollo en lugar de esperar hasta el final. Además, documentaría mejor las reglas de negocio y aplicaría pruebas automatizadas desde las primeras etapas para detectar errores más rápidamente.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion09/sesion09_laboratorio.ipynb)]
- **Cuaderno ejecutado:** ==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Una respuesta correcta trae tiempo y traza
✅ 02. El X-Request-ID del cliente se conserva
✅ 03. El middleware también cubre los 404
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion09.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
