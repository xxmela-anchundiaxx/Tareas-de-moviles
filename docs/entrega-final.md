# Presentación escrita de TaskFlow

## 1. Proyecto

- **Nombre:** Anchundia Acosta Melanie Ariana.
- **Repositorio:** https://github.com/xxmela-anchundiaxx/Tareas-de-moviles
- **APK:** [Descargar TaskFlow v1.0.0 (51.7 MB)](https://github.com/xxmela-anchundiaxx/Tareas-de-moviles/releases/tag/v1.0.0)
- **Problema que resuelve:** TaskFlow facilita la organización de actividades académicas y personales. Permite consultar, crear, editar, eliminar y gestionar tareas de manera sencilla.
- **Usuario objetivo:** Estudiantes que necesitan organizar sus actividades y entregas académicas.
- **Historial:** El repositorio cuenta con al menos 16 commits.

## 2. Resultado de la aplicación

### Listado remoto de tareas

![Listado remoto de tareas](capturas/01-lista.png)

La pantalla muestra las tareas obtenidas desde la API, permitiendo buscar y filtrar las actividades pendientes.

### Detalle de una tarea

![Detalle de una tarea](capturas/02-detalle.png)

Permite consultar el título, descripción, prioridad y estado de una tarea, además de ofrecer opciones para editarla, completarla o eliminarla.

### Formulario y validación

![Formulario y validación](capturas/03-formulario.png)

El formulario permite crear nuevas tareas y muestra mensajes de validación cuando los campos obligatorios están vacíos.

### Error recuperable y Reintentar

![Error recuperable y Reintentar](capturas/04-error.png)

La aplicación detecta los problemas de conexión a Internet y ofrece la opción de reintentar la carga de las tareas.

## 3. Cómo funciona

- **Arquitectura:** View → ViewModel → Repository → TaskApiService → API.
- **Tecnologías:** Flutter, Dart, Provider y Dio.
- **API utilizada:** JSONPlaceholder.
- **Endpoint:** https://jsonplaceholder.typicode.com/todos
- **Método GET:** Consultar tareas.
- **Método POST:** Crear tareas.
- **Método PATCH:** Actualizar tareas.
- **Método DELETE:** Eliminar tareas.
- **Flujo comprobado:** Visualización del listado, detalle de tareas, validación del formulario y detección de errores de conexión.
- **Pruebas:** flutter test ejecutó correctamente las cuatro pruebas automatizadas (All tests passed!).
- **Análisis:** flutter analyze no detectó errores en el código (No issues found!).
- **Formato:** Se revisaron 16 archivos sin necesidad de modificaciones.

## 4. Conclusión

Durante las 16 sesiones de desarrollo de TaskFlow se aplicaron conocimientos de programación móvil, consumo de API, arquitectura MVVM, validación de formularios, manejo de errores y control de versiones con GitHub. Como resultado, se obtuvo una aplicación funcional con un APK instalable en Android.