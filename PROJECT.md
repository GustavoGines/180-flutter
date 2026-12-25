# PROJECT.md — Especificación Maestra "180° Grados Pastelería" (App Flutter & Distribución)

## 1. Visión General
Aplicación cliente multiplataforma (**Android**, **Web** y **Desktop**) para la operación diaria de **180° Grados Pastelería**: agenda visual de pedidos por mes, alta/edición con cálculo automático de precios, dictado de pedidos por voz con IA, chat Copiloto administrativo, gestión de clientes con geolocalización y WhatsApp, catálogo con campañas vigentes, comprobantes PDF y tablero de analíticas.

Opera sincronizada con el backend hermano **`180-API`** (`C:\laragon\www\180-API` · `https://one80-api.onrender.com/api`).

---

## 2. Arquitectura de la Aplicación (`lib/`)

- **`lib/core/`**:
  - `config.dart`: Variables por `--dart-define` (`FLAVOR` default `'dev'`, `API_BASE` default `'https://one80-api.onrender.com/api'`, `ENABLE_PING`, `LOG_HTTP`).
  - `app_distribution.dart`: Chequeo e instalación nativa in-app de nuevas versiones para testers en flavor `dev` mediante `firebase_app_distribution`.
  - `network/`: Singleton `DioClient` + `AuthInterceptor` con lectura de Bearer token desde `FlutterSecureStorage` y deslogueo reactivo ante HTTP `401`.
  - `models/` y `enums/`: Modelos tipados (`Order`, `OrderItem`, `Client`, `ClientAddress`, `Product`, `User`) con parseo tolerante a tipos dinámicos.
  - `services/firebase_messaging_service.dart`: Registro de token FCM en `/api/devices` y navegación directa al detalle del pedido al abrir notificaciones push (`order_detail`).
- **`lib/feature/orders/`**:
  - `home_page.dart` + `parts/`: Agenda mensual con `ScrollablePositionedList`, salto rápido por calendario, tarjetas por estado semántico, buscador global y acciones masivas.
  - `new_order_page.dart` + `new_order/new_order_controller.dart`: Estado inmutable `@freezed` con bloqueo de doble envío (`isLoading`), selector de productos/variantes/rellenos/extras, adjunto de fotos comprimidas y prellenado desde el asistente de voz.
  - `order_detail_page.dart`: Vista completa de pedido con dirección fresca desde `/api/orders/{id}`, apertura en Google Maps, contacto por WhatsApp, gestión de pagos/señas y vista previa/descarga de factura PDF (`services/pdf_generator.dart`).
  - `widgets/voice_assistant_fab.dart` y `copilot/`: Grabación de audio hacia `/api/ai/process-voice` y hoja conversacional conectada a `/api/copilot/process` (incluyendo tarjetas HITL `draft_product_card` y notas del Copiloto).
- **`lib/feature/clients/`**: Listado con búsqueda debounced, papelera de reciclaje (`SoftDeletes`), libreta de direcciones con GPS/Google Maps e historial cacheado de pedidos por cliente (`clientOrdersProvider`).
- **`lib/feature/catalog/`**, **`analytics/`**, **`users/`** y **`settings/`**: ABM administrativo de productos/rellenos/extras y campañas, métricas mensuales con `fl_chart`, administración de personal (`admin`/`staff`) y ajustes globales del local.

---

## 3. Flavors Android, CI/CD y Firebase App Distribution

### 3.1 Flavors Configurados (`android/app/build.gradle.kts`)
- **`dev`**: `applicationId` `com.one80.pasteleria.pasteleria_180_flutter.dev` · Nombre: `"Pastelería 180 (Dev)"` · Incluye el SDK completo `com.google.firebase:firebase-appdistribution` para avisar y descargar actualizaciones dentro de la app.
- **`prod`**: `applicationId` `com.one80.pasteleria.pasteleria_180_flutter` · Nombre: `"Pastelería 180"` · Incluye solo `firebase-appdistribution-api` (sin SDK de tester en producción).

### 3.2 Distribución Automática por GitHub Actions (Método Principal — 1 Clic o Tag)
> **Recordatorio clave**: `git push origin main` solo sube el código y **no** sube tags. Para que arranque el Action desde consola hay que ejecutar `git push origin vX.Y.Z`.

El workflow [deploy-android.yml](file:///c:/laragon/www/180-flutter/.github/workflows/deploy-android.yml) soporta dos modos sin necesidad de correr comandos largos ni editar `pubspec.yaml` a mano:
- **Opción A — Por Consola (Tag Git)**:
  ```powershell
  cd C:\laragon\www\180-flutter
  git push origin main
  git tag v2.5.0
  git push origin v2.5.0
  # Verificar que el tag llegó a GitHub:
  git ls-remote --tags origin | Select-Object -Last 5
  ```
- **Opción B — Con 1 Clic en GitHub (`workflow_dispatch`, sin consola)**: Pestaña *Actions* -> *Deploy Android to Firebase* -> *Run workflow* (ingresando `version`, ej. `2.5.0`, notas opcionales y `create_tag: true` para que cree el tag automáticamente).

Pasos automatizados:
1. Configura **Java 21 (Temurin)** con caché de Gradle y **Flutter `3.47.x` (`stable`)** con caché de SDK sobre `ubuntu-latest`.
2. Calcula automáticamente `versionName` desde el tag/input y `versionCode` creciente usando `${{ github.run_number }}` (`>= 70`), y genera las notas de versión desde los últimos commits si no se indicaron notas manuales.
3. Ejecuta `flutter pub get`, `dart run build_runner build` y acepta licencias del Android SDK.
4. Compila el APK firmado con Gradle `9.3.1` / AGP `9.1.0` pasando `--build-name`, `--build-number`, `--dart-define=FLAVOR=dev` y `--dart-define=API_BASE=https://one80-api.onrender.com/api`.
5. Sube `build/app/outputs/flutter-apk/app-dev-release.apk` con `release_notes.txt` a **Firebase App Distribution** para el grupo `staff`.

Adicionalmente, [flutter-ci.yml](file:///c:/laragon/www/180-flutter/.github/workflows/flutter-ci.yml) ejecuta `flutter analyze` y `flutter test` automáticamente en cada push o PR a `main`/`develop`.

### 3.3 Distribución Manual por Firebase CLI (Alternativa Local)
Si se cuenta localmente con `android/key.properties`, `android/app/upload-keystore.jks` y sesión activa en `firebase-tools`:
```powershell
flutter build apk --release --flavor dev --dart-define=API_BASE=https://one80-api.onrender.com/api
firebase appdistribution:distribute "build/app/outputs/flutter-apk/app-dev-release.apk" --app "1:1060028047975:android:8a3b5522dab182726aeac2" --groups "staff" --release-notes "Release vX.Y.Z"
```
