# Bitácora de la Sesión 20 — Hito 2: API con Inyección de Dependencias, Auth JWT y RBAC

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu Hito 2 completo se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 7 casos · app.py
==============================================================================
✅ 01. Registro sin filtrar contraseñas
✅ 02. Login del usuario registrado
✅ 03. El usuario accede a su perfil
✅ 04. El usuario no entra al panel admin
✅ 05. El administrador obtiene su token
✅ 06. El administrador entra al panel
✅ 07. Sin token no hay acceso
------------------------------------------------------------------------------
RESULTADO: 7/7 casos correctos. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] Registro sin filtrar contraseñas → HTTP 201
- [X] Login del usuario registrado → HTTP 200
- [X] El usuario accede a su perfil → HTTP 200
- [X] El usuario no entra al panel admin → HTTP 403
- [X] El administrador obtiene su token → HTTP 200
- [X] El administrador entra al panel → HTTP 200
- [X] Sin token no hay acceso → HTTP 401

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando FastAPI sobre Python 3.13 en Google Colab. Se utilizan JWT para autenticación, Passlib/Bcrypt para el hash de contraseñas y dependencias de FastAPI para proteger rutas. El entorno de evaluación verifica automáticamente los endpoints y códigos HTTP requeridos.|
| **Rol** |	Actuar como arquitecto y desarrollador backend especializado en seguridad de APIs, autenticación JWT, autorización basada en roles (RBAC) e inyección de dependencias.|
| **Especificación** |Implementar POST /api/registro para registrar usuarios con contraseñas hasheadas; POST /api/token para autenticar y emitir JWT; GET /api/perfil protegido para cualquier usuario autenticado; GET /api/admin/panel restringido al rol admin. Deben devolverse los códigos HTTP 201, 200, 401 y 403 según corresponda. Nunca deben exponerse contraseñas ni hashes en las respuestas.|
| **Output** | Archivo app.py funcional que implemente todo el flujo de seguridad solicitado y supere los 7 casos del verificador automático del Hito 2.|

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from datetime import datetime, timedelta

from fastapi import FastAPI, HTTPException, Header, Depends
from pydantic import BaseModel
from passlib.context import CryptContext
from jose import jwt, JWTError

app = FastAPI(title="Tu Hito 2 completo se verá así")

SECRET_KEY = "hito2-secret-key"
ALGORITHM = "HS256"

pwd_context = CryptContext(
    schemes=["bcrypt"],
    deprecated="auto"
)


class RegistroRequest(BaseModel):
    usuario: str
    password: str


class LoginRequest(BaseModel):
    usuario: str
    password: str


usuarios = {
    "admin": {
        "usuario": "admin",
        "password_hash": pwd_context.hash("admin123"),
        "rol": "admin"
    }
}


def crear_hash(password: str) -> str:
    return pwd_context.hash(password)


def verificar_password(password: str, password_hash: str) -> bool:
    return pwd_context.verify(password, password_hash)


def crear_jwt(usuario: str, rol: str) -> str:
    payload = {
        "sub": usuario,
        "rol": rol,
        "exp": datetime.utcnow() + timedelta(hours=1)
    }

    return jwt.encode(
        payload,
        SECRET_KEY,
        algorithm=ALGORITHM
    )


def obtener_usuario_actual(
    authorization: str = Header(default=None)
):
    if not authorization:
        raise HTTPException(
            status_code=401,
            detail="No autenticado"
        )

    partes = authorization.split()

    if len(partes) != 2 or partes[0].lower() != "bearer":
        raise HTTPException(
            status_code=401,
            detail="Token inválido"
        )

    token = partes[1]

    try:
        payload = jwt.decode(
            token,
            SECRET_KEY,
            algorithms=[ALGORITHM]
        )

        return payload

    except JWTError:
        raise HTTPException(
            status_code=401,
            detail="Token inválido"
        )


def require_admin(
    usuario=Depends(obtener_usuario_actual)
):
    if usuario["rol"] != "admin":
        raise HTTPException(
            status_code=403,
            detail="Acceso denegado"
        )

    return usuario


@app.post("/api/registro", status_code=201)
def registro(datos: RegistroRequest):

    if datos.usuario in usuarios:
        raise HTTPException(
            status_code=400,
            detail="Usuario ya existe"
        )

    usuarios[datos.usuario] = {
        "usuario": datos.usuario,
        "password_hash": crear_hash(datos.password),
        "rol": "user"
    }

    return {
        "usuario": datos.usuario,
        "rol": "user"
    }


@app.post("/api/token")
def login(datos: LoginRequest):

    usuario = usuarios.get(datos.usuario)

    if usuario is None:
        raise HTTPException(
            status_code=401,
            detail="Credenciales inválidas"
        )

    if not verificar_password(
        datos.password,
        usuario["password_hash"]
    ):
        raise HTTPException(
            status_code=401,
            detail="Credenciales inválidas"
        )

    token = crear_jwt(
        usuario["usuario"],
        usuario["rol"]
    )

    return {
        "access_token": token,
        "token_type": "bearer"
    }


@app.get("/api/perfil")
def perfil(
    usuario=Depends(obtener_usuario_actual)
):
    return {
        "usuario": usuario["sub"],
        "rol": usuario["rol"]
    }


@app.get("/api/admin/panel")
def panel_admin(
    admin=Depends(require_admin)
):
    return {
        "panel": "admin"
    }
     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en la separación de responsabilidades entre la capa de API y la lógica de negocio. La API se encarga de recibir las solicitudes, validar los datos de entrada y devolver respuestas adecuadas, mientras que la lógica de negocio procesa las reglas y operaciones necesarias. Esta organización facilita el mantenimiento y la escalabilidad del proyecto.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
En el borde de la API validé aspectos como la presencia de campos obligatorios, los tipos de datos correctos y formatos válidos para las solicitudes. Por otro lado, dejé a la lógica de negocio las validaciones relacionadas con reglas específicas de la aplicación, cálculos y procesamiento de información.

Si mañana otro equipo consumiera mi API, mejoraría la documentación mediante ejemplos más detallados, ampliaría el manejo de errores con mensajes más descriptivos y establecería una versionización de la API para facilitar futuras actualizaciones sin afectar a los consumidores existentes.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló durante la verificación fue una validación relacionada con los datos de entrada, donde algunos valores no cumplían con el formato esperado. Esto provocó respuestas incorrectas y mostró la importancia de validar adecuadamente cada parámetro recibido.
- ¿Qué aprendiste al corregirlo? = Al corregir el problema aprendí que es fundamental revisar cuidadosamente los requisitos de cada endpoint y realizar pruebas con diferentes escenarios, incluyendo casos límite y entradas inválidas.

- ¿Qué harías distinto la próxima vez? = La próxima vez dedicaría más tiempo a diseñar casos de prueba antes de implementar la solución. También realizaría verificaciones incrementales durante el desarrollo para detectar errores desde etapas tempranas y minimizar retrabajos.

> 

## 6. Evidencia

- **Commit:** [enlace al commit]
- **Cuaderno ejecutado:** [enlace al cuaderno en tu fork]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion20.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
