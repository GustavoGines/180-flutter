# AGENTS.md — Reglas de Gobernanza, Seguridad y Operación (180° Pastelería — App Flutter)

Este documento establece las directivas obligatorias e inquebrantables para cualquier agente de IA o desarrollador que opere sobre el ecosistema **180° Grados Pastelería**:
- **Frontend (`180-flutter`)**: `C:\laragon\www\180-flutter` (`https://github.com/GustavoGines/180-flutter.git`)
- **Backend (`180-API`)**: `C:\laragon\www\180-API` (`https://github.com/GustavoGines/180-API.git`)

---

## 1. Reglas Críticas de Git, Releases y Control de Cambios

1. **DOBLE CONFIRMACIÓN ANTES DE `git merge`, `git tag` O `git push`**:
   - Está **terminantemente prohibido** ejecutar `git merge`, `git tag` o `git push` de forma autónoma.
   - En `180-flutter`, pushear un tag `v*.*.*` dispara `.github/workflows/deploy-android.yml`, compilando y distribuyendo automáticamente el APK en **Firebase App Distribution** al grupo `staff`.
   - Si el usuario solicita un merge, push o release, el agente debe pedir una **primera confirmación** detallando rama, commits, `versionName+versionCode` en `pubspec.yaml` y tag involucrado y, tras recibirla, solicitar una **segunda confirmación final explícita** antes de ejecutar el comando.
2. **AUTORIZACIÓN PREVIA ANTES DE `git commit`**:
   - Ningún `git commit` puede ejecutarse sin autorización explícita previa del usuario en el turno correspondiente, mostrando antes el resumen de archivos modificados y el resultado de `flutter analyze` y `flutter test`.
   - Los mensajes de commit deben redactarse **siempre en español** (`fix:`, `feat:`, `chore:`).
3. **AUTORIZACIÓN PREVIA ANTES DE COMANDOS DESTRUCTIVOS**:
   - Prohibido ejecutar sin permiso explícito `git reset --hard`, `git checkout -- .`, `git clean -fd`, `Remove-Item -Recurse` / `rm -rf` sobre código fuente o eliminación de ramas/tags.
4. **PROCEDIMIENTO OFICIAL PARA SUBIR UN TAG / RELEASE (`vX.Y.Z`)**:
   - **Importante**: `git push origin main` solo sube la rama y **NO** sube tags ni dispara el build del APK. El comando que dispara GitHub Actions es `git push origin vX.Y.Z`.
   - **Opción A — Por Consola (previa doble confirmación)**:
     1. No hace falta editar `pubspec.yaml` a mano (el Action inyecta `--build-name` desde el tag y `--build-number=${{ github.run_number }}` automáticamente).
     2. Ejecutar:
        `git push origin main` → `git tag vX.Y.Z` → `git push origin vX.Y.Z`
   - **Opción B — Con 1 Clic desde GitHub Web (sin consola)**:
     - Ir a GitHub → *Actions* → *Deploy Android to Firebase* → *Run workflow*, ingresar la versión (ej. `2.5.0`) y notas opcionales. Sube el APK al grupo `staff` y crea el tag `v2.5.0` automáticamente.
   - **Verificar en GitHub que el tag subió**: `git ls-remote --tags origin | Select-Object -Last 5`

---

## 2. Prohibición Estricta sobre `.env*`, Keystores y Secretos

1. **PROHIBIDO LEER O EXPONER CREDENCIALES**:
   - Ningún agente puede abrir, leer (`read_file`, `Get-Content`, `cat`, `type`, `Select-String`), imprimir ni exponer archivos `.env*`, `android/key.properties`, keystores `*.jks`, tokens de Firebase ni credenciales del backend hermano `180-API`.
2. **REGLA DE VERSIONADO ANDROID (`versionCode` CRECIENTE)**:
   - Antes de cualquier release a Firebase App Distribution, verificar siempre en `pubspec.yaml` que el número de build `+XX` (`versionCode`) sea estrictamente mayor al del último release distribuido (ej. `+60`, `+61`...), evitando errores `INSTALL_FAILED_VERSION_DOWNGRADE` al actualizar en los teléfonos del staff.

---

## 3. Estándares de Arquitectura, UI y Calidad Flutter

- **Stack Frontend (`180-flutter`)**: Flutter `3.47.x` (Dart `3.13+`), Riverpod (`hooks_riverpod` + `flutter_hooks`), Freezed, GoRouter, Dio + `FlutterSecureStorage`, Firebase (App Distribution, Messaging, Crashlytics, Analytics) y `pdf`/`printing`.
- **Toolchain Android Requerido**: Gradle `9.3.1`, Android Gradle Plugin `9.1.0`, Kotlin `2.4.0`, Java `21` en CI (`actions/setup-java@v5` Temurin) y `buildFeatures { resValues = true }` en `android/app/build.gradle.kts` para soportar `resValue` en los flavors `dev` y `prod`.
- **Reglas Defensivas Obligatorias en Dart/Flutter**:
  - **Singleton de Red (`DioClient`)**: Preservar siempre el callback `_onUnauthorized` a través de re-inicializaciones (`init()`) para garantizar redirección limpia a `/login` ante respuestas HTTP `401`.
  - **Colecciones y Nulidad**: Prohibido invocar `.reduce()` sin comprobar `isNotEmpty`, hacer casts forzados `state.extra as T` en rutas sin validación de tipo, o pasar `double?` nulos a `NumberFormat.format` (usar `?? 0.0`) o divisiones sin validar divisor `> 0`.
  - **Ciclo de Vida y Concurrencia**: Verificar siempre `if (mounted)` antes de `setState()` tras operaciones `async`; bloquear reentrada (`state.isLoading`) en envío de formularios (`saveOrder`); disponer timers/debouncers con `useEffect`; y jamás instanciar `Future` de red crudos dentro de `build()` (usar providers `FutureProvider.autoDispose.family`).
  - **Consistencia Financiera**: Mantener `(basePrice + adjustments) * qty` en UI y en `pdf_generator.dart`, idéntico a `OrderPriceCalculator` en `180-API`.
- **Edición Directa y Checklist Pre-Commit**:
  - Prohibido usar scripts temporales frágiles para modificar código; editar directamente con las herramientas de edición tras leer el archivo.
  - Antes de pedir autorización para cualquier `git commit`, verificar: `flutter analyze` (`No issues found!`) y `flutter test` (100% pasando). Si se modifican clases `@freezed`, regenerar con `dart run build_runner build` sin arrastrar cambios accidentales de `pubspec.lock`.

---

## 4. Gestión de Memoria Continua (`MEMORY.md`)

- **Lectura Obligatoria**: Al iniciar cada sesión, leer `[MEMORY.md](file:///C:/laragon/www/180-flutter/MEMORY.md)` y, si la tarea toca contratos de red, `[180-API/MEMORY.md](file:///C:/laragon/www/180-API/MEMORY.md)`.
- **Actualización Ágil (~50 líneas máx.)**: Al cerrar cada hito o sesión, actualizar `MEMORY.md` depurando datos obsoletos y priorizando: **1. Estado Actual**, **2. Último Hito Completado**, **3. Siguiente Paso Inmediato** y **4. Decisiones Técnicas Activas**.
