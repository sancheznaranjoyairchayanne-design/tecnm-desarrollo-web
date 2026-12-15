# Bitácora de la Sesión 04 — Anatomía RESTful, URIs Nombres y Recursos

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Santoyo Sanchez]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [14/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu jerarquía de recursos responderá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Libros del autor 1
✅ 02. Filtro por género y límite
✅ 03. Un autor inexistente produce 404
✅ 04. La colección completa de libros
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [X] Libros del autor 1 → HTTP 200
- [X] Filtro por género y límite → HTTP 200
- [X] Un autor inexistente produce 404 → HTTP 404
- [X] La colección completa de libros → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de API REST con FastAPI en Python 3. Se trabaja con recursos jerárquicos, rutas RESTful, parámetros de ruta y consulta, manejo de errores HTTP y datos sembrados en memoria.|
| **Rol** |	Actúa como arquitecto y desarrollador backend especializado en diseño de APIs RESTful con FastAPI, aplicando buenas prácticas de nomenclatura de URIs, validación y códigos de estado HTTP.|
| **Especificación** | 	Implementar la ruta GET /api/autores/{autor_id}/libros. Debe devolver los libros pertenecientes al autor solicitado. Si se proporciona genero, filtrar los resultados. Si se proporciona limite, devolver únicamente la cantidad indicada de registros. Si el autor no existe, responder con 404 Not Found y el mensaje "Autor no encontrado". Los datos iniciales deben incluir: Autor 1: Gabriel García Márquez con los libros Cien años de soledad (novela) y Doce cuentos peregrinos (cuento); Autor 2: Julio Cortázar con Rayuela (novela). No utilizar verbos en las rutas; la acción debe definirse mediante el método HTTP GET. |
| **Output** | Código completo y funcional en FastAPI, incluyendo definición de datos, ruta RESTful, filtrado por parámetros de consulta, validación de existencia del autor y respuestas JSON compatibles con el verificador de la sesión. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Tu jerarquía de recursos responderá así")

AUTORES = {
    1: "Gabriel García Márquez",
    2: "Julio Cortázar"
}

LIBROS = [
    {"id": 1, "titulo": "Cien años de soledad", "genero": "novela", "autor_id": 1},
    {"id": 2, "titulo": "Doce cuentos peregrinos", "genero": "cuento", "autor_id": 1},
    {"id": 3, "titulo": "Rayuela", "genero": "novela", "autor_id": 2},
]

@app.get("/api/libros")
def listar_libros():
    return {
        "libros": [
            {"id": l["id"], "titulo": l["titulo"], "genero": l["genero"]}
            for l in LIBROS
        ]
    }

@app.get("/api/autores/{autor_id}/libros")
def libros_autor(
    autor_id: int,
    genero: str | None = None,
    limite: int | None = None
):
    if autor_id not in AUTORES:
        raise HTTPException(status_code=404, detail="Autor no encontrado")

    libros = [l for l in LIBROS if l["autor_id"] == autor_id]

    if genero:
        libros = [l for l in libros if l["genero"] == genero]

    if limite is not None:
        libros = libros[:limite]

    return {
        "autor_id": autor_id,
        "libros": [
            {
                "id": l["id"],
                "titulo": l["titulo"],
                "genero": l["genero"]
            }
            for l in libros
        ]
    }

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura jerárquica de recursos siguiendo principios RESTful. La ruta /api/libros permite acceder a la colección completa de libros, mientras que /api/autores/{autor_id}/libros representa la relación entre autores y sus libros. Esta organización hace que la API sea más intuitiva y fácil de entender para cualquier consumidor.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = En el borde de la API validé que el autor solicitado existiera antes de procesar la petición. Si el identificador no corresponde a un autor registrado, se devuelve un error HTTP 404. También permití el uso de parámetros opcionales para filtrar por género y limitar resultados. La lógica de negocio se encargó de buscar, filtrar y construir la respuesta con los libros correspondientes.
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Agregaría documentación automática más detallada mediante OpenAPI/Swagger, incorporaría paginación para colecciones grandes, validaciones más estrictas sobre los parámetros de entrada y respuestas estandarizadas para facilitar la integración con otros equipos o aplicaciones.

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = Inicialmente tuve problemas con la ruta que obtenía los libros por autor porque la respuesta no seguía exactamente la estructura esperada por el validador. También revisé cuidadosamente la validación del autor inexistente para asegurar que devolviera un error 404
- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de respetar el contrato de la API, ya que pequeñas diferencias en la estructura de la respuesta pueden provocar errores en las pruebas automatizadas. También comprendí mejor cómo modelar relaciones entre recursos utilizando rutas jerárquicas RESTful.

- ¿Qué harías distinto la próxima vez? = Diseñaría primero las rutas y los formatos de respuesta antes de escribir la implementación. Además, realizaría pruebas incrementales después de cada cambio para detectar errores con mayor rapidez y evitar correcciones más complejas al final

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/auditorias/auditoria_sesion04.md)]
- **Cuaderno ejecutado:** [==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. Libros del autor 1
✅ 02. Filtro por género y límite
✅ 03. Un autor inexistente produce 404
✅ 04. La colección completa de libros
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion04.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
