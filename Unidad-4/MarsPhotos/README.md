# Mars Photos — Repositorio e inyección de dependencias manual

Práctica del codelab *Add repository and Manual DI*.

## Cambios de arquitectura (pasos 3 a 6)
| Archivo | Qué hace |
|---|---|
| `data/MarsPhotosRepository.kt` | Interfaz `MarsPhotosRepository` y su implementación `NetworkMarsPhotosRepository(marsApiService)` |
| `data/AppContainer.kt` | `AppContainer` y `DefaultAppContainer`: crean Retrofit, el servicio y el repositorio (inyección manual) |
| `MarsPhotosApplication.kt` | Guarda el contenedor (`container`); registrada en el manifiesto con `android:name` |
| `ui/screens/MarsViewModel.kt` | Recibe el repositorio por constructor y define `Factory` con `APPLICATION_KEY` |
| `ui/MarsPhotosApp.kt` | Crea el ViewModel con `viewModel(factory = MarsViewModel.Factory)` |

## Pruebas locales (pasos 7 a 10) — `app/src/test`
| Archivo | Qué prueba |
|---|---|
| `fake/FakeDataSource.kt` | Datos falsos (2 fotos) |
| `fake/FakeMarsApiService.kt` | API falsa que devuelve los datos falsos |
| `fake/FakeNetworkMarsPhotosRepository.kt` | Repositorio falso para probar el ViewModel |
| `NetworkMarsRepositoryTest.kt` | `getMarsPhotos()` del repositorio devuelve la lista esperada |
| `MarsViewModelTest.kt` | El `marsUiState` termina en `Success("Success: 2 Mars photos retrieved")` |
| `rules/TestDispatcherRule.kt` | Regla JUnit que reemplaza el dispatcher `Main` por uno de prueba |

Son pruebas **locales** (se ejecutan en la computadora, no necesitan emulador).
Ejecutar: clic derecho sobre la carpeta `app/src/test` → **Run 'Tests in ...'**.

## Cómo ejecutar la app
1. **File > Open** y seleccionar la carpeta `MarsPhotos`.
2. Esperar la sincronización de Gradle (aceptar instalar el SDK de Android 36 si lo pide).
3. Conectar el teléfono (depuración USB) o abrir un emulador y pulsar **Run**. Requiere internet.

Datos técnicos: AGP 8.13.0 · Gradle 8.13 · Kotlin 2.2.20 · Compose BOM 2025.10.00 · compileSdk/targetSdk 36 · minSdk 24.
