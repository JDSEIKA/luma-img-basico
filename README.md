# Luma IMG Básico — instaladores oficiales

Este repositorio contiene **únicamente los instaladores oficiales** de **Luma IMG Básico**
(edición base de Luma 2.7.0 para Windows 10/11) y sus sumas SHA-256. **No contiene código
fuente**: el código permanece en un repositorio privado.

## Descargas

| Arquitectura | Instalador | Tamaño | SHA-256 |
|---|---|---:|---|
| Windows x64 | [`Luma-Setup-Basico-2.7.0-x64.exe`](Luma-Setup-Basico-2.7.0-x64.exe) | 58 531 996 B (55,82 MiB) | `00FCF3381EC05A9135AA8A4F02A2397E9CFFC76680869510691A44CDD5D5F78F` |
| Windows ARM64 | [`Luma-Setup-Basico-2.7.0-arm64.exe`](Luma-Setup-Basico-2.7.0-arm64.exe) | 49 597 253 B (47,30 MiB) | `89A040AF363F2A068D1C81CB10E84E925D37E63230F08214FEF25355A800D47A` |

Sumas en [`SHA256SUMS`](SHA256SUMS) y en cada archivo `.sha256`.

**Verificación (PowerShell):**

```powershell
Get-FileHash .\Luma-Setup-Basico-2.7.0-x64.exe -Algorithm SHA256
# debe coincidir con 00FCF3381EC05A9135AA8A4F02A2397E9CFFC76680869510691A44CDD5D5F78F
```

## Novedades de esta entrega (28/12/2026)

Build final del 28/12/2026, reconstruida tras la auditoría (reemplaza a la del 27/12 y a la previa
a la auditoría; el historial de git conserva los hashes anteriores).

- **Selector de conversión reordenado:** JPEG, PNG, **TIFF**, WebP, AVIF y JPEG XL (TIFF por
  encima de WebP).
- **Comparación maximizada y de borde a borde:** la ventana de comparar se abre maximizada y
  las fotos ocupan todo el área de visualización (sin margen ni padding; 2 px de separación
  entre A y B).
- **Nuevos formatos con los códecs ya incluidos (95 extensiones en total):** PSD/PSB, TGA, QOI,
  OpenEXR, Radiance HDR, JPEG 2000, JPEG XR/HD Photo, DDS, ICO/CUR, PNM/Netpbm, PCX, FITS,
  XBM, XPM, SGI, SUN Raster, VIFF, DPX, Cineon, WPG, PICT, PhotoCD, JNG, MNG, DIB, XCF (solo
  lectura), APNG/PTIF reales y RAW K25/MDC/RMF/STI, además de los formatos ya soportados.
  HDR/EXR/DPX se vuelcan a 8 bits sin tone mapping ni conversión de color específica; PSD/PSB
  muestran la imagen compuesta sin editar capas (no probado con capas/ajustes reales);
  multi-fotograma muestra el primero; el panel de metadatos no rellena dimensiones/bitDepth/
  colorSpace de los formatos extendidos; XCF y los 4 RAW nuevos no tienen muestra real probada.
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
