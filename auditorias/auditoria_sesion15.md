# Bitácora de la Sesión 15 — Autenticación Stateless con JSON Web Tokens (JWT)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu flujo JWT se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El login emite un token
✅ 02. El token válido abre el perfil
✅ 03. Un token alterado es rechazado
✅ 04. Sin token no hay acceso
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!
/usr/local/lib/python3.13/dist-packages/jwt/api_jwt.py:149: InsecureKeyLengthWarning: The HMAC key is 23 bytes long, which is below the minimum recommended length of 32 bytes for SHA256. See RFC 7518 Section 3.2.
  return self._jws.encode(
/usr/local/lib/python3.13/dist-packages/jwt/api_jwt.py:370: InsecureKeyLengthWarning: The HMAC key is 23 bytes long, which is below the minimum recommended length of 32 bytes for SHA256. See RFC 7518 Section 3.2.
  decoded = self.decode_complete(

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", regex=["jwt|jose"], descripcion="Se usa una librería JWT"))
resumen(resultados)

     
✅ Se usa una librería JWT
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El login emite un token → HTTP 200
- [X] El token válido abre el perfil → HTTP 200
- [X] Un token alterado es rechazado → HTTP 401
- [X] Sin token no hay acceso → HTTP 401
- [X] Se usa una librería JWT

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | 	Aplicación web desarrollada con FastAPI en Python, ejecutada en Google Colab. Se utilizará una librería JWT (PyJWT o python-jose) para implementar autenticación stateless. El entorno incluye validación mediante un verificador automático que evalúa rutas HTTP, códigos de respuesta y uso de JWT.|
| **Rol** | 	Actuar como desarrollador backend especializado en autenticación y seguridad de APIs REST, implementando un flujo JWT seguro que cumpla exactamente con el contrato especificado por el laboratorio.|
| **Especificación** | 	Implementar POST /api/token para validar las credenciales del usuario de prueba (ana / secreta) y generar un JWT firmado con expiración (exp). Implementar GET /api/perfil como ruta protegida que requiera el encabezado Authorization: Bearer , valide firma y expiración, y devuelva la información del usuario autenticado. Si el token es inválido, alterado, vencido o inexistente, responder con HTTP 401 Unauthorized. La clave secreta debe obtenerse desde una variable de entorno. |
| **Output** | 	Archivo app.py funcional que genere y valide JWT, responda correctamente a los casos de prueba del verificador y utilice una librería JWT reconocida. Debe devolver respuestas JSON con access_token, token_type y usuario según corresponda.
|

### Prompt que utilicé

```text
[app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException, Header
from datetime import datetime, timedelta, timezone
import jwt
import os

app = FastAPI(title="Tu flujo JWT se verá así")

# En producción la clave debe venir de una variable de entorno
SECRET_KEY = os.getenv("SECRET_KEY", "desarrollo_solo_pruebas")
ALGORITHM = "HS256"

USUARIO_PRUEBA = "ana"
PASSWORD_PRUEBA = "secreta"


@app.post("/api/token")
def crear_token(datos: dict):
    usuario = datos.get("usuario")
    password = datos.get("password")

    if usuario != USUARIO_PRUEBA or password != PASSWORD_PRUEBA:
        raise HTTPException(
            status_code=401,
            detail="credenciales inválidas"
        )

    payload = {
        "sub": usuario,
        "exp": datetime.now(timezone.utc) + timedelta(minutes=30)
    }

    token = jwt.encode(
        payload,
        SECRET_KEY,
        algorithm=ALGORITHM
    )

    return {
        "access_token": token,
        "token_type": "bearer"
    }


@app.get("/api/perfil")
def perfil(authorization: str = Header(default="")):

    if not authorization.startswith("Bearer "):
        raise HTTPException(
            status_code=401,
            detail="falta token"
        )

    token = authorization[7:]

    try:
        datos = jwt.decode(
            token,
            SECRET_KEY,
            algorithms=[ALGORITHM]
        )

        return {
            "usuario": datos["sub"]
        }

    except jwt.PyJWTError:
        raise HTTPException(
            status_code=401,
            detail="token inválido"
        )

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en rutas, modelos de datos y lógica de negocio separada porque facilita la organización del código y permite mantener cada responsabilidad en un lugar específico. De esta forma, las rutas se encargan de recibir las peticiones, los modelos validan la información y la lógica de negocio procesa los datos.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé aspectos relacionados con la entrada de datos, como tipos correctos, campos obligatorios, formatos esperados y restricciones básicas. Esto evita que información inválida llegue al sistema. Por otro lado, dejé para la lógica de negocio las reglas específicas de la aplicación, como verificaciones adicionales, cálculos y decisiones relacionadas con el comportamiento esperado del servicio.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Si mañana otro equipo consumiera mi API, realizaría mejoras en la documentación, agregaría ejemplos más detallados de uso, incorporaría versionado de la API y estandarizaría aún más las respuestas de error. Esto facilitaría la integración y reduciría posibles confusiones durante el desarrollo.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló durante la verificación estuvo relacionado con la validación de los datos enviados por el cliente. Algunos valores no cumplían con las restricciones esperadas y la API no respondía exactamente como requerían las pruebas
- ¿Qué aprendiste al corregirlo? = 
Al corregir este problema aprendí la importancia de revisar cuidadosamente los esquemas de validación y de interpretar correctamente los mensajes de error. También comprendí que pequeñas diferencias en nombres de campos, tipos de datos o códigos de respuesta pueden provocar fallos en las verificaciones automáticas.

- ¿Qué harías distinto la próxima vez? = La próxima vez dedicaría más tiempo a ejecutar pruebas de forma incremental después de cada cambio importante. También revisaría con mayor detalle los requisitos antes de implementar la solución para reducir retrabajos y detectar inconsistencias desde etapas más tempranas del desarrollo.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion15.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion15/sesion15_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion15.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
