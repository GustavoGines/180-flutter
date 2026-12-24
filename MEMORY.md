# MEMORY.md — Memoria Operativa (180° Pastelería — App `180-flutter`)

## Identidad y Entorno
- **Repositorio Actual**: `C:\laragon\www\180-flutter` (`https://github.com/GustavoGines/180-flutter.git`) · Hermano: `C:\laragon\www\180-API`.
- **Stack**: Flutter `3.47.1` (Dart `3.13.1`), Gradle `9.3.1`, AGP `9.1.0`, Kotlin `2.4.0`, Riverpod + Hooks + Freezed, GoRouter, Dio, Firebase App Distribution (`1:1060028047975:android:8a3b5522dab182726aeac2`, grupo `staff`).
- **Gobernanza**: Prohibido leer `.env*`, `key.properties` o `*.jks`. Pedir autorización antes de `git commit` y **doble confirmación** antes de `git merge`, `git tag` o `git push` (ver `AGENTS.md`).

## Estado Actual (2026-12-24)
- **Causa Raíz Detectada en Release `v2.4.7` (Run `51629617315`)**: El celular no detectó actualización porque el paso `Build APK` en GitHub Actions falló antes de subir a Firebase. Flutter `3.47+` exige como mínimo Gradle `8.14.0` y AGP `8.11.1`, mientras que el proyecto seguía en Gradle `8.12`, AGP `8.9.1` y Java `17`.
- **Toolchain Android Actualizado y Gobernanza Creada**:
  - Actualizados `gradle-wrapper.properties` (`9.3.1`), `settings.gradle.kts` (AGP `9.1.0`, Kotlin `2.4.0`), `gradle.properties`, `android/app/build.gradle.kts` (`buildFeatures { resValues = true }`) y `.github/workflows/deploy-android.yml` (Java `21` Temurin + Flutter `3.47.x`).
  - Creados `AGENTS.md`, `PROJECT.md` y `MEMORY.md` adaptados a `180-flutter` y `180-API`.
- **Nota de Entorno Local**: El keystore de firma release (`upload-keystore.jks`) y `FIREBASE_TOKEN` residen en GitHub Secrets (no hay `key.properties` ni `firebase` CLI instalados localmente en esta PC), por lo que la distribución oficial a Firebase App Distribution se ejecuta vía GitHub Actions al pushear un tag `v*.*.*`.

## Último Hito Completado
- **Remediación de 13 Bugs Reales en Flutter (`5e2c9c9`) + Suites Verificadas (`0` issues en `flutter analyze`, `39/39` tests pasando)**:
  - Retención de `onUnauthorized` en `DioClient`, guardias contra crash en scroll de `HomePage`, `OrderCard` con total nulo, `VoiceAssistantFab` tras `dispose`, `NaN%` en `ProductsDonutChart` y cast en `GoRouter`.
  - Bloqueo de doble toque en `saveOrder()`, carga fresca de `clientAddress` en `orderByIdProvider`, prefill por voz sin nombre de cliente, `adjustments * qty` en PDF y caché `clientOrdersProvider`.

## Siguiente Paso Inmediato
1. Confirmar compilación local del APK con Gradle `9.3.1` / AGP `9.1.0`, subir `pubspec.yaml` a `2.4.8+61`, solicitar autorización al usuario para commitear y **doble confirmación** para pushear `main` + tag `v2.4.8` y verificar que el GitHub Action suba el APK a Firebase App Distribution.

## Decisiones Técnicas Activas
- **Firebase App ID (`dev`)**: `1:1060028047975:android:8a3b5522dab182726aeac2` (`groups: staff`, APK `app-dev-release.apk`).
- **`force_compile_sdk.gradle` Obligatorio en Release**: Fuerza `compileSdkVersion 36` en todos los plugins (`subprojects`) antes de `evaluationDependsOn(":app")`; sin él, `:flutter_keyboard_visibility:checkReleaseAarMetadata` falla en builds `--release` (`android-31` vs AndroidX `>= 34`).
- **Build Number Automático en CI**: `deploy-android.yml` inyecta `--build-name` y `--build-number=${{ github.run_number }}` (`>= 71`) automáticamente y soporta tanto tags `v*.*.*` como `workflow_dispatch` de 1 clic.
