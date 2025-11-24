# FirebaseAuthApp - Proyecto de ejemplo (Kotlin)

## Qué contiene
- Proyecto Android (Kotlin) mínimo con LoginActivity y SignUpActivity.
- Usa Firebase Authentication (Email/Password) configurado con Firebase BoM.
- `app/google-services.json` es **un placeholder**. Debes reemplazarlo por el `google-services.json`
  que descargues desde tu proyecto de Firebase (Firebase Console -> Settings -> Add app -> Download json).

## Pasos para que funcione (necesarios)
1. Ve a https://console.firebase.google.com y crea un proyecto (usa tu correo institucional).
2. En Authentication -> Sign-in method activa **Email/Password**.
3. En el panel del proyecto añade una app Android con el paquete `com.example.firebaseauthapp`
   (o cambia `applicationId` en `app/build.gradle.kts` para que coincida con la app que registres).
4. Descarga el `google-services.json` y reemplaza `app/google-services.json` en este proyecto.
5. Abre el proyecto en Android Studio (File -> Open) y **sin** modificar otro ajuste deberías poder ejecutar.
   (Si tu versión de Gradle/Android Studio pide cambios, sigue la sugerencia de Android Studio.)
6. Crea cuentas desde Sign Up y valida inicio con Login.

## Notas importantes
- No puedo generar un `google-services.json` válido por ti (requiere tu consola y cuenta).
- He usado Firebase BoM v34.0.0 y `com.google.firebase:firebase-auth` (sin -ktx) según las guías de Firebase (Jul 2025).
- Si prefieres .rar en vez de .zip, dímelo; aquí te entrego un ZIP porque el entorno lo soporta de forma fiable.

## Recursos
- Firebase docs: https://firebase.google.com/docs/android/setup
- Google services plugin: https://developers.google.com/android/guides/google-services-plugin
