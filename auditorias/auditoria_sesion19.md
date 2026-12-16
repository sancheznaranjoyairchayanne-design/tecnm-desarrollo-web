# Bitácora de la Sesión 19 — Sanitización de Entradas, Prevención de XSS e Inyecciones

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]


---

## 1. Resultado al que llegué

**Resultado esperado:** Tu API neutralizará el HTML peligroso

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Un comentario normal se guarda
✅ 02. El script se neutraliza
✅ 03. El listado tampoco devuelve scripts
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!


Todos los casos pasaron correctamente.
]
```

## 2. Criterios de aceptación

- [X] Un comentario normal se guarda → HTTP 201
- [X] El script se neutraliza → HTTP 201
- [X] El listado tampoco devuelve scripts → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando Python, FastAPI, Pydantic y almacenamiento en memoria durante la ejecución. |
| **Rol** |La IA actuó como asistente técnico especializado en desarrollo backend y seguridad web. |
| **Especificación** | Implementar POST y GET para comentarios, neutralizar HTML peligroso, devolver códigos HTTP correctos y mantener compatibilidad con el verificador.|
| **Output** | Respuestas JSON seguras donde las etiquetas HTML aparezcan escapadas y no ejecutables.|

### Prompt que utilicé

```text
[
"Ayúdame a implementar una API REST con FastAPI que permita crear y listar comentarios.
Debe escapar cualquier HTML recibido en el campo texto para evitar ataques XSS.
Necesito cumplir los criterios de aceptación del laboratorio y devolver los códigos HTTP correctos".
- ### 📄 `app.py`

Archivo principal de la implementación.

%%writefile app.py
from fastapi import FastAPI

app = FastAPI(title="Tu API neutralizará el HTML peligroso")

# Implementa aquí el contrato declarado en el reto.
# Tú decides los modelos, las rutas, las validaciones y el manejo de errores.
]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura sencilla basada en modelos Pydantic para representar las solicitudes y respuestas de la API. Como el objetivo principal era demostrar el proceso de sanitización y no la persistencia de datos, utilicé una lista en memoria para almacenar los comentarios.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = La validación de entrada se realizó en el borde de la API para asegurar que el campo de texto existiera y fuera del tipo esperado. Por otro lado, la lógica de negocio se encargó de escapar los caracteres especiales antes de almacenar o devolver la información
- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = 
Si otro equipo tuviera que consumir esta API en el futuro, consideraría implementar una base de datos real, agregar autenticación y documentar formalmente los contratos mediante OpenAPI para facilitar la integración.


> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = El primer error que encontré fue que el comentario se almacenaba exactamente como era enviado por el usuario. Esto provocaba que el contenido incluyera etiquetas HTML potencialmente ejecutables
- ¿Qué aprendiste al corregirlo? 
También aprendí que la seguridad debe considerarse desde el diseño inicial de la aplicación y no únicamente cuando aparecen fallos durante las pruebas.
- ¿Qué harías distinto la próxima vez? = La próxima vez incorporaría pruebas automatizadas desde el principio para verificar que los datos siempre se almacenen y devuelvan de forma segura.

> 

## 6. Evidencia

- **Commit:** [
https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web
]
- **Cuaderno ejecutado:** [
https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/tree/main/laboratorios/sesion19
]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion19.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
