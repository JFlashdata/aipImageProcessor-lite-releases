# AIP Image Processor LITE - Releases

Repositorio de releases para actualizaciones OTA de **AIP Image Processor LITE**.

## Sobre la aplicacion

AIP Image Processor LITE es una herramienta de escritorio para procesamiento de imagenes de produccion:
- Descarga campanyas desde Laravel API
- Procesa imagenes JPG con presets por producto
- Genera codigos QR por bulto
- Sube visuales a Laravel

## Actualizaciones OTA

La aplicacion verifica automaticamente nuevas versiones consultando la API de GitHub Releases de este repositorio.

### Formato de releases

- **Tag**: `vX.Y.Z-lite` (ej: `v1.0.0-lite`)
- **Asset**: `AIP-LITE-vX.Y.Z.exe` - Ejecutable standalone Windows
- Las releases deben ser **publicadas** (no draft) para que la app las detecte

### Flujo de actualizacion

1. La app consulta `https://api.github.com/repos/JFlashdata/aipImageProcessor-lite-releases/releases`
2. Compara la version actual con el tag mas reciente
3. Si hay nueva version, ofrece descargar el `.exe`
4. Descarga y reemplaza el ejecutable via script `.bat`

## Versionado

Se usa versionado semantico: `MAJOR.MINOR.PATCH-lite`

- **MAJOR**: Cambios incompatibles
- **MINOR**: Nuevas funcionalidades compatibles
- **PATCH**: Correcciones de bugs
