# Inventory — Room (lectura y actualización de datos)

Segunda parte del laboratorio de bases de datos con Room (codelab *Read and update data with Room*).

## Qué hace la app
- **Lista** de artículos desde la base de datos (`HomeViewModel` + `StateFlow` + `collectAsState`) — pasos 3 y 4
- **Detalle** del artículo (`ItemDetailsViewModel`) — paso 6
- **Vender** (reduce la cantidad en 1 y deshabilita el botón en 0) y **Eliminar** — paso 8
- **Editar** el artículo y guardarlo con Room (`ItemEditViewModel`) — paso 8

## Pruebas automatizadas (pasos 5 y 8)
Archivo: `app/src/androidTest/java/com/example/inventory/ItemDaoTest.kt`

| Prueba | Paso | Qué verifica |
|---|---|---|
| `daoInsert_insertsItemIntoDB` | 5 | `insert()` guarda un artículo |
| `daoGetAllItems_returnsAllItemsFromDB` | 5 | `getAllItems()` devuelve todos, ordenados por nombre |
| `daoUpdateItems_updatesItemsInDB` | 8 (Vender) | `update()` modifica los artículos |
| `daoDeleteItems_deletesAllItemsFromDB` | 8 (Eliminar) | `delete()` deja la tabla vacía |
| `daoGetItem_returnsItemFromDB` | 8 (Editar) | `getItem(id)` devuelve el artículo correcto |

Son pruebas *instrumentadas*: necesitan un emulador o un teléfono conectado.
Ejecutar: clic derecho sobre `ItemDaoTest` → **Run 'ItemDaoTest'**.

## Cómo ejecutarla
1. **File > Open** y seleccionar la carpeta `Inventory`.
2. Esperar la sincronización de Gradle (aceptar instalar el SDK de Android 36 si lo pide).
3. Conectar el teléfono (depuración USB) o iniciar un emulador y pulsar **Run**.

Datos técnicos: AGP 8.13.0 · Gradle 8.13 · Kotlin 2.1.0 · KSP 2.1.0-1.0.29 · Room 2.6.1 · compileSdk/targetSdk 36 · minSdk 24.
