# Recordatorios App (Flutter)

Aplicación móvil de recordatorios construida con **Flutter** y **Dart**.

## Funciones incluidas (Paso 1)
- Crear recordatorios con título, fecha, hora y nivel de prioridad (Baja, Media, Alta).
- Agrupar recordatorios en **Hoy**, **Próximos** y **Completados**.
- Marcar como completado y deslizar para eliminar.
- Guardar los datos localmente en el dispositivo con `shared_preferences`.

## Estructura del proyecto
- `pubspec.yaml`: Dependencias (`shared_preferences`, `intl`).
- `lib/main.dart`: Punto de entrada de la aplicación.
- `lib/models/reminder.dart`: Modelo de datos del recordatorio y serialización JSON.
- `lib/services/reminder_storage.dart`: Lectura y guardado local en el dispositivo.
- `lib/screens/home_screen.dart`: Pantalla principal con secciones y acciones.
- `lib/widgets/add_reminder_sheet.dart`: Formulario inferior para crear recordatorios.

## Cómo ejecutarlo en tu computadora
1. Instala el SDK de Flutter y un editor (como Visual Studio Code o Android Studio).
2. Clona o descarga este repositorio en tu equipo.
3. Abre una terminal en la carpeta del proyecto y ejecuta:
   ```bash
   flutter pub get
   flutter run
# recordatorios_app