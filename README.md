# ParkMe

Aplicación Android para encontrar, reservar y calificar parqueaderos. Conecta a conductores con los operadores de cada parqueadero mediante mapa, reservas en tiempo real, chat y notificaciones.

## Funcionalidades

- Registro, inicio de sesión y verificación de identidad.
- Mapa con los parqueaderos cercanos, búsqueda por ubicación y filtros.
- Detalle del parqueadero, reserva y calificación.
- Historial de actividad y perfil del usuario.
- Vista del operador para gestionar su parqueadero y seguir al usuario en el mapa.
- Chat entre conductor y operador.
- Notificaciones push de reservas y mensajes.
- Uso del sensor de movimiento del teléfono (agitar) como acción rápida.

## Arquitectura

```mermaid
flowchart LR
    subgraph App["App Android · Kotlin + Jetpack Compose"]
        S[Pantallas] --> VM[ViewModels]
    end
    VM --> AUTH[Firebase Auth]
    VM --> FS[(Cloud Firestore)]
    VM --> ST[Firebase Storage]
    VM --> MAPS[Google Maps]
    FS -->|onDocumentCreated| CF[Cloud Functions<br/>firecast/]
    CF --> FCM[Firebase Cloud Messaging]
    FCM -->|notificación| App
```

## Flujo principal

```mermaid
flowchart LR
    A[Iniciar sesión] --> B[Buscar en el mapa]
    B --> C[Ver detalle del parqueadero]
    C --> D[Reservar]
    D --> E[Chat con el operador]
    D --> F[Calificar el parqueadero]
```

## Estructura

```
ParkMe/
├── app/src/main/java/com/example/parkme/
│   ├── screens/      Pantallas (login, mapa, detalle, reservas, chat, operador…)
│   ├── viewmodel/    Estado de la app y del chat
│   ├── models/       Parqueaderos, reservas, mensajes y salas de chat
│   ├── navigation/   Rutas de navegación
│   ├── utils/        Componentes comunes, notificaciones y detector de movimiento
│   └── ui/theme/     Colores y tipografía
└── firecast/         Cloud Functions (TypeScript) que envían las notificaciones
```

## Tecnologías

| Capa | Tecnología |
|------|------------|
| App | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Datos | Firebase Auth, Cloud Firestore, Firebase Storage |
| Notificaciones | Cloud Functions + Firebase Cloud Messaging |
| Mapas | Google Maps SDK |

## Ejecución

1. Abrir el proyecto en Android Studio.
2. Agregar `app/google-services.json` del proyecto de Firebase (no se sube al repositorio).
3. Ejecutar la configuración `app` en un emulador o dispositivo con Android 7.0 (API 24) o superior.

Para desplegar las funciones:

```bash
cd firecast/functions
npm install
npm run deploy
```

## Ramas

| Rama | Contenido |
|------|-----------|
| `main` | Versión final de la app nativa |
| `android-native` | Rama de desarrollo de la app nativa |
| `mockups` | Primeros mockups de la interfaz |
| `flutter` | Prototipo inicial en Flutter |

---

Proyecto universitario, Pontificia Universidad Javeriana.
