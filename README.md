# TaskFlow – Aplicación móvil de gestión de tareas

## 1. Descripción del proyecto

**TaskFlow** es una aplicación móvil desarrollada con Flutter que permite organizar y gestionar actividades académicas y personales desde un dispositivo Android.

El proyecto surge de la necesidad de organizar las actividades pendientes, consultar sus detalles y conocer cuáles han sido completadas. La aplicación permite visualizar tareas, buscar por título, aplicar filtros, registrar nuevas actividades, editar información y eliminar tareas.

Está dirigida principalmente a estudiantes que necesitan planificar sus entregas semanales y mantener un mejor control de sus responsabilidades académicas.

### Problema identificado

Los estudiantes suelen manejar diferentes actividades, trabajos y entregas académicas, lo que puede dificultar la organización y el seguimiento de sus pendientes. TaskFlow busca facilitar esta organización mediante una aplicación móvil sencilla e intuitiva.

### Usuario objetivo

Estudiante que necesita organizar sus actividades académicas, planificar entregas semanales y consultar el estado de sus tareas pendientes.

---

## 2. Historias de usuario y criterios de aceptación

1. **Listar tareas:** Como estudiante, quiero visualizar mis tareas para conocer las actividades que debo realizar.
   **Criterio de aceptación:** La lista muestra el título, la prioridad y el estado de cada tarea.

2. **Consultar detalles:** Como estudiante, quiero abrir una tarea para conocer su descripción completa.
   **Criterio de aceptación:** Al seleccionar una tarjeta se muestra el detalle de la tarea elegida.

3. **Crear tareas:** Como estudiante, quiero registrar nuevas tareas para organizar mis pendientes.
   **Criterio de aceptación:** El formulario valida los datos y permite incorporar la tarea a la lista.

4. **Editar tareas:** Como estudiante, quiero modificar la información de una tarea para corregir sus datos.
   **Criterio de aceptación:** Los cambios realizados se reflejan en la lista y en el detalle.

5. **Eliminar tareas:** Como estudiante, quiero eliminar tareas que ya no necesito para mantener organizada mi lista.
   **Criterio de aceptación:** Después de confirmar la eliminación, la tarea desaparece de la lista.

---

## 3. Modelo de datos

La aplicación utiliza el modelo `Task`, que representa la información de cada actividad.

| Campo | Tipo de dato | Descripción |
|---|---|---|
| id | Entero | Identificador único de la tarea. |
| title | Texto | Título de la actividad. |
| description | Texto | Descripción de la tarea. |
| priority | Texto | Prioridad: Alta, Media o Baja. |
| isCompleted | Booleano | Indica si la tarea está completada. |
| userId | Entero | Identificador del usuario de prueba. |

La información recibida desde la API se transforma mediante `Task.fromJson()`. Los campos de descripción y prioridad se completan localmente porque el servicio JSONPlaceholder no proporciona esos atributos.

---

## 4. Requisitos del sistema

Para ejecutar TaskFlow se necesitan los siguientes componentes:

- Flutter SDK 3.x o superior.
- Dart SDK.
- Android SDK.
- Android Studio o Visual Studio Code.
- Emulador Android o dispositivo físico.
- Conexión a Internet para consultar los datos de la API.

---

## 5. Instalación y ejecución

Para descargar y ejecutar el proyecto, seguir los siguientes pasos.

### 5.1. Clonar el repositorio

```bash
git clone https://github.com/xxmela-anchundiaxx/Tareas-de-moviles.git
```

### 5.2. Ingresar a la carpeta del proyecto

```bash
cd Tareas-de-moviles
```

### 5.3. Instalar las dependencias

```bash
flutter pub get
```

### 5.4. Verificar los dispositivos disponibles

```bash
flutter devices
```

### 5.5. Ejecutar la aplicación

```bash
flutter run
```

---

## 6. Arquitectura del proyecto

TaskFlow utiliza una arquitectura basada en **MVVM (Model-View-ViewModel)**, complementada con el patrón Repository y el uso de Provider para la gestión del estado.

La comunicación entre sus componentes sigue el siguiente flujo:

**View → ViewModel → Repository → TaskApiService → API REST**

### Componentes de la arquitectura

- **View:** contiene las pantallas e interfaces que utiliza el usuario, como la lista de tareas, el detalle, el formulario y la configuración.
- **ViewModel:** administra el estado de la aplicación y la lógica de presentación mediante `ChangeNotifier`.
- **Repository:** centraliza el acceso a los datos y conecta la lógica de la aplicación con los servicios externos.
- **TaskApiService:** realiza las solicitudes HTTP utilizando la biblioteca Dio.
- **API REST:** proporciona los datos de las tareas mediante el servicio JSONPlaceholder.

Esta arquitectura permite separar las responsabilidades, facilitar el mantenimiento del código y mejorar la organización del proyecto.

---

## 7. API y conexión con el servicio externo

TaskFlow utiliza **JSONPlaceholder**, un servicio REST público que permite realizar pruebas de consumo de API sin necesidad de implementar un servidor propio.

### Información de la API

- **Servicio:** JSONPlaceholder.
- **URL base:** `https://jsonplaceholder.typicode.com`
- **Recurso utilizado:** `/todos`
- **Método principal de consulta:** GET.
- **Filtro aplicado:** `userId=1` en las pruebas documentadas, salvo que se indique temporalmente otro valor en `TaskApiService`.

### Endpoint de consulta

```http
GET https://jsonplaceholder.typicode.com/todos?userId=1
```

### Campos recibidos

| Campo JSON | Tipo | Descripción |
|---|---|---|
| id | Integer | Identificador de la tarea. |
| userId | Integer | Identificador del usuario. |
| title | String | Título de la tarea. |
| completed | Boolean | Estado de finalización. |

El campo `completed` recibido desde la API se transforma en `isCompleted` dentro del modelo de TaskFlow.

### Valores completados localmente

Como JSONPlaceholder no proporciona los campos de descripción y prioridad, la aplicación utiliza valores predeterminados:

- **description:** `Sin descripción (API)`.
- **priority:** `Sin prioridad (API)`.

### Endpoints utilizados para las operaciones CRUD

| Método HTTP | Endpoint | Operación |
|---|---|---|
| GET | `/todos?userId=1` | Consultar tareas. |
| GET | `/todos/:id` | Consultar una tarea. |
| POST | `/todos` | Crear una tarea. |
| PATCH | `/todos/:id` | Actualizar una tarea. |
| DELETE | `/todos/:id` | Eliminar una tarea. |

---

## 8. Funcionalidades implementadas

### 8.1. Lista de tareas

La pantalla principal permite visualizar las tareas obtenidas desde la API. Cada tarjeta presenta información importante, como el título y el estado de la actividad.

También incorpora opciones para actualizar la información, acceder a la configuración y crear nuevas tareas.

### 8.2. Detalle de tareas

Al seleccionar una tarea, la aplicación utiliza GoRouter para navegar hacia su pantalla de detalle.

Esta pantalla presenta información de la tarea seleccionada, incluyendo su identificador y título, además de las acciones disponibles para gestionar su información.

### 8.3. Formulario de creación de tareas

Se implementó `TaskFormScreen`, una pantalla que permite registrar nuevas actividades mediante la ruta `/new`.

Sus características principales son:

- Campo para ingresar el título.
- Campo para escribir la descripción.
- Selector de prioridad con las opciones Alta, Media y Baja.
- Selector de fecha límite opcional mediante `showDatePicker`.
- Validación de los campos antes de guardar.
- Mensaje de confirmación mediante `SnackBar`.

### Validaciones del formulario

- El título es obligatorio y debe tener al menos 4 caracteres.
- La descripción es obligatoria y debe tener al menos 10 caracteres.
- La prioridad se selecciona entre las opciones disponibles.
- La fecha límite es opcional.

Se utilizan `TextEditingController` para administrar los campos de texto y el método `dispose()` para liberar correctamente los recursos.

Al completar el formulario, se construye un objeto `TaskDraft` y se devuelve a la pantalla principal mediante `context.pop(draft)`.

### 8.4. Edición de tareas

La aplicación permite modificar el título de una tarea desde su pantalla de detalle.

La actualización se realiza mediante una solicitud PATCH y, al recibir una respuesta exitosa, se actualiza el estado de la aplicación y se muestra el mensaje de confirmación correspondiente.

### 8.5. Eliminación de tareas

La eliminación solicita confirmación al usuario mediante un `AlertDialog`.

Después de confirmar, se realiza la solicitud DELETE. Si la operación finaliza correctamente, la tarea se elimina del estado local y la aplicación regresa a la lista principal.

---

## 9. Persistencia y limitaciones de JSONPlaceholder

JSONPlaceholder es una API de pruebas que simula las operaciones de escritura. Aunque responde correctamente a las solicitudes POST, PATCH y DELETE, no guarda permanentemente los cambios en su base de datos real.

Por esta razón, TaskFlow administra temporalmente las modificaciones dentro de la aplicación mediante `RemoteTaskRepository` y `TasksViewModel`.

### Limitaciones identificadas

1. Las tareas creadas se incorporan al estado en memoria mientras la aplicación permanece abierta.
2. Las modificaciones realizadas se reflejan temporalmente en la interfaz.
3. Las tareas eliminadas desaparecen del estado local después de recibir una respuesta exitosa.
4. Al reiniciar la aplicación o volver a consultar la API, los datos originales del servidor se recuperan.
5. Los cambios realizados mediante POST, PATCH y DELETE no representan una persistencia permanente en el servidor.

La aplicación utiliza esta API con fines académicos y de aprendizaje sobre el consumo de servicios REST.

---

## 10. Gestión de estados asíncronos

TaskFlow implementa cuatro estados principales para gestionar las respuestas de la API mediante Provider, `ChangeNotifier`, `context.watch` y `context.read`.

### 10.1. Estado de carga (Loading)

Mientras se realiza una solicitud HTTP mediante Dio, se presenta un indicador visual `CircularProgressIndicator`.

Para comprobar este estado se limitó temporalmente la velocidad de conexión del emulador Android a EDGE/GSM desde:

`Extended Controls > Cellular`.

### 10.2. Estado de éxito (Success)

Cuando la API responde correctamente, la aplicación muestra la lista de tareas obtenidas desde el servidor.

Al seleccionar una tarjeta, GoRouter permite navegar hacia el detalle correspondiente.

### 10.3. Estado de error (Error)

Cuando no existe conexión a Internet o se produce un error en la solicitud, la aplicación presenta un mensaje comprensible para el usuario.

Se habilita la opción **Reintentar**, que permite realizar nuevamente la consulta sin necesidad de cerrar la aplicación.

### 10.4. Estado vacío (Empty)

Cuando la API devuelve una respuesta exitosa con un arreglo vacío `[]`, la aplicación muestra el mensaje:

**"Todavía no hay tareas".**

Para comprobar este comportamiento se modificó temporalmente el `userId` a `9999` en `TaskApiService`, realizando posteriormente un Hot Restart.

En este escenario se muestra el botón Actualizar y no el botón Reintentar, ya que la respuesta del servidor fue válida y no ocurrió un error de conexión.

Finalmente, se restauró el identificador de usuario utilizado normalmente.

---

## 11. Manejo de excepciones y prevención de solicitudes duplicadas

Se implementó una capa de manejo de errores para mejorar la experiencia del usuario y evitar que los fallos técnicos se presenten directamente en la interfaz.

### 11.1. Clase TaskFailure

Se creó la clase `TaskFailure` en:

`lib/core/task_failure.dart`

Esta clase permite traducir errores técnicos de Dio y problemas de formato en mensajes comprensibles.

Los principales escenarios contemplados son:

| Tipo de error | Mensaje mostrado |
|---|---|
| Tiempo de espera agotado | El servidor tardó demasiado. |
| Error HTTP | La API respondió con HTTP y su código correspondiente. |
| Sin conexión | Revisa tu conexión a internet. |
| Formato inválido | La API devolvió datos inesperados. |

### 11.2. Control de solicitudes

En `TasksViewModel` se implementó la variable `isSaving`, que permite controlar las operaciones de creación, edición y eliminación.

Mientras una solicitud se encuentra en ejecución, los botones correspondientes permanecen deshabilitados para evitar envíos duplicados.

Además, se utiliza un bloque `finally` para restaurar el estado de la variable una vez finalizada la operación.

---

## 12. Preferencias locales de usuario

TaskFlow utiliza el paquete `shared_preferences` mediante `SharedPreferencesAsync` para almacenar el nombre del usuario en el dispositivo.

La implementación se encuentra en:

`lib/core/user_preferences.dart`

### Características

- **Nombre predeterminado:** si no existe un nombre guardado, se muestra `Estudiante`.
- **Almacenamiento local:** el nombre se guarda mediante la clave `user_name`.
- **Configuración:** permite modificar el nombre desde la pantalla `/settings`.
- **Recuperación:** el nombre guardado se recupera al volver a abrir la aplicación.
- **Presentación:** el nombre personalizado aparece en el encabezado de la lista de tareas.

### Alcance y seguridad

Esta funcionalidad corresponde únicamente a una preferencia local de interfaz. No representa un sistema de autenticación, no administra permisos y no almacena contraseñas ni tokens.

---

## 13. Búsqueda, filtros y accesibilidad

Se implementó un sistema de búsqueda y filtrado local mediante el getter `visibleTasks` de `TasksViewModel`.

### Funcionalidades

- **Búsqueda por título:** permite encontrar tareas mediante texto, sin distinguir entre mayúsculas y minúsculas.
- **Filtro de pendientes:** permite visualizar únicamente las tareas que todavía no han sido completadas.
- **Filtros combinados:** permite utilizar la búsqueda de texto junto con el filtro de tareas pendientes.
- **Limpiar filtros:** restablece el texto de búsqueda y las opciones de filtrado mediante `clearFilters()`.
- **Mensaje sin resultados:** cuando no existen coincidencias se muestra el mensaje `No hay resultados para estos filtros.`.

### Accesibilidad

Se incorporaron etiquetas `tooltip` descriptivas en botones que utilizan únicamente iconos, como las acciones de actualizar tareas y acceder a configuración.

También se mantienen textos e indicadores visuales para facilitar la comprensión de los diferentes estados de la aplicación.

---

## 14. Pruebas funcionales realizadas

Se realizaron pruebas para comprobar el funcionamiento de las principales características de TaskFlow.

| Prueba | Resultado esperado |
|---|---|
| Consultar lista de tareas | Mostrar las tareas obtenidas desde la API. |
| Abrir una tarea | Mostrar el detalle del elemento seleccionado. |
| Crear una tarea | Validar el formulario y agregar la tarea al estado local. |
| Editar una tarea | Actualizar temporalmente el título. |
| Eliminar una tarea | Solicitar confirmación y retirar la tarea de la lista. |
| Desactivar Internet | Mostrar un mensaje de error y habilitar Reintentar. |
| Recuperar Internet | Volver a cargar las tareas correctamente. |
| Consultar usuario sin tareas | Mostrar el estado vacío. |
| Buscar una tarea | Mostrar los resultados coincidentes. |
| Filtrar pendientes | Mostrar únicamente las tareas no completadas. |
| Guardar nombre de usuario | Recuperar el nombre después de reiniciar la aplicación. |

---

## 15. Pruebas automatizadas

Se implementaron pruebas unitarias y de widgets utilizando `FakeTaskRepository`, lo que permite comprobar diferentes comportamientos sin depender de una conexión real a Internet.

### Archivos de pruebas

- **`test/task_model_test.dart`:** verifica la conversión de datos JSON mediante `Task.fromJson()` y la asignación de valores predeterminados.
- **`test/tasks_view_model_test.dart`:** comprueba el estado vacío del ViewModel y el manejo de errores cuando falla la consulta de tareas.
- **`test/task_widgets_test.dart`:** valida que el formulario exija un título antes de guardar y que la lista muestre correctamente el estado vacío.

### Comandos de verificación

**Análisis estático del código:**

```bash
flutter analyze
```

**Ejecución de pruebas automatizadas:**

```bash
flutter test
```

Estos comandos permiten identificar problemas en el código y comprobar el funcionamiento de las pruebas implementadas.

---

## 16. Evidencias de funcionamiento

En esta sección se presentan las capturas de pantalla que permiten comprobar el funcionamiento de las principales características de TaskFlow.

### 16.1. Lista de tareas

![Lista de tareas](docs/lista_tareas.png)

Muestra la pantalla principal con las tareas disponibles y sus respectivos datos.

### 16.2. Detalle de una tarea

![Detalle de tarea](docs/detalle_tarea.png)

Presenta la información de una tarea seleccionada desde la lista principal.

### 16.3. Formulario de creación

![Formulario de creación](docs/formulario_tarea.png)

Muestra los campos de título, descripción, prioridad y fecha límite opcional.

### 16.4. Validaciones del formulario

![Validaciones del formulario](docs/validacion_formulario.png)

Evidencia los mensajes de validación cuando se intenta guardar información incompleta o incorrecta.

### 16.5. Error de conexión

![Error de red](docs/error_red.png)

Muestra el mensaje presentado cuando el dispositivo no tiene conexión a Internet.

### 16.6. Error HTTP 404

![Error HTTP 404](docs/error_http_404.png)

Presenta el comportamiento de la aplicación ante una respuesta HTTP de recurso no encontrado.

### 16.7. Recuperación de conexión

![Recuperación de conexión](docs/recuperacion.png)

Muestra cómo la aplicación recupera la información después de restablecer la conexión y utilizar la opción Reintentar.

### 16.8. Búsqueda y filtros activos

![Filtros activos](docs/filtros_activos.png)

Muestra la aplicación utilizando la búsqueda por texto y el filtro de tareas pendientes.

### 16.9. Filtros restablecidos

![Filtros limpios](docs/filtros_limpios.png)

Presenta la lista de tareas después de utilizar la opción Limpiar filtros.

---

## 17. Conclusión

El desarrollo de TaskFlow permitió aplicar conocimientos de programación móvil utilizando Flutter, así como implementar una arquitectura MVVM para organizar las responsabilidades de la aplicación.

Durante el desarrollo se trabajó con el consumo de servicios REST mediante Dio, la gestión de estados con Provider, la navegación con GoRouter y el almacenamiento de preferencias locales.

Además, se implementaron funcionalidades de creación, consulta, edición y eliminación de tareas, junto con validaciones, filtros y manejo de errores.

Finalmente, las pruebas funcionales y automatizadas permitieron comprobar diferentes escenarios de funcionamiento, fortaleciendo los conocimientos adquiridos en el desarrollo de aplicaciones móviles.

---

## 18. Repositorio

**GitHub:** https://github.com/xxmela-anchundiaxx/Tareas-de-moviles

**Tecnologías utilizadas:**

- Flutter.
- Dart.
- Provider.
- Dio.
- GoRouter.
- SharedPreferences.
- JSONPlaceholder.
- Android SDK.