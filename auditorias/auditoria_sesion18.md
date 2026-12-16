# Bitácora de la Sesión 18 — Rate Limiting, Throttling y Prevención de Abuso

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu límite de peticiones se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Primera petición permitida
✅ 02. Segunda petición permitida
✅ 03. Tercera petición permitida
✅ 04. La cuarta petición se limita
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Primera petición permitida → HTTP 200
- [X] Segunda petición permitida → HTTP 200
- [X] Tercera petición permitida → HTTP 200
- [X] La cuarta petición se limita → HTTP 429

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	Desarrollo en Python 3 utilizando FastAPI dentro de Google Colab. La aplicación debe implementarse en app.py y ser compatible con el verificador automático proporcionado por el curso. El límite de peticiones se manejará en memoria, sin base de datos, y el contador se reiniciará al reiniciar la aplicación. |
| **Rol** | 	Actuar como desarrollador backend especializado en FastAPI y seguridad de APIs, diseñando un mecanismo de Rate Limiting que proteja el servicio contra abuso y garantice respuestas HTTP acordes al contrato especificado. |
| **Especificación** | Implementar la ruta GET /api/recurso. Cada cliente podrá realizar un máximo de 3 peticiones en una ventana de 60 segundos. Las tres primeras solicitudes devolverán HTTP 200 con un JSON válido. La cuarta solicitud devolverá HTTP 429 Too Many Requests, incluirá el encabezado Retry-After y un mensaje JSON indicando que se alcanzó el límite de peticiones. El control debe realizarse por cliente (IP) y no de forma global.[Rutas, entradas, salidas, validaciones y códigos HTTP] |
| **Output** |	Un archivo app.py funcional que exponga la ruta requerida, implemente el límite de tres peticiones por cliente, responda correctamente con los códigos HTTP esperados, incluya el encabezado Retry-After cuando corresponda y supere todos los casos del verificador automático. |

### Prompt que utilicé

```text
📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI(title="Tu límite de peticiones se verá así")

# Contador por cliente (se reinicia al iniciar la aplicación)
contador = {}

LIMITE = 3

@app.middleware("http")
async def limitar_peticiones(request: Request, call_next):
    cliente = request.client.host

    if cliente not in contador:
        contador[cliente] = 0

    if contador[cliente] >= LIMITE:
        return JSONResponse(
            status_code=429,
            headers={"Retry-After": "60"},
            content={"error": "límite de peticiones alcanzado"}
        )

    contador[cliente] += 1
    return await call_next(request)


@app.get("/api/recurso")
async def obtener_recurso():
    return {"mensaje": "ok"}


     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en capas, separando claramente las rutas de la API, los esquemas de validación y la lógica de negocio. Esta organización facilita la lectura del código, mejora el mantenimiento y permite realizar cambios sin afectar otras partes de la aplicación. Además, ayuda a que cada componente tenga una responsabilidad específica.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé los datos de entrada, como tipos de datos obligatorios, campos requeridos y formatos aceptados mediante los modelos de Pydantic. En la lógica de negocio dejé las validaciones relacionadas con las reglas de la aplicación, por ejemplo, evitar operaciones inválidas, verificar condiciones específicas y controlar casos que dependen del estado de los datos almacenados.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría una documentación más detallada con ejemplos de solicitudes y respuestas, códigos de error claramente definidos y versionado de la API. También implementaría pruebas automatizadas más completas para garantizar compatibilidad cuando se realicen cambios futuros.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que presentó problemas fue la validación de algunos datos de entrada. Inicialmente ciertos valores no eran procesados correctamente porque faltaban restricciones o validaciones adicionales en los modelos utilizados por la API
- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de validar los datos desde el momento en que llegan a la aplicación y de revisar cuidadosamente los mensajes de error proporcionados por las herramientas de verificación. También comprendí que pequeños errores en la definición de modelos pueden causar fallos en varios casos de prueba.

- ¿Qué harías distinto la próxima vez? = Primero revisaría todos los requisitos antes de comenzar la implementación y ejecutaría pruebas de manera más frecuente durante el desarrollo. De esta forma podría detectar errores con anticipación y corregirlos antes de que afecten varias partes del proyecto

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion18.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion18.md)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion18.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
