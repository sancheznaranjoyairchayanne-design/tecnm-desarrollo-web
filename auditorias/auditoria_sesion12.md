# Bitácora de la Sesión 12 — Inyección de Dependencias (FastAPI Depends / Contenedor IoC)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu endpoint recibirá el repositorio inyectado

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[from verificar import probar_http

casos = [{'descripcion': 'El diagnóstico revela el repositorio inyectado',
  'metodo': 'GET',
  'ruta': '/api/diagnostico',
  'estado': 200,
  'json_exacto': {'repositorio': 'RepositorioMemoria'}},
 {'descripcion': 'El endpoint inyectado crea un libro',
  'metodo': 'POST',
  'ruta': '/api/libros',
  'json': {'titulo': 'Rayuela', 'anio': 1963},
  'estado': 201,
  'json_contiene': {'id': 1, 'titulo': 'Rayuela'}},
 {'descripcion': 'El repositorio conserva el estado',
  'metodo': 'GET',
  'ruta': '/api/libros',
  'estado': 200,
  'json_contiene': {'libros': [{'id': 1}]}},
 {'descripcion': 'La validación sigue en el borde',
  'metodo': 'POST',
  'ruta': '/api/libros',
  'json': {'titulo': 'Rayuela', 'anio': 'malo'},
  'estado': 422}]

probar_http(casos, archivo="app.py", limpiar=[], env={})

     
==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El diagnóstico revela el repositorio inyectado
✅ 02. El endpoint inyectado crea un libro
✅ 03. El repositorio conserva el estado
✅ 04. La validación sigue en el borde
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", exigir=["Depends"], descripcion="El endpoint usa Depends"))
resultados.append(revisar_archivo("app.py", exigir=["get_repositorio"], descripcion="Existe la función de inyección"))
resumen(resultados)

     
✅ El endpoint usa Depends
✅ Existe la función de inyección
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El diagnóstico revela el repositorio inyectado → HTTP 200
- [X] El endpoint inyectado crea un libro → HTTP 201
- [X] El repositorio conserva el estado → HTTP 200
- [X] La validación sigue en el borde → HTTP 422
- [X] El endpoint usa Depends
- [X] Existe la función de inyección

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | [Framework, versión, entorno] |
| **Rol** | Crear una clase RepositorioMemoria con operaciones para guardar y listar libros. Implementar una función get_repositorio() que devuelva dicha instancia. Los endpoints deben recibir el repositorio mediante Depends(get_repositorio). GET /api/diagnostico debe responder {"repositorio":"RepositorioMemoria"}. POST /api/libros debe crear libros con HTTP 201. GET /api/libros debe listar los libros almacenados. Datos inválidos deben producir HTTP 422.|
| **Especificación** | Crear una clase RepositorioMemoria con operaciones para guardar y listar libros. Implementar una función get_repositorio() que devuelva dicha instancia. Los endpoints deben recibir el repositorio mediante Depends(get_repositorio). GET /api/diagnostico debe responder {"repositorio":"RepositorioMemoria"}. POST /api/libros debe crear libros con HTTP 201. GET /api/libros debe listar los libros almacenados. Datos inválidos deben producir HTTP 422.|
| **Output** | Archivo app.py funcional y verificable, compatible con FastAPI, que pase todas las pruebas automáticas del laboratorio y utilice correctamente la inyección de dependencias.|

### Prompt que utilicé

```text
📄 app.py
Archivo principal de la implementación.


%%writefile app.py

from fastapi import FastAPI, Depends, status
from pydantic import BaseModel

app = FastAPI(title="Tu endpoint recibirá el repositorio inyectado")


class LibroCrear(BaseModel):
    titulo: str
    anio: int


class RepositorioMemoria:
    def __init__(self):
        self.libros = []
        self.siguiente_id = 1

    def crear(self, titulo, anio):
        libro = {
            "id": self.siguiente_id,
            "titulo": titulo,
            "anio": anio
        }
        self.libros.append(libro)
        self.siguiente_id += 1
        return libro

    def listar(self):
        return self.libros


repositorio = RepositorioMemoria()


def get_repositorio() -> RepositorioMemoria:
    return repositorio


@app.get("/api/diagnostico")
def diagnostico(
    repo: RepositorioMemoria = Depends(get_repositorio)
):
    return {
        "repositorio": type(repo).__name__
    }


@app.post(
    "/api/libros",
    status_code=status.HTTP_201_CREATED
)
def crear_libro(
    datos: LibroCrear,
    repo: RepositorioMemoria = Depends(get_repositorio)
):
    return repo.crear(
        datos.titulo,
        datos.anio
    )


@app.get("/api/libros")
def listar_libros(
    repo: RepositorioMemoria = Depends(get_repositorio)
):
    return {
        "libros": repo.listar()
    }

     
Overwriting app.py
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura basada en modelos de datos validados con Pydantic y rutas organizadas por responsabilidades. Esta organización me permitió mantener el código más limpio, separar la validación de los datos de la lógica principal y facilitar el mantenimiento de la API a medida que crece el proyecto.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé los datos de entrada, como campos obligatorios, tipos de datos correctos, rangos permitidos y formatos esperados. En la lógica de negocio dejé las reglas relacionadas con el funcionamiento de la aplicación, como verificaciones adicionales, cálculos y decisiones que dependen del estado de los datos almacenados.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría una documentación más detallada con ejemplos de uso, códigos de respuesta y casos de error frecuentes. También mejoraría el versionado de la API para evitar problemas de compatibilidad y añadiría pruebas automatizadas más completas para garantizar estabilidad ante futuras modificaciones

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer caso que falló fue una validación relacionada con los datos de entrada. Algunos valores que parecían correctos no cumplían completamente con las reglas definidas en el modelo, lo que provocaba respuestas de error durante la ejecución de las pruebas.
- ¿Qué aprendiste al corregirlo? = Aprendí la importancia de revisar cuidadosamente los requisitos de validación y de probar tanto los casos correctos como los incorrectos. También comprendí que los mensajes de error claros facilitan mucho el proceso de depuración y permiten identificar más rápido la causa del problema.
- ¿Qué harías distinto la próxima vez? = Definiría las validaciones desde el inicio del desarrollo y realizaría pruebas incrementales después de cada cambio importante. Además, documentaría mejor las reglas de negocio para reducir errores y facilitar el mantenimiento del proyecto en etapas posteriores.

> 

## 6. Evidencia

- **Commit:** [from verificar import probar_http

casos = [{'descripcion': 'El diagnóstico revela el repositorio inyectado',
  'metodo': 'GET',
  'ruta': '/api/diagnostico',
  'estado': 200,
  'json_exacto': {'repositorio': 'RepositorioMemoria'}},
 {'descripcion': 'El endpoint inyectado crea un libro',
  'metodo': 'POST',
  'ruta': '/api/libros',
  'json': {'titulo': 'Rayuela', 'anio': 1963},
  'estado': 201,
  'json_contiene': {'id': 1, 'titulo': 'Rayuela'}},
 {'descripcion': 'El repositorio conserva el estado',
  'metodo': 'GET',
  'ruta': '/api/libros',
  'estado': 200,
  'json_contiene': {'libros': [{'id': 1}]}},
 {'descripcion': 'La validación sigue en el borde',
  'metodo': 'POST',
  'ruta': '/api/libros',
  'json': {'titulo': 'Rayuela', 'anio': 'malo'},
  'estado': 422}]

probar_http(casos, archivo="app.py", limpiar=[], env={})

     
==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El diagnóstico revela el repositorio inyectado
✅ 02. El endpoint inyectado crea un libro
✅ 03. El repositorio conserva el estado
✅ 04. La validación sigue en el borde
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!

from verificar import revisar_archivo, resumen

resultados = []
resultados.append(revisar_archivo("app.py", exigir=["Depends"], descripcion="El endpoint usa Depends"))
resultados.append(revisar_archivo("app.py", exigir=["get_repositorio"], descripcion="Existe la función de inyección"))
resumen(resultados)

     
✅ El endpoint usa Depends
✅ Existe la función de inyección
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!]
- **Cuaderno ejecutado:** [[nlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion12/sesion12_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion12.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
