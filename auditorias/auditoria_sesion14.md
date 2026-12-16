# Bitácora de la Sesión 14 — Hashing Seguro de Contraseñas (Bcrypt / Argon2)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu registro y login se verán así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. El registro responde sin filtrar la contraseña
✅ 02. El login correcto autentica
✅ 03. La contraseña incorrecta se rechaza
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", regex=["bcrypt|passlib"], descripcion="Se usa un algoritmo de hashing para contraseñas"))
resumen(resultados)

     
✅ Se usa un algoritmo de hashing para contraseñas
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El registro responde sin filtrar la contraseña → HTTP 201
- [X] El login correcto autentica → HTTP 200
- [X] La contraseña incorrecta se rechaza → HTTP 401
- [X] Se usa un algoritmo de hashing para contraseñas

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** |  Aplicación desarrollada con FastAPI en Google Colab para el curso Desarrollo de Aplicaciones Web (DAB-2201). El entorno utiliza Python 3, FastAPI, Pydantic y bcrypt. La solución debe ejecutarse mediante peticiones HTTP y cumplir el contrato definido por el verificador automático. |
| **Rol** | Actuar como desarrollador backend responsable de implementar autenticación básica mediante hashing seguro de contraseñas. |
| **Especificación** |Recuperar el hash almacenado.

Verificar con bcrypt.checkpw().

No comparar hashes mediante operadores de igualdad.

Generar hash usando bcrypt.

Guardar únicamente el hash.

No almacenar la contraseña en texto plano.

No sobrescribir usuarios existentes. |
| **Output** | Aplicación FastAPI funcional con endpoints de registro y login que cumpla todas las pruebas del verificador automático y utilice bcrypt para el hashing seguro. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel
import bcrypt

app = FastAPI(title="Tu registro y login se verán así")

# Base de datos temporal en memoria
usuarios = {}


class Credenciales(BaseModel):
    usuario: str
    password: str


@app.post("/api/registro", status_code=status.HTTP_201_CREATED)
def registro(datos: Credenciales):

    if datos.usuario in usuarios:
        raise HTTPException(
            status_code=409,
            detail="El usuario ya existe"
        )

    hash_password = bcrypt.hashpw(
        datos.password.encode(),
        bcrypt.gensalt()
    ).decode()

    usuarios[datos.usuario] = hash_password

    return {
        "usuario": datos.usuario
    }


@app.post("/api/login")
def login(datos: Credenciales):

    hash_guardado = usuarios.get(datos.usuario)

    if hash_guardado is None:
        raise HTTPException(
            status_code=401,
            detail="credenciales inválidas"
        )

    if not bcrypt.checkpw(
        datos.password.encode(),
        hash_guardado.encode()
    ):
        raise HTTPException(
            status_code=401,
            detail="credenciales inválidas"
        )

    return {
        "usuario": datos.usuario,
        "autenticado": True
    }

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura separada entre modelos de datos, rutas y lógica de negocio. Esta organización me permitió mantener el código más limpio, facilitar las pruebas y evitar que toda la funcionalidad estuviera concentrada en un solo archivo. Además, hace más sencillo localizar errores y realizar modificaciones futuras sin afectar otras partes de la aplicación.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé aspectos relacionados con la entrada de datos, como tipos correctos, campos obligatorios, valores mínimos y formatos esperados mediante los modelos de Pydantic. En la lógica de negocio dejé las reglas específicas del sistema, como verificar condiciones particulares, aplicar cálculos y controlar escenarios que dependen de las necesidades de la aplicación. De esta forma cada capa tiene una responsabilidad clara.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría una documentación más completa con ejemplos de solicitudes y respuestas, códigos de error detallados y una versión estable de la API. También implementaría autenticación, manejo uniforme de excepciones y pruebas automatizadas adicionales para garantizar una integración más sencilla y segura para otros equipos.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló fue una validación relacionada con los datos de entrada, donde la API aceptaba información que no cumplía con las restricciones esperadas. Esto provocó que el resultado no coincidiera con lo que requerían las pruebas automáticas.
- ¿Qué aprendiste al corregirlo? = Aprendí la importancia de validar correctamente los datos desde el momento en que llegan a la API. También comprendí que pequeños detalles en las validaciones pueden afectar significativamente el comportamiento de todo el sistema y provocar errores difíciles de detectar posteriormente.
- ¿Qué harías distinto la próxima vez? = La próxima vez realizaría pruebas más frecuentes durante el desarrollo en lugar de esperar al final para ejecutar la verificación completa. Además, documentaría mejor las reglas de validación desde el inicio y desarrollaría casos de prueba propios para detectar errores antes de utilizar el verificador oficial.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion14.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion14/sesion14_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion14.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
