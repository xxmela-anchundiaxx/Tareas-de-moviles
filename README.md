# taskflow

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Alcance de TaskFlow

Problema: necesito organizar actividades académicas y saber cuáles faltan.
Usuario objetivo: estudiante que planifica entregas semanales.

### Historias de usuario y criterios de aceptación
1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   Criterio: la lista muestra título, prioridad y estado de cada tarea.
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   Criterio: al tocar una tarjeta aparece el detalle de la tarea elegida.
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   Criterio: el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   Criterio: los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada para limpiar la lista.
   Criterio: después de confirmar, la tarea desaparece de la lista.

### Modelo de datos
Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas
Lista: tarjetas de tareas y acción para crear.
Detalle: información completa y futuras acciones de editar o eliminar.
Formulario: campos de título, descripción y prioridad.

### Requisitos no funcionales
La navegación debe tener textos comprensibles.
Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API que necesitaremos
GET /tasks        listar tareas
GET /tasks/:id    consultar detalle
POST /tasks       crear tarea
PATCH /tasks/:id  actualizar tarea
DELETE /tasks/:id eliminar tarea

La API concreta se elegirá después. Estas rutas son requisitos, no
direcciones de un servidor ya conectado.
## API de tareas

- **URL base y endpoint:** `https://jsonplaceholder.typicode.com/todos`
- **Filtro aplicado:** `userId=2` (consulta completa: `GET https://jsonplaceholder.typicode.com/todos?userId=2`).
- **Campos recibidos desde la API:** `id` (entero), `userId` (entero), `title` (texto) y `completed` (booleano, mapeado a `isCompleted` en el modelo).
- **Valores completados por defecto en TaskFlow:** Como el endpoint `/todos` de JSONPlaceholder no incluye descripción ni prioridad, `Task.fromJson()` asigna los valores por defecto `'Sin descripción (API)'` y `'Sin prioridad (API)'`.
- **Persistencia temporal:** Marcar o desmarcar una tarea como completada actualiza únicamente la copia en memoria dentro de `RemoteTaskRepository`. Al reiniciar la aplicación o volver a consultar la API, los estados regresan a su valor original del servidor.
## Evidencia de Estados Asíncronos (MVVM + Provider)

La aplicación gestiona los cuatro estados de red mediante `ChangeNotifier`, `context.watch` y `context.read`, diferenciando explícitamente los fallos de conexión de las respuestas válidas sin datos:

1. **Estado de Carga (`loading`):** Se muestra un `CircularProgressIndicator` mientras `Dio` resuelve la petición HTTP. Para verificarlo visualmente sin alterar el código fuente, se limitó la velocidad de red del emulador Android a **EDGE/GSM** desde *Extended Controls > Cellular*.
2. **Estado de Éxito (`success`):** Con conexión activa (`userId = 1`), se renderiza la lista remota de tareas. Al seleccionar un elemento, `GoRouter` navega a la pantalla de detalle mostrando el `id` y `title` correspondientes al ítem tocado.
3. **Estado de Error y Reintento (`error`):** Se provocó activando el **Modo Avión** (desactivando Wi-Fi y datos móviles) en el emulador y pulsando **Actualizar** en la barra superior. La vista muestra el mensaje de fallo de red y habilita exclusivamente el botón **Reintentar**. Al restablecer la conexión y pulsar **Reintentar**, la lista se recupera sin reiniciar la aplicación.
4. **Estado Vacío (`empty`):** Se provocó cambiando temporalmente la constante `userId` a `9999` en `TaskApiService` y ejecutando un *Hot Restart*. Como el servidor devuelve `200 OK` con un arreglo vacío `[]`, la interfaz muestra el mensaje **"Todavía no hay tareas"** y el botón **Actualizar** (sin mostrar el botón *Reintentar*, reservado únicamente para errores). Finalmente, se restauró `userId = 1`.

## Avance Incremental: Formulario de Creación de Tareas (`/new`)

Se implementó la pantalla `TaskFormScreen` junto con su ruta en `GoRouter` y el botón de acceso rápido desde `TaskListScreen` para gestionar la creación de tareas con validación de datos.

### Características implementadas
* **Enrutamiento (`GoRouter`):** Se registró la ruta estática `/new` en `appRouter` y se conectó mediante `context.push<TaskDraft>('/new')` desde un `FloatingActionButton.extended` en la pantalla principal.
* **Controladores y ciclo de vida:** Uso de `TextEditingController` para los campos de título y descripción, liberando memoria correctamente en el método `dispose()`.
* **Validación personalizada (`Form`):** Validaciones en tiempo real (`AutovalidateMode.onUserInteraction`) con mensajes específicos:
  * **Título:** Obligatorio y mínimo 4 caracteres.
  * **Descripción:** Obligatoria y mínimo 10 caracteres.
* **Selector de prioridad:** Implementación de `DropdownButtonFormField<String>` con opciones predefinidas (`Alta`, `Media`, `Baja`).
* **Fecha límite opcional (`showDatePicker`):** Selector de fecha integrado que permite asignar o limpiar una fecha límite sin bloquear el guardado si se deja vacía.
* **Retorno de datos:** Al validar el formulario, se construye un objeto `TaskDraft` y se devuelve a `TaskListScreen` mediante `context.pop(draft)`, mostrando un `SnackBar` de confirmación.

### Evidencias de pruebas realizadas
1. **Validación de errores:** Intento de envío con campos vacíos o incompletos mostrando los mensajes de error personalizados en rojo.
2. **Formulario válido:** Llenado correcto de título, descripción, selección de prioridad y elección de fecha opcional mediante el calendario (`showDatePicker`).
3. **Mensaje de retorno:** Redirección automática a `Mis tareas` con visualización del `SnackBar` confirmando el título de la tarea creada.

## Operaciones CRUD y Persistencia Simulada (Sesión 10)

TaskFlow implementa el ciclo completo de gestión de tareas conectado a la API REST de JSONPlaceholder mediante **Dio**, siguiendo la arquitectura **MVVM**:

- **Crear (`POST /todos`):** Desde el formulario `/new` (`TaskFormScreen`), se envía un mapa JSON con `title`, `completed` y `userId`. Al recibir respuesta exitosa, `TasksViewModel` incorpora la tarea en memoria (conservando localmente `description` y `priority`) y muestra el `SnackBar` *"Tarea creada"*.
- **Editar (`PATCH /todos/:id`):** En `TaskDetailScreen`, el diálogo *"Editar título"* actualiza el recurso en la API usando `Task.copyWith(title: ...)` y refresca la vista tras confirmar el `await` con el `SnackBar` *"Tarea actualizada"*.
- **Eliminar (`DELETE /todos/:id`):** Solicita confirmación mediante un `AlertDialog` antes de ejecutar la petición HTTP; solo si la API responde sin error se remueve la tarea del estado y se navega de vuelta a la lista con `context.pop()`.

### Limitación de JSONPlaceholder (Escrituras Simuladas)
JSONPlaceholder es una API pública de pruebas que **simula** las operaciones `POST`, `PATCH` y `DELETE` devolviendo respuestas HTTP exitosas (`201 Created` o `200 OK`), pero **no persiste los cambios en su base de datos real**. Por este motivo:
1. Los cambios se mantienen sincronizados en el estado en memoria de `RemoteTaskRepository` y `TasksViewModel` mientras la aplicación está abierta.
2. Al reiniciar la aplicación o recargar la lista desde la red (`GET /todos`), las tareas creadas desaparecen y las editadas o eliminadas regresan a su estado original en el servidor.
## Manejo de Excepciones y Control de Envíos

En este avance incremental se implementó una capa de traducción de errores de red y prevención de solicitudes duplicadas en **TaskFlow**:

### 1. Excepciones comprensibles (`TaskFailure`)
* Se creó la clase `TaskFailure` en `lib/core/task_failure.dart` para desacoplar los errores técnicos (`DioException`, `FormatException`) de los mensajes mostrados al usuario.
* En `RemoteTaskRepository` (`lib/features/tasks/data/remote_task_repository.dart`), las operaciones `getTasks`, `createTask`, `updateTask` y `deleteTask` traducen los fallos según su causa:
  * **Tiempo de espera agotado (`connectionTimeout` / `receiveTimeout`):** *"El servidor tardó demasiado."*
  * **Respuesta HTTP con error (`statusCode != null`):** *"La API respondió con HTTP <código>."* (ej. `HTTP 404`).
  * **Sin conexión a internet:** *"Revisa tu conexión a internet."*
  * **Formato inválido (`FormatException`):** *"La API devolvió datos inesperados."*

### 2. Gestión de estado y prevención de envíos duplicados (`TasksViewModel`)
* **`loadTasks`:** Captura específicamente `on TaskFailure` antes del `catch` genérico para asignar `errorMessage` y habilitar el botón **Reintentar** en `TaskListScreen`, dejando los detalles técnicos únicamente en consola mediante `debugPrint`.
* **Bandera `isSaving`:** Se añadió `isSaving` en `TasksViewModel` (restaurada siempre en el bloque `finally`) para deshabilitar los botones de **Guardar tarea**, **Editar título** y **Eliminar tarea** mientras una operación `POST`, `PATCH` o `DELETE` está en curso, evitando solicitudes duplicadas por clics rápidos.

### 3. Evidencias de Simulación de Fallos y Recuperación
| Escenario probado | Comportamiento observado | Captura de evidencia |
| :--- | :--- | :--- |
| **1. Error de red (Sin internet)** | Al activar el modo avión y pulsar **Actualizar**, la app muestra *"Revisa tu conexión a internet."* y ofrece el botón **Reintentar**. | ![Error de red](docs/error_red.png) |
| **2. Error de respuesta HTTP (404)** | Al apuntar temporalmente a `/ruta-inexistente` con conexión activa, la app distingue el fallo del servidor y muestra *"La API respondió con HTTP 404."*. | ![Error HTTP 404](docs/error_http_404.png) |
| **3. Recuperación de carga** | Tras restaurar el endpoint `/todos` y pulsar **Reintentar**, la aplicación recupera y renderiza la lista de tareas sin quedar bloqueada. | ![Recuperación](docs/recuperacion.png) |

## Pruebas Automatizadas

Se implementaron pruebas unitarias y de widgets ejecutables sin conexión mediante `FakeTaskRepository`:

- **`test/task_model_test.dart`**: Verifica la conversión desde JSON (`Task.fromJson`) y la asignación de valores por defecto.
- **`test/tasks_view_model_test.dart`**: Comprueba el estado vacío del `TasksViewModel` y la captura de errores cuando falla `getTasks()`.
- **`test/task_widgets_test.dart`**: Valida que el formulario exija un título antes de guardar y que la lista muestre correctamente su estado vacío sin depender de red.

### Ejecución
```bash
flutter test
## Preferencias locales de usuario

TaskFlow utiliza el paquete `shared_preferences` (`SharedPreferencesAsync`) a través de `UserPreferences` (`lib/core/user_preferences.dart`) para leer y guardar de forma asíncrona el nombre del usuario (`user_name`) desde la pantalla de configuración (`/settings`) y mostrarlo en el encabezado de la lista de tareas (`TaskListScreen`).

* **Valor inicial:** Si no existe un nombre guardado previamente, la aplicación muestra `"Estudiante"` por defecto.
* **Persistencia local:** Al guardar un nombre nuevo y cerrar completamente la aplicación (reinicio en frío), el valor se recupera automáticamente en el siguiente inicio.
* **Alcance y seguridad:** Este mecanismo corresponde **únicamente a una preferencia local de interfaz** almacenada en el dispositivo; **no representa una sesión autenticada**, no gestiona identidad ni permisos, y nunca almacena contraseñas ni tokens.

### Evidencia de persistencia local
* **Antes de reiniciar (guardado):** Se ingresa el nombre personalizado en `/settings`, se pulsa **Guardar** y se refleja en el encabezado de `Mis tareas`.
* **Después de reiniciar (recuperación):** Tras cerrar completamente la aplicación y volver a abrirla, el nombre guardado se mantiene en el encabezado y en el campo de configuración.
## Búsqueda, filtros y accesibilidad

Se implementó el filtrado local en `TasksViewModel` mediante el getter `visibleTasks`, operando directamente sobre la lista cargada en memoria sin realizar consultas adicionales a la API:

- **Búsqueda por título:** filtra las tareas en tiempo real sin distinguir mayúsculas, minúsculas ni espacios laterales (`query`).
- **Filtro de estado ("Solo pendientes"):** permite combinar la búsqueda de texto con tareas no completadas (`onlyPending`) y muestra el mensaje *"No hay resultados para estos filtros."* cuando no hay coincidencias.
- **Limpiar filtros:** el widget `TaskSearchControls` conserva el estado del `TextEditingController` durante las reconstrucciones y restablece tanto el campo visible como los filtros activos mediante `clearFilters()`.
- **Accesibilidad:** se añadieron etiquetas `tooltip` descriptivas en los botones de acción con solo ícono (`Actualizar tareas` y `Configuración`) y se mantuvieron los íconos y textos de respaldo para cada estado.

### Evidencia

#### 1. Filtros activos (búsqueda por texto y "Solo pendientes")
![Filtros activos](filtros_activos.png)

#### 2. Lista restaurada después de pulsar "Limpiar filtros"
![Filtros limpios](filtros_limpios.png)