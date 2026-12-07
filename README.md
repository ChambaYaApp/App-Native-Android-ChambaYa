# ChambaYa - App Android nativa

App móvil Android de **ChambaYa**, una plataforma que conecta **contratantes** con **chambeadores** para trabajos temporales o por turnos. Está hecha en Kotlin con Jetpack Compose y consume el [Backend de ChambaYa](https://github.com/ChambaYaApp/Backend-ChambaYa).

## Funcionalidades

- Registro e inicio de sesión (incluye inicio con Google)
- Home con mapa de trabajos cercanos
- Turnos: publicar, postular y gestionar el estado de los trabajos
- Mensajes entre contratante y chambeador
- Notificaciones
- Perfil, cambio de contraseña y reputación (calificaciones)
- Billetera con pagos

## Tecnologías

- Kotlin y Jetpack Compose (Material 3)
- Navigation Compose y ViewModels
- Retrofit + OkHttp para consumir la API
- Room para datos locales
- Google Maps Compose y Play Services (mapa y ubicación)
- Credential Manager / Google Sign-In
- Gradle (Kotlin DSL)

## Estructura

```txt
app/src/main/java/com/example/chambape/
├── data/          # API (Retrofit), DTOs, mappers, repositorios, ubicación
├── domain/        # modelos y contratos de repositorio
├── presentation/  # pantallas y ViewModels (auth, home, shifts, messages, notifications, profile)
├── ui/theme/      # tema de la app
└── di/            # inyección de dependencias (RemoteModule.kt define la URL del backend)
```

## Requisitos

- Android Studio reciente
- JDK 17
- Android 7.0 (API 24) o superior
- Una API Key de Google Maps
- Un `google-services.json` de tu proyecto Firebase

## Cómo ejecutarlo

1. Clona el repo y abre la carpeta en Android Studio.
2. Crea `local.properties` en la raíz con tu clave de Maps:
   ```properties
   MAPS_API_KEY=tu_api_key
   ```
3. Copia tu `google-services.json` en `app/`.
4. Si usas un backend local, cambia `BASE_URL` en `di/RemoteModule.kt`. Desde el emulador Android, el localhost del PC es `http://10.0.2.2:8080/api/v1/`.
5. Ejecuta la app o compila el APK:
   ```bash
   ./gradlew assembleDebug
   ```

## CI/CD

El workflow `.github/workflows/firebase-distribute.yml` compila el APK de debug y lo sube a **Firebase App Distribution** en cada push a `develop`. Necesita estos secrets en el repo: `GOOGLE_SERVICES_JSON`, `MAPS_API_KEY` y las credenciales de Firebase que usa el workflow.

## Ramas

- `develop`: rama de trabajo
- `main`: rama estable
- `fix/*`: correcciones y mejoras por módulo

## Repos relacionados

- [Backend-ChambaYa](https://github.com/ChambaYaApp/Backend-ChambaYa)
- [MultiPlatform-App-Chambaya](https://github.com/ChambaYaApp/MultiPlatform-App-Chambaya)
- [Landing-ChambaYa](https://github.com/ChambaYaApp/Landing-ChambaYa)
- [chambaya-app-distribution](https://github.com/ChambaYaApp/chambaya-app-distribution) (APK de esta app)
