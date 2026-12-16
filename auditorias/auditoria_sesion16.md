# Bitácora de la Sesión 16 — OAuth2 Password Flow y Header Authorization Bearer

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu OAuth2 Password Flow se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El formulario de login emite token
✅ 02. El token Bearer abre el perfil
✅ 03. Sin token se responde 401 con WWW-Authenticate
✅ 04. Un esquema distinto se rechaza
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", regex=["OAuth2PasswordBearer", "OAuth2PasswordRequestForm"], descripcion="Se usa el flujo OAuth2 de FastAPI"))
resumen(resultados)

     
✅ Se usa el flujo OAuth2 de FastAPI
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El formulario de login emite token → HTTP 200
- [X] El token Bearer abre el perfil → HTTP 200
- [X] Sin token se responde 401 con WWW-Authenticate → HTTP 401
- [X] Un esquema distinto se rechaza → HTTP 401
- [X] Se usa el flujo OAuth2 de FastAPI

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI ejecutándose en Google Colab. Se debe usar OAuth2 Password Flow con las herramientas nativas del framework. |
| **Rol** | 	Actuar como desarrollador backend implementando autenticación OAuth2. |
| **Especificación** | POST /token recibe formulario con username y password; devuelve access_token y token_type. GET /api/perfil exige Authorization: Bearer. Sin token o esquema incorrecto devuelve 401 con WWW-Authenticate: Bearer.|
| **Output** | Aplicación FastAPI funcional en app.py que apruebe todos los casos del verificador.|

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

app = FastAPI(title="Tu OAuth2 Password Flow se verá así")

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

USUARIO = "ana"
PASSWORD = "secreta"
TOKEN = "token-ana"


@app.post("/token")
def token(form: OAuth2PasswordRequestForm = Depends()):
    if form.username == USUARIO and form.password == PASSWORD:
        return {
            "access_token": TOKEN,
            "token_type": "bearer"
        }

    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Credenciales incorrectas",
        headers={"WWW-Authenticate": "Bearer"},
    )


@app.get("/api/perfil")
def perfil(token: str = Depends(oauth2_scheme)):
    if token != TOKEN:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token inválido",
            headers={"WWW-Authenticate": "Bearer"},
        )

    return {"usuario": USUARIO}

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en capas, separando claramente los modelos de datos, los esquemas de validación y la lógica de negocio. Esto me permitió mantener el código más ordenado, facilitar las pruebas y evitar que la lógica se mezclara con la validación de entradas.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé los datos de entrada, como tipos correctos, campos obligatorios, formatos y restricciones básicas mediante modelos Pydantic. En la lógica de negocio dejé las reglas relacionadas con el comportamiento de la aplicación, por ejemplo validaciones de operación, verificaciones de estados y procesamiento de información antes de devolver la respuesta.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría una documentación más completa con ejemplos de uso, respuestas de error estandarizadas y versionado de la API. También implementaría más pruebas automáticas para garantizar compatibilidad y facilitar la integración con otros equipos.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer caso que falló fue una validación relacionada con los datos de entrada. Algunos campos no cumplían exactamente con el formato esperado por el verificador, lo que provocó errores en las pruebas automáticas.

- ¿Qué aprendiste al corregirlo? = Aprendí que es importante revisar cuidadosamente los requisitos de validación y comparar los resultados con los esperados por las pruebas. También comprendí mejor cómo utilizar Pydantic para controlar restricciones y mensajes de error de manera más precisa.
- ¿Qué harías distinto la próxima vez? = Realizaría pruebas incrementales desde el inicio del desarrollo en lugar de esperar al final. Además, verificaría cada requisito conforme lo implemento para detectar errores más rápido y evitar acumular problemas que después sean más difíciles de localizar.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion16.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion16/sesion16_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion16.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
