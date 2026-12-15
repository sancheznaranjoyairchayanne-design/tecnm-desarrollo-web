# Bitácora de la Sesión 01 — Encuadre, Diagnóstico HTTP y Servidores en la Nube

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O.Yahir Santoyo Sanchez]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [04/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:**
El servidor debía responder correctamente a las solicitudes HTTP, manejar datos JSON y devolver los códigos de estado adecuados para cada caso de prueba.

Tu servidor responderá exactamente así

> VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El servidor está vivo y responde JSON
✅ 02. El eco devuelve el mensaje recibido
✅ 03. Un JSON roto no tumba el servidor
✅ 04. El método incorrecto se rechaza con 405
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!
Resultado obtenido
La aplicación se ejecutó correctamente y respondió a todas las pruebas de validación:

- Endpoint de estado disponible y respondiendo JSON.
- Endpoint de eco devolviendo el mensaje recibido.
- Validación correcta de JSON inválido.
- Rechazo de métodos HTTP no permitidos.


```text
[<img width="585" height="160" alt="image" src="https://github.com/user-attachments/assets/a246f090-9707-492f-b7c5-09e38c11a09d" />Pega aquí la salida de la verificación]
```

## 2. Criterios de aceptación

- [X] El servidor está vivo y responde JSON → HTTP 200
- [X] El eco devuelve el mensaje recibido → HTTP 200
- [X] Un JSON roto no tumba el servidor → HTTP 422
- [X] El método incorrecto se rechaza con 405 → HTTP 405

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando FastAPI en Python 3.x, ejecutada en un entorno de laboratorio con acceso a servicios en la nube.|
| **Rol** | La IA actuó como asesor técnico para estructurar los endpoints, validar respuestas HTTP y resolver errores de configuración. |
| **Especificación** | Implementar rutas que acepten solicitudes HTTP, validen datos de entrada, devuelvan respuestas JSON y manejen errores mediante códigos HTTP apropiados |
| **Output** | API funcional con respuestas JSON estandarizadas y validaciones automáticas proporcionadas por FastAPI. |

### Prompt que utilicé

```text


%%writefile app.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Tu servidor responderá exactamente así")


class Eco(BaseModel):
    mensaje: str


@app.get("/api/estado")
def estado():
    return {
        "servidor": "ok",
        "curso": "DAB-2201"
    }


@app.post("/api/eco")
def eco(datos: Eco):
    return {
        "mensaje": datos.mensaje,
        "recibido": True
    }


     
Writing app.pyctúa como un desarrollador backend especializado en FastAPI. Ayúdame a crear una API con un endpoint de estado y otro de eco que reciba JSON. Debe validar correctamente las entradas y devolver los códigos HTTP adecuados para cada caso de prueba."

```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una arquitectura simple basada en endpoints independientes. Esta estructura facilita las pruebas, el mantenimiento y la comprensión del flujo de solicitudes y respuestas.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé:

- Formato JSON.
- Campos requeridos.
- Tipo de datos esperado.
La lógica de negocio se limitó al procesamiento y devolución de la información recibida.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API?
- 
Implementaría:

- Documentación más detallada mediante OpenAPI/Swagger.
- Versionado de la API.
- Manejo uniforme de errores.
- Autenticación y autorización para proteger los recursos.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
Inicialmente falló la validación del JSON inválido porque la estructura de entrada no coincidía con el modelo esperado.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de definir modelos de datos claros y aprovechar las validaciones automáticas que proporciona FastAPI mediante Pydantic.

- ¿Qué harías distinto la próxima vez? = 
Diseñaría primero las especificaciones y contratos de la API antes de implementar los endpoints para reducir errores durante las pruebas.


> 

## 6. Evidencia

- **Commit:** [https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion01/sesion01_laboratorio.ipynb]
- **Cuaderno ejecutado:** VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El servidor está vivo y responde JSON
✅ 02. El eco devuelve el mensaje recibido
✅ 03. Un JSON roto no tumba el servidor
✅ 04. El método incorrecto se rechaza con 405
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!
- **Presentación:** (https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/plantillas/auditoria_sesion01.md)

---
**Firma digital:** [sancheznaranjoyairchayanne-design
Yahir Santoyo San]
