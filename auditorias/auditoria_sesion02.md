# Bitácora de la Sesión 02 — Gestión en GitHub Web y Métodos HTTP (GET, POST, PUT, DELETE)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Santoyo Sánchez]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [10/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu CRUD de libros responderá exactamente así

> ==============================================================================
VERIFICACIÓN DEL RESULTADO · 8 casos · app.py
==============================================================================
✅ 01. La colección inicia vacía
✅ 02. POST crea el libro con id 1
✅ 03. GET lista el libro creado
✅ 04. GET por id encuentra el libro
✅ 05. PUT reemplaza el libro
✅ 06. DELETE elimina el libro
✅ 07. El libro eliminado ya no existe
✅ 08. PATCH no está implementado: 405, no 404
------------------------------------------------------------------------------
RESULTADO: 8/8 casos correctos. ¡Resultado logrado!
```text
Resultado obtenido: Se ejecutaron satisfactoriamente todas las pruebas de verificación proporcionadas en el cuaderno. La API permitió crear, consultar, actualizar y eliminar libros utilizando almacenamiento en memoria y devolviendo los códigos HTTP esperados.




- Colección vacía → HTTP 200
- POST crea libro con ID 1 → HTTP 201
- GET lista libros → HTTP 200
- GET por ID encuentra libro → HTTP 200
- PUT actualiza libro → HTTP 200
- DELETE elimina libro → HTTP 204
- GET de libro eliminado → HTTP 404
- PATCH no implementado → HTTP 405

```

## 2. Criterios de aceptación

- [X] La colección inicia vacía → HTTP 200
- [X] POST crea el libro con id 1 → HTTP 201
- [X] GET lista el libro creado → HTTP 200
- [X] GET por id encuentra el libro → HTTP 200
- [X] PUT reemplaza el libro → HTTP 200
- [X] DELETE elimina el libro → HTTP 204
- [X] El libro eliminado ya no existe → HTTP 404
- [X] PATCH no está implementado: 405, no 404 → HTTP 405

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI ejecutado en Google Colab, Python 3.x, GitHub como repositorio remoto. |
| **Rol** | La IA actuó como asistente de desarrollo backend y revisión de API REST. |
| **Especificación** | Implementar operaciones CRUD para un recurso llamado "libros" utilizando métodos HTTP estándar y respuestas JSON con códigos de estado apropiados. |
| **Output** | API funcional validada mediante pruebas automatizadas del laboratorio. |

### Prompt que utilicé

```text
Actúa como un desarrollador backend experto en FastAPI. Implementa una API REST para administrar libros. Debe soportar GET, POST, PUT y DELETE utilizando almacenamiento en memoria. Devuelve los códigos HTTP correctos y sigue buenas prácticas REST."
📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI

app = FastAPI(title="Tu CRUD de libros responderá exactamente así")

# Implementa aquí el contrato declarado en el reto.
# Tú decides los modelos, las rutas, las validaciones y el manejo de errores.


```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Se eligió una lista en memoria para almacenar los libros porque el objetivo de la práctica era comprender los métodos HTTP y no la persistencia de datos. Esta solución simplifica las pruebas y facilita la comprensión del flujo CRUD.

- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En la API se validó la estructura de entrada mediante modelos Pydantic, asegurando que los campos requeridos existieran y tuvieran el formato correcto. La búsqueda, actualización y eliminación de registros se manejó dentro de la lógica del servicio.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Agregaría documentación más detallada, autenticación mediante JWT, paginación en las consultas, manejo centralizado de errores y persistencia mediante una base de datos relacional.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
Inicialmente falló la prueba relacionada con la respuesta HTTP del método DELETE, ya que se devolvía un código distinto al esperado.
- ¿Qué aprendiste al corregirlo? = 
Aprendí la importancia de respetar los estándares REST y devolver exactamente los códigos HTTP esperados para cada operación.
- ¿Qué harías distinto la próxima vez? = 
Definiría primero el contrato de la API y los códigos de respuesta antes de comenzar la implementación para evitar correcciones posteriores.


> 

## 6. Evidencia

- **Commit:** [https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion02/sesion02_laboratorio.ipynb]
- **Cuaderno ejecutado:** ==============================================================================
VERIFICACIÓN DEL RESULTADO · 8 casos · app.py
==============================================================================
✅ 01. La colección inicia vacía
✅ 02. POST crea el libro con id 1
✅ 03. GET lista el libro creado
✅ 04. GET por id encuentra el libro
✅ 05. PUT reemplaza el libro
✅ 06. DELETE elimina el libro
✅ 07. El libro eliminado ya no existe
✅ 08. PATCH no está implementado: 405, no 404
------------------------------------------------------------------------------
RESULTADO: 8/8 casos correctos. ¡Resultado logrado!
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion02.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
