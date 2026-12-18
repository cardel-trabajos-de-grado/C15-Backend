# Backend

Código en Django del servidor de un prototipo que recomienda rutinas de ejercicio cardiovascular.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Desarrollo de prototipo de sistema de recomendación para rutina de ejercicio cardiovascular |
| Autor | Paola Andrea Lenis Franco |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C15-Backend](https://github.com/cardel-trabajos-de-grado/C15-Backend): servicios en Django<br>[C15-Frontend-TG](https://github.com/cardel-trabajos-de-grado/C15-Frontend-TG): aplicación móvil en Ionic |
| Repositorio original | [PaolaLenis/Backend](https://github.com/PaolaLenis/Backend) |

## De qué trata

El trabajo desarrolla un prototipo de sistema de recomendación para rutinas de ejercicio cardiovascular. Este repositorio define los datos del sistema: las personas, sus preferencias, las enfermedades con su rutina y las opiniones. La aplicación móvil está en [C15-Frontend-TG](https://github.com/cardel-trabajos-de-grado/C15-Frontend-TG).

El código está incompleto. Sus aplicaciones no están registradas en el proyecto Django y el algoritmo de recomendación no aparece en los archivos publicados.

## Cómo funciona

| Aplicación | Datos |
|---|---|
| `usuarios` | Nombre, correo, edad, género, peso, altura y enfermedad |
| `enfermedades` | Nombre, descripción, calificación, etiquetas y rutina, más el registro de enfermedades por usuario |
| `preferencias` | Lista de etiquetas por usuario |
| `opiniones` | Usuario que opina |
| `tags` | Etiquetas |

Las aplicaciones `usuarios`, `opiniones`, `preferencias` y `tags` tienen vistas de Django REST Framework para listar, crear, consultar y actualizar registros. Cada petición lleva en la cabecera `Authorization` un token de Firebase, que `backend/backend/permisos.py` verifica.

Al listar opiniones, la vista compara el campo `like` con un valor pronosticado e imprime en la consola la exactitud, la matriz de confusión y el reporte de clasificación.

## Tecnologías

- Python, Django 3.2 y Django REST Framework
- `firebase_admin` para la autenticación
- NumPy y scikit-learn para las métricas
- Campos `ArrayField`, propios de PostgreSQL

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `backend/` | Proyecto Django y permisos |
| `enfermedades/api/` | Segundo proyecto Django |
| `enfermedades/apis/` | Modelos de enfermedades |
| `usuarios/`, `opiniones/`, `preferencias/`, `tags/` | Modelos, serializadores, vistas y rutas |
| `package.json`, `usuarios/node_modules/` | Dependencias de Node.js, sin código que las use |

## Cómo ejecutarlo

El repositorio no trae instrucciones ni lista de dependencias, y no funciona tal como está. Por lo que muestra el código, para ponerlo en marcha hace falta:

1. Instalar Django 3.2, Django REST Framework, `firebase-admin`, NumPy, scikit-learn y un conector de PostgreSQL.
2. Registrar las aplicaciones en `settings.py` y sus rutas en `urls.py`.
3. Cambiar la base de datos de SQLite a PostgreSQL.
4. Guardar las credenciales de un proyecto de Firebase en `credenciales.json`.
5. Corregir las diferencias entre modelos y vistas que se listan abajo.

## Limitaciones

- `backend/backend/urls.py` solo publica la ruta de administración.
- El modelo de opiniones no tiene los campos `like`, `valor` y `enfermedad` que usa su vista.
- Las vistas de preferencias importan `BackendTG.permisos`, un módulo que no está en el repositorio.

## Licencia

El repositorio no declara licencia. `package.json` trae el valor `ISC`.
