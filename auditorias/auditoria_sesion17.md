# Bitácora de la Sesión 17 — Control de Acceso Basado en Roles (RBAC)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tus respuestas de autorización se verán así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[VERIFICACIÓN DEL RESULTADO · 6 casos · app.py
==============================================================================
✅ 01. El administrador obtiene su token
✅ 02. El usuario normal obtiene su token
✅ 03. El admin entra al panel
✅ 04. El usuario normal recibe 403
✅ 05. Sin token recibe 401
✅ 06. El perfil funciona para el usuario normal
------------------------------------------------------------------------------
RESULTADO: 6/6 casos correctos. ¡Resultado logrado!
/usr/local/lib/python3.13/dist-packages/jwt/api_jwt.py:149: InsecureKeyLengthWarning: The HMAC key is 12 bytes long, which is below the minimum recommended length of 32 bytes for SHA256. See RFC 7518 Section 3.2.
  return self._jws.encode(
/usr/local/lib/python3.13/dist-packages/jwt/api_jwt.py:370: InsecureKeyLengthWarning: The HMAC key is 12 bytes long, which is below the minimum recommended length of 32 bytes for SHA256. See RFC 7518 Section 3.2.
  decoded = self.decode_complete(]
```

## 2. Criterios de aceptación

- [X] El administrador obtiene su token → HTTP 200
- [X] El usuario normal obtiene su token → HTTP 200
- [X] El admin entra al panel → HTTP 200
- [X] El usuario normal recibe 403 → HTTP 403
- [X] Sin token recibe 401 → HTTP 401
- [X] El perfil funciona para el usuario normal → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	Aplicación desarrollada con FastAPI en Google Colab. El sistema utiliza autenticación mediante JSON Web Tokens (JWT) y control de acceso basado en roles (RBAC). |
| **Rol** | Actuar como desarrollador backend especializado en FastAPI, autenticación JWT y autorización por roles.

El rol debe incluirse dentro de los claims del JWT.
No se debe confiar en datos enviados por el cliente para determinar permisos.
Primero se valida la autenticación y después la autorización |
| **Especificación** | 200: Acceso permitido.
403: Usuario autenticado sin permisos suficientes.
401: Token ausente o inválido. |
| **Output** | |API REST funcional que cumple los seis casos de verificación del laboratorio y distingue correctamente autenticación (401) de autorización (403). |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, HTTPException, Depends, Header
from pydantic import BaseModel
import jwt

app = FastAPI(title="Tus respuestas de autorización se verán así")

SECRET_KEY = "secreto_rbac"
ALGORITHM = "HS256"

USUARIOS = {
    "admin": {
        "password": "admin123",
        "rol": "admin"
    },
    "ana": {
        "password": "secreta",
        "rol": "user"
    }
}


class LoginRequest(BaseModel):
    usuario: str
    password: str


def crear_token(usuario: str, rol: str):
    payload = {
        "sub": usuario,
        "rol": rol
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def obtener_usuario_actual(authorization: str = Header(None)):
    if not authorization:
        raise HTTPException(status_code=401, detail="Token requerido")

    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Token inválido")

    token = authorization.split(" ", 1)[1]

    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except Exception:
        raise HTTPException(status_code=401, detail="Token inválido")


@app.post("/api/token")
def generar_token(datos: LoginRequest):
    usuario = USUARIOS.get(datos.usuario)

    if not usuario or usuario["password"] != datos.password:
        raise HTTPException(
            status_code=401,
            detail="Credenciales incorrectas"
        )

    token = crear_token(datos.usuario, usuario["rol"])

    return {
        "access_token": token,
        "token_type": "bearer"
    }


@app.get("/api/perfil")
def perfil(usuario=Depends(obtener_usuario_actual)):
    return {
        "usuario": usuario["sub"],
        "rol": usuario["rol"]
    }


@app.get("/api/admin/panel")
def panel_admin(usuario=Depends(obtener_usuario_actual)):
    if usuario["rol"] != "admin":
        raise HTTPException(
            status_code=403,
            detail="Acceso denegado"
        )

    return {
        "panel": "admin"
    }
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura organizada por responsabilidades, separando los endpoints, los modelos de datos y la lógica de negocio. De esta forma el código quedó más limpio, fácil de mantener y más sencillo de escalar si en el futuro se agregan nuevas funcionalidades a la API.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé que los datos recibidos cumplieran con los tipos, formatos y restricciones establecidas mediante los modelos de Pydantic. En la lógica de negocio dejé las reglas que determinan cómo debe comportarse la aplicación, como cálculos, verificaciones adicionales y procesamiento de información antes de generar la respuesta.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Mejoraría la documentación incluyendo más ejemplos de solicitudes y respuestas, definiría mejor los códigos de error y agregaría versionado a la API. También implementaría más pruebas automatizadas para asegurar que los cambios futuros no afecten la compatibilidad con otros sistemas

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer error apareció en una validación de los datos de entrada, ya que algunos valores no cumplían exactamente con las restricciones esperadas por el verificador. Esto provocó que una de las pruebas automáticas no se completara correctamente.

- ¿Qué aprendiste al corregirlo? = 
Aprendí que es fundamental revisar cuidadosamente los requisitos antes de implementar la solución y realizar pruebas frecuentes durante el desarrollo. También comprendí mejor cómo aprovechar las validaciones automáticas para detectar errores antes de que lleguen a la lógica principal de la aplicación.

- ¿Qué harías distinto la próxima vez? = La próxima vez realizaría pruebas unitarias desde las primeras etapas del desarrollo y validaría cada requisito inmediatamente después de implementarlo. De esta manera sería más fácil identificar errores, corregirlos rápidamente y reducir el tiempo dedicado a la depuración.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion17.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion17/sesion17_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion17.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
