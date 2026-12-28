# Luma IMG Básico — instaladores oficiales

Este repositorio contiene **únicamente los instaladores oficiales** de **Luma IMG Básico**
(edición base de Luma 2.7.0 para Windows 10/11) y sus sumas SHA-256. **No contiene código
fuente**: el código permanece en un repositorio privado.

## Descargas

| Arquitectura | Instalador | Tamaño | SHA-256 |
|---|---|---:|---|
| Windows x64 | [`Luma-Setup-Basico-2.7.0-x64.exe`](Luma-Setup-Basico-2.7.0-x64.exe) | 58 544 307 B (55,83 MiB) | `264E3E77369B1956BA433CC2B3D8E9B5B29E43DDCA0F9F5A4879D9960B1AAAB0` |
| Windows ARM64 | [`Luma-Setup-Basico-2.7.0-arm64.exe`](Luma-Setup-Basico-2.7.0-arm64.exe) | 49 598 741 B (47,30 MiB) | `7C88CA68B9E52510CBC0B5046C5056898BF46E65B8169D90762C282C3FE4DDFE` |

Sumas en [`SHA256SUMS`](SHA256SUMS) y en cada archivo `.sha256`.

**Verificación (PowerShell):**

```powershell
Get-FileHash .\Luma-Setup-Basico-2.7.0-x64.exe -Algorithm SHA256
# debe coincidir con 264E3E77369B1956BA433CC2B3D8E9B5B29E43DDCA0F9F5A4879D9960B1AAAB0
```

## Novedades de esta entrega (28/12/2026)

Build del 28/12/2026 (reemplaza a la del 27/12/2026; el historial de git conserva los hashes anteriores).

- **Selector de conversión reordenado:** JPEG, PNG, **TIFF**, WebP, AVIF y JPEG XL (TIFF por
  encima de WebP).
- **Comparación maximizada y de borde a borde:** la ventana de comparar se abre maximizada y
  las fotos ocupan todo el área de visualización (sin margen ni padding; 2 px de separación
  entre A y B).
- **Nuevos formatos con los códecs ya incluidos (95 extensiones en total):** PSD/PSB, TGA, QOI,
  OpenEXR, Radiance HDR, JPEG 2000, JPEG XR/HD Photo, DDS, ICO/CUR, PNM/Netpbm, PCX, FITS,
  XBM, XPM, SGI, SUN Raster, VIFF, DPX, Cineon, WPG, PICT, PhotoCD, JNG, MNG, DIB, XCF (solo
  lectura), APNG/PTIF y RAW K25/MDC/RMF/STI, además de los formatos ya soportados.
  HDR/EXR/DPX se muestran en 8 bits sRGB; PSD/PSB sin capas; multi-fotograma muestra el primero.
  La conversión sigue ofreciendo JPEG, PNG, TIFF, WebP, AVIF y JPEG XL.

## Incluido desde la entrega del 27/12/2026

- **Conversión a TIFF clásico sin pérdida** en «Convertir imágenes»: 8 bits/canal sRGB,
  alfa conservado, compresión ZIP y redimensionado opcional.
- **Interfaz multiidioma (20 idiomas)** con selector en **Ajustes › Apariencia › Idioma de la
  interfaz** (español por defecto): English, 简体中文, हिन्दी, العربية, Português (Brasil),
  বাংলা, Русский, 日本語, Deutsch, Français, 한국어, Italiano, Türkçe, Tiếng Việt,
  Bahasa Indonesia, ไทย, Polski, Українська, فارسی.
- Resto de funciones: visor rápido de fotografías y RAW, metadatos EXIF/IPTC/XMP,
  impresión, presentación, etiquetas y conversión a JPEG/PNG/WebP/AVIF/JPEG XL/TIFF.
  Las funciones exclusivas de Luma IMG Pro no están incluidas.

## Instalación

1. Descarga el instalador de tu arquitectura (x64 o ARM64) y ejecútalo.
2. Es un instalador **Inno Setup autocontenido** (no necesita .NET instalado). Instala en el
   perfil del usuario actual e incluye `LICENSE`, `NOTICE`, `THIRD-PARTY-NOTICES.md` y
   `licenses/`.
3. **Los instaladores no están firmados con certificado de código**; Windows SmartScreen puede
   mostrar «Editor desconocido». Comprueba la suma SHA-256 antes de ejecutarlos.
4. Compatible con Windows 10 22H2 / Windows 11 (x64 y ARM64).

> La app se identifica internamente como «Luma» (versión 2.7.0). Si ya tienes instalada otra
> edición de Luma con el mismo AppId, el instalador la reemplazará.

## Licencia

Luma es software gratuito bajo licencia **MIT**; los textos completos y los avisos de
terceros se incluyen dentro de la instalación. El código fuente no se publica.

## Límites y auditoría

Esta es la edición **básica**. La revisión de cobertura y pendientes (traducciones, firma,
MSIX/Store, pruebas de instalación reales, AppId/versión) se documenta para el equipo en el
repositorio privado de código. El repositorio público no incluye fuente, PDB ni archivos de
proyecto.
