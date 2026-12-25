# MEMORY.md — Memoria Operativa (180° Pastelería — App `180-flutter`)

## Identidad y Entorno
- **Repositorio Actual**: `C:\laragon\www\180-flutter` (`https://github.com/GustavoGines/180-flutter.git`) · Hermano: `C:\laragon\www\180-API`.
- **Stack**: Flutter `3.47.1` (Dart `3.13.1`), Gradle `9.3.1`, AGP `9.1.0`, Kotlin `2.4.0`, Riverpod + Hooks + Freezed, GoRouter, Dio, Firebase App Distribution (`1:1060028047975:android:8a3b5522dab182726aeac2`, grupo `staff`).
- **Gobernanza**: Prohibido leer `.env*`, `key.properties` o `*.jks`. Pedir autorización antes de `git commit` y **doble confirmación** antes de `git merge`, `git tag` o `git push` (ver `AGENTS.md`).

## Estado Actual (2026-12-24)
- **Release `v2.4.9` (Build `#71`) Publicado en Firebase App Distribution**: Run `51686034518` completado `100% success` en GitHub Actions (APK compilado con Gradle `9.3.1` / AGP `9.1.0` / Java `21` y subido al grupo `staff`). `Flutter CI` (`flutter analyze` + `39/39` tests) también en verde.
- **Guía de Tags Documentada**: Procedimiento oficial para subir tags (`git tag vX.Y.Z` + `git push origin vX.Y.Z` o botón *Run workflow* en GitHub) incorporado en `AGENTS.md` (para lectura automática del agente) y en `PROJECT.md` (para consulta rápida).

## Último Hito Completado
- **Pipeline Android 1-Clic + Remediación de 13 Bugs Reales**:
  - Automatización en `deploy-android.yml`: `workflow_dispatch`, autocalculado de `--build-name` y `--build-number=${{ github.run_number }}`, `release_notes.txt` desde commits y creación automática de tag.
  - Toolchain Android: `force_compile_sdk.gradle` (`compileSdkVersion 36` en todos los subproyectos), `buildFeatures { resValues = true }` y limpieza UTF-8 de `android/.gitignore`.
  - Correcciones de app: retención de `onUnauthorized` (`401`), prevención de crashes en `HomePage`, `OrderCard`, `VoiceAssistantFab`, `ProductsDonutChart` y `GoRouter`, guardia anti-doble pedido, dirección fresca en detalle y `adjustments * qty` en PDF.

## Siguiente Paso Inmediato
1. Verificar actualización in-app de `v2.4.9 (71)` en los teléfonos del grupo `staff`.

## Decisiones Técnicas Activas
- **Firebase App ID (`dev`)**: `1:1060028047975:android:8a3b5522dab182726aeac2` (`groups: staff`, APK `app-dev-release.apk`).
- **`force_compile_sdk.gradle` Obligatorio en Release**: Fuerza `compileSdkVersion 36` en `subprojects` antes de `evaluationDependsOn(":app")` para que `:flutter_keyboard_visibility:checkReleaseAarMetadata` pase en `--release`.
- **Subida de Tags**: `git push origin main` no sube tags; usar `git push origin vX.Y.Z` o el botón *Run workflow* en GitHub Actions.
