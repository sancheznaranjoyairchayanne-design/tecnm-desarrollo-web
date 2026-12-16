# Bitácora de la Sesión 28 — Blindaje Web: Cross-Origin Resource Sharing (CORS)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [O. Yahir Sanchez Santoyo]  
**Matrícula:** [23531082]  
**Track:** [Python/FastAPI | PHP 8+]  
**Fecha:** [15/12/2026]

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu CORS se verá así

> Pega aquí la salida de la celda de verificación (los casos en verde) o describe exactamente qué obtuviste.

```text
[==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. El origen autorizado recibe permiso
✅ 02. El preflight autoriza el método
✅ 03. Un origen desconocido no recibe permiso
------------------------------------------------------------------------------


✅ Se usa el middleware CORS
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!]
```

## 2. Criterios de aceptación

- [X] El origen autorizado recibe permiso → HTTP 200
- [X] El preflight autoriza el método → HTTP 200
- [X] Un origen desconocido no recibe permiso → HTTP 200
- [X] Se usa el middleware CORS

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Desarrollo de una API REST utilizando FastAPI, ejecutada en Python 3, dentro del entorno de Google Colab/GitHub Codespaces, siguiendo los requisitos de la Sesión 28 del curso de Desarrollo de Aplicaciones Web. |
| **Rol** | La IA actuó como desarrollador backend especializado en FastAPI, apoyando en el diseño, implementación, depuración y validación de la aplicación.|
| **Especificación** | Se definieron las rutas API necesarias, entradas y salidas mediante modelos de datos, validaciones de campos, respuestas HTTP apropiadas (200, 201, 400, 404 y otros según correspondiera), configuración de CORSMiddleware para permitir solicitudes entre orígenes y cumplimiento de las pruebas automáticas del laboratorio.|
| **Output** | 	Archivo app.py funcional que utilice CORSMiddleware y supere todas las pruebas de verificación automática del laboratorio. |

### Prompt que utilicé

```text
[📄 app.py
Archivo principal de la implementación.


%%writefile app.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="Tu CORS se verá así")

# Lista blanca de orígenes autorizados
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.ejemplo.com"],
    allow_credentials=False,
    allow_methods=["GET", "POST", "OPTIONS"],
    allow_headers=["Content-Type", "Authorization"],
)

@app.get("/api/libros")
def obtener_libros():
    return {"libros": []}

     
Overwriting app.py]
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué? = 
Elegí una estructura simple basada en una aplicación FastAPI con una única ruta (/api/libros) y la configuración de CORS mediante CORSMiddleware. Tomé esta decisión porque el objetivo principal de la práctica era demostrar el funcionamiento de CORS y no desarrollar una lógica de negocio compleja. Mantener una estructura sencilla facilitó la validación de los requisitos del contrato.
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio? = 
En el borde de la API validé los orígenes autorizados, los métodos permitidos y los encabezados aceptados mediante la configuración de CORS. La lógica de negocio se limitó a devolver la respuesta JSON con la lista de libros. De esta forma, la seguridad de acceso quedó separada de la funcionalidad de la aplicación.

- ¿Qué cambiarías si mañana otro equipo consumiera tu API? = Implementaría una configuración más flexible para la lista de orígenes autorizados utilizando variables de entorno o archivos de configuración. También documentaría los endpoints y las políticas CORS para que otros equipos puedan integrar la API de forma más sencilla y segura

> 

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero? = 
El primer aspecto que revisé fue la autorización del origen permitido. Inicialmente no tenía configurado correctamente el middleware CORS, por lo que la respuesta no incluía los encabezados esperados por el navegador.

- ¿Qué aprendiste al corregirlo? = 
Aprendí que no basta con que una ruta responda con código HTTP 200. Para que una aplicación web pueda consumir la API desde otro origen, es necesario configurar correctamente los encabezados CORS. También comprendí mejor el papel de las solicitudes preflight mediante el método OPTIONS.

- ¿Qué harías distinto la próxima vez? = Definiría desde el inicio el contrato técnico antes de programar y revisaría los requisitos de seguridad junto con las rutas de la API. Esto me permitiría evitar errores de configuración y completar la implementación de manera más rápida y ordenada.

> 

## 6. Evidencia

- **Commit:** [[enlace al commit](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/edit/main/auditorias/auditoria_sesion28.md)]
- **Cuaderno ejecutado:** [[enlace al cuaderno en tu fork](https://github.com/sancheznaranjoyairchayanne-design/tecnm-desarrollo-web/blob/main/laboratorios/sesion28/sesion28_laboratorio.ipynb)]
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion28.html

---
**Firma digital:** [sancheznaranjoyairchayanne-design]
