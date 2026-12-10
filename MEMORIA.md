# Memoria

- 2026-12-10: Workflow `.github/workflows/relogo-apk.yml` (GitHub Actions) descarga APK base, reemplaza iconos con `branding/bachata-ps4-logo.png`, cambia nombre a `BachataPS4` y package a `com.bachataps4.custom` (evita conflicto con original), recompila/firma (debug) y sube artifact. Se ejecuta con `gh workflow run relogo-apk.yml --repo OnePlus5Elite/Bachata-PS4` (o workflow_dispatch en GitHub). APK base por defecto: `https://github.com/JICA98/Bachata-S4/releases/download/v0.2.7/bachatas4-0.2.7-release.apk`.
