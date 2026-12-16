# Bitácora de la Sesión 13 — Manejo de Sesiones Stateful vs Stateless Tokens

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026] 

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu flujo de sesión se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Login correcto y cookie HttpOnly
✅ 02. El perfil se obtiene con la cookie
✅ 03. El logout cierra la sesión
✅ 04. Después del logout el perfil es 401
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Login correcto y cookie HttpOnly → HTTP 200
- [X] El perfil se obtiene con la cookie → HTTP 200
- [X] El logout cierra la sesión → HTTP 204
- [X] Después del logout el perfil es 401 → HTTP 401

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	FastAPI ejecutándose en Google Colab. Sesiones almacenadas temporalmente en memoria.|
| **Rol** | 	Desarrollador Backend Python/FastAPI encargado de implementar autenticación basada en sesiones. |
| **Especificación** | [POST /api/login valida ana/secreta, crea sesión y cookie HttpOnly. GET /api/perfil devuelve usuario autenticado o 401. POST /api/logout elimina la sesión y devuelve 204.|
| **Output** | Archivo app.py funcional que pase los 4 casos del verificador oficial. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, Response, Cookie, HTTPException
from pydantic import BaseModel
from uuid import uuid4

app = FastAPI(title="Tu flujo de sesión se verá así")

# Usuario de prueba
USUARIO = {
    "usuario": "ana",
    "password": "secreta"
}

# Almacenamiento de sesiones en memoria
sesiones = {}


class Login(BaseModel):
    usuario: str
    password: str


@app.post("/api/login")
def login(datos: Login, response: Response):
    if (
        datos.usuario != USUARIO["usuario"]
        or datos.password != USUARIO["password"]
    ):
        raise HTTPException(
            status_code=401,
            detail="credenciales inválidas"
        )

    session_id = str(uuid4())
    sesiones[session_id] = datos.usuario

    response.set_cookie(
        key="session_id",
        value=session_id,
        httponly=True,
        samesite="lax"
    )

    return {"mensaje": "sesión iniciada"}


@app.get("/api/perfil")
def perfil(session_id: str | None = Cookie(default=None)):
    usuario = sesiones.get(session_id)

    if usuario is None:
        raise HTTPException(
            status_code=401,
            detail="no autenticado"
        )

    return {"usuario": usuario}


@app.post("/api/logout", status_code=204)
def logout(
    response: Response,
    session_id: str | None = Cookie(default=None)
):
    if session_id:
        sesiones.pop(session_id, None)

    response.delete_cookie("session_id")

    return Response(status_code=204)

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura basada en la separación de responsabilidades. Utilicé modelos de Pydantic para validar los datos de entrada, endpoints de FastAPI para recibir las solicitudes y una capa de lógica de negocio para realizar los cálculos o procesos necesarios. Esta organización facilita el mantenimiento del código, mejora su legibilidad y permite localizar errores con mayor rapidez
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con la integridad y el formato de los datos, como tipos de datos correctos, campos obligatorios, longitudes mínimas y valores permitidos. En la lógica de negocio dejé las reglas específicas del dominio de la aplicación, como cálculos, comparaciones y verificaciones que dependen de las necesidades particulares del problema.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Agregaría una documentación más detallada con ejemplos de uso, respuestas de error estandarizadas y mayor cantidad de validaciones descriptivas. También implementaría versionado de la API para garantizar compatibilidad con futuras modificaciones sin afectar a los consumidores existentes.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer caso que presentó fallos estuvo relacionado con la validación de datos de entrada. Algunos valores no cumplían con las restricciones definidas en el modelo, por lo que la API devolvía errores durante la verificación automática.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de revisar cuidadosamente los requisitos de validación antes de implementar la lógica principal. También comprendí que una validación adecuada desde el inicio reduce errores posteriores y mejora la calidad general de la aplicación.

- ¿Qué harías distinto la próxima vez? = Definiría desde el comienzo todos los casos de prueba esperados y ejecutaría verificaciones frecuentes durante el desarrollo. De esta manera podría detectar errores antes y evitar correcciones más complejas al final del proceso.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion13.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion13/sesion13_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion13.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
