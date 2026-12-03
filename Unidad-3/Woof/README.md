# Woof — Material Theming con Jetpack Compose

App de la práctica del codelab *Material Theming with Jetpack Compose* (color, forma y tipografía).

## Qué incluye
- Paleta de color personalizada (tema claro y oscuro) — `ui/theme/Color.kt` y `Theme.kt`
- Color dinámico (Android 12+) disponible mediante `dynamicColor` (desactivado por defecto)
- Formas personalizadas: foto circular y tarjetas con esquinas asimétricas — `Shape.kt`
- Tipografía con fuentes Abril Fatface y Montserrat — `Type.kt` y `res/font`
- Barra superior centrada con logo y nombre (`CenterAlignedTopAppBar`)

## Cómo ejecutarla
1. Abrir la carpeta `Woof` con **File > Open** en Android Studio.
2. Esperar a que termine la sincronización de Gradle (aceptar instalar el SDK de Android 36 si lo pide).
3. Conectar el teléfono con depuración USB activada, o iniciar un emulador, y pulsar **Run**.

Datos técnicos: AGP 8.13.0 · Gradle 8.13 · Kotlin 2.2.20 · compileSdk/targetSdk 36 · minSdk 24.
