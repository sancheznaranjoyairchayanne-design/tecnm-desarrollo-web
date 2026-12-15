# Bitácora de la Sesión 11 — Arquitectura en Capas: Router, Servicio y Capa de Datos

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** El mismo contrato, ahora repartido en capas

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
✅ Existe la capa de router
✅ La app incluye el router
✅ Existe la capa de servicio
✅ Existe la capa de repositorio
------------------------------------------------------------------------------
RESULTADO: 4/4 comprobaciones correctas. ¡Resultado logrado!Pega aquí la salida de la verificación]
```

## 2. Criterios de aceptación

- [X] El listado inicia vacío → HTTP 200
- [X] El servicio crea un libro → HTTP 201
- [X] El listado conserva el contrato → HTTP 200
- [X] La validación del router sigue funcionando → HTTP 422
- [X] Existe la capa de router
- [X] La app incluye el router
- [X] Existe la capa de servicio
- [X] Existe la capa de repositorio

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando Python y FastAPI en Google Colab. La solución debe seguir una arquitectura en capas separando aplicación, router, servicio y repositorio. El almacenamiento será en memoria y se debe mantener el contrato HTTP de la sesión anterior.  |
| **Rol** |Crear los archivos: app.py, router.py, servicio.py y repositorio.py.Tambien El repositorio debe encargarse del almacenamiento de datos en memoria. La aplicación debe incluir el router mediante include_router(),El router debe contener únicamente la exposición HTTP y
Datos inválidos deben responder HTTP 422.|
| **Especificación** |Crear los archivos: app.py, router.py, servicio.py y repositorio.py.Tambien El repositorio debe encargarse del almacenamiento de datos en memoria. La aplicación debe incluir el router mediante include_router(),El router debe contener únicamente la exposición HTTP y
Datos inválidos deben responder HTTP 422.|
| **Output** |  Código funcional que cumpla el contrato HTTP solicitado, pase todas las pruebas automáticas y mantenga separadas las responsabilidades de cada capa.Qué formato exacto esperas de vuelta.|

### Prompt que utilicé

```text
[📄 app.py
Punto de entrada de la aplicación.


%%writefile app.py

from fastapi import FastAPI
from router import router

app = FastAPI(title="Biblioteca por capas")

app.include_router(router)

     
Overwriting app.py
📄 repositorio.py
Capa de acceso a datos.


%%writefile repositorio.py

_libros = []

def obtener_libros():
    return _libros

def guardar_libro(libro):
    _libros.append(libro)
    return libro

     
Overwriting repositorio.py
📄 servicio.py
Capa de lógica de negocio.


%%writefile servicio.py

from repositorio import obtener_libros, guardar_libro

def listar_libros():
    return {"libros": obtener_libros()}

def crear_libro(titulo, anio):
    libros = obtener_libros()

    nuevo_libro = {
        "id": len(libros) + 1,
        "titulo": titulo,
        "anio": anio
    }

    guardar_libro(nuevo_libro)
    return nuevo_libro
     
Overwriting servicio.py
📄 router.py
Capa de exposición HTTP.


%%writefile router.py

from fastapi import APIRouter, status
from pydantic import BaseModel
from servicio import listar_libros, crear_libro

router = APIRouter(prefix="/api")

class LibroEntrada(BaseModel):
    titulo: str
    anio: int

@router.get("/libros")
def obtener_libros_route():
    return listar_libros()

@router.post("/libros", status_code=status.HTTP_201_CREATED)
def crear_libro_route(libro: LibroEntrada):
    return crear_libro(libro.titulo, libro.anio)
     
Overwriting router.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = Elegí una estructura basada en FastAPI con separación entre rutas, modelos de datos y lógica de negocio. Esta organización me permitió mantener el código más limpio, facilitar las pruebas y realizar cambios sin afectar otras partes de la aplicación. Además, el uso de modelos Pydantic ayudó a validar y documentar automáticamente los datos de entrada y salida.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé aspectos relacionados con el formato y la integridad de los datos, como tipos correctos, campos obligatorios y restricciones básicas. En la lógica de negocio dejé las reglas específicas de la aplicación, por ejemplo validaciones relacionadas con procesos, condiciones de operación y decisiones que dependen del estado de los datos
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Añadiría una documentación más detallada con ejemplos de uso, respuestas esperadas y posibles errores. También mejoraría el versionado de la API para evitar incompatibilidades futuras y agregaría más pruebas automatizadas para garantizar estabilidad cuando otros equipos integren sus sistemas.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló estuvo relacionado con la validación de datos de entrada. Algunos valores no cumplían las condiciones esperadas y provocaban que la verificación marcara errores en las respuestas de la API.

- ¿Qué aprendiste al corregirlo? = Aprendí la importancia de revisar cuidadosamente los requisitos antes de programar y de validar los datos desde el inicio. También comprendí que los errores de validación suelen ser más fáciles de detectar cuando se realizan pruebas frecuentes durante el desarrollo.
- ¿Qué harías distinto la próxima vez? = La próxima vez implementaría pruebas unitarias desde las primeras etapas del desarrollo y validaría cada requisito conforme lo voy completando. De esta manera podría detectar errores antes y reducir el tiempo necesario para corregirlos al final del laboratorio.

> 

## 6. Evidencia

- **Commit:** [✅ Existe la capa de router
✅ La app incluye el router
✅ Existe la capa de servicio
✅ Existe la capa de repositorio
------------------------------------------------------------------------------
RESULTADO: 4/4 comprobaciones correctas. ¡Resultado logrado!]
- **Cuaderno ejecutado:** [https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion11/sesion11_laboratorio.ipynb]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion11.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
