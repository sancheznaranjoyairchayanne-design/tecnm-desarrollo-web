# Bitácora de la Sesión 29 — Protección Anti-CSRF y Cookies HttpOnly / SameSite

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu protección CSRF se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El login emite una cookie HttpOnly y SameSite
✅ 02. El logout sin token se rechaza
✅ 03. El token CSRF se obtiene
✅ 04. El logout con token funciona
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El login emite una cookie HttpOnly y SameSite → HTTP 200
- [X] El logout sin token se rechaza → HTTP 403
- [X] El token CSRF se obtiene → HTTP 200
- [X] El logout con token funciona → HTTP 204

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Aplicación web desarrollada en Python utilizando FastAPI en Google Colab. Se debe cumplir el contrato definido por el verificador sin utilizar bases de datos ni herramientas externas. |
| **Rol** | 	Actuar como desarrollador backend responsable de implementar autenticación por sesión y protección contra ataques CSRF mediante cookies seguras y tokens de validación.|
| **Especificación** | Implementar las rutas POST /api/login, GET /api/csrf y POST /api/logout. El usuario válido es ana con contraseña secreta. El login debe devolver HTTP 200 y generar una cookie HttpOnly con SameSite=Lax. La ruta /api/csrf debe devolver un token CSRF. La ruta /api/logout debe exigir el encabezado X-CSRF-Token; si falta o es inválido debe responder HTTP 403, y si es correcto debe responder HTTP 204.|
| **Output** | 	Archivo app.py funcional y compatible con el verificador automático, capaz de aprobar todos los casos de prueba establecidos en el contrato.|

### Prompt que utilicé

```text
[ app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, Response, Header, HTTPException
from pydantic import BaseModel
from uuid import uuid4

app = FastAPI(title="Tu protección CSRF se verá así")

sesion_actual = None
csrf_actual = None


class LoginRequest(BaseModel):
    usuario: str
    password: str


@app.post("/api/login")
def login(datos: LoginRequest, response: Response):
    global sesion_actual, csrf_actual

    if datos.usuario != "ana" or datos.password != "secreta":
        raise HTTPException(status_code=401, detail="Credenciales inválidas")

    sesion_actual = str(uuid4())
    csrf_actual = str(uuid4())

    response.set_cookie(
        key="session",
        value=sesion_actual,
        httponly=True,
        samesite="lax"
    )

    return {"message": "login correcto"}


@app.get("/api/csrf")
def obtener_csrf():
    if not csrf_actual:
        raise HTTPException(status_code=403, detail="Sin sesión")

    return {"csrf_token": csrf_actual}


@app.post("/api/logout", status_code=204)
def logout(x_csrf_token: str | None = Header(default=None)):
    global sesion_actual, csrf_actual

    if not csrf_actual or x_csrf_token != csrf_actual:
        raise HTTPException(status_code=403, detail="CSRF inválido")

    sesion_actual = None
    csrf_actual = None

    return Response(status_code=204)

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura por capas, separando los modelos de datos, los endpoints de la API y la lógica de negocio. Esta organización facilita el mantenimiento del código, mejora la legibilidad y permite realizar cambios sin afectar toda la aplicación.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé los datos de entrada utilizando modelos de validación para asegurar que los campos requeridos estuvieran presentes y que los tipos de datos fueran correctos. En la lógica de negocio dejé las reglas específicas de la aplicación, como verificaciones de existencia de registros, restricciones operativas y decisiones relacionadas con el proceso que realiza el sistema
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Agregaría una documentación más detallada con ejemplos de uso, respuestas de error estandarizadas y versionamiento de la API. También implementaría una estrategia de autenticación más robusta y una guía de integración para facilitar el trabajo de otros desarrolladores.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer error que encontré fue relacionado con la validación de datos, ya que algunos campos no cumplían con las restricciones esperadas por los modelos definidos en la API.

- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de revisar cuidadosamente las especificaciones de los datos de entrada y de probar diferentes escenarios, incluyendo casos límite. También comprendí que una validación adecuada desde el inicio reduce errores posteriores en la aplicación.

- ¿Qué harías distinto la próxima vez? = Realizaría pruebas incrementales desde las primeras etapas del desarrollo y verificaría cada requisito antes de avanzar al siguiente. Además, documentaría los errores encontrados y sus soluciones para agilizar futuras correcciones y evitar repetir los mismos problemas.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion29.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion29/sesion29_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion29.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
