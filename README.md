# Luma IMG Básico — instaladores oficiales

Este repositorio contiene **únicamente los instaladores oficiales** de **Luma IMG Básico
2.9.0** (edición base para Windows 10/11) y sus sumas SHA-256. **No contiene código fuente**:
el código permanece en un repositorio privado. El ZIP reducido de fuentes que se entregó
privadamente al usuario que lo solicitó no se publica aquí.

## Descargas

| Arquitectura | Instalador | Tamaño | SHA-256 |
|---|---|---:|---|
| Windows x64 | [`Luma-Setup-Basico-2.9.0-x64.exe`](Luma-Setup-Basico-2.9.0-x64.exe) | 58 748 763 B (56,03 MiB) | `4B456DC4B9FF9E2FA27C72C2F333BEB6054FA517F1B50E4FD4766256FE9E24AD` |
| Windows ARM64 | [`Luma-Setup-Basico-2.9.0-arm64.exe`](Luma-Setup-Basico-2.9.0-arm64.exe) | 49 812 254 B (47,50 MiB) | `9082718958CB1AA3297439F7C14FD171BAD3325CB903E5210A80F181A84C867B` |

Sumas en [`SHA256SUMS`](SHA256SUMS) y en cada archivo `.sha256`.

**Verificación (PowerShell):**

```powershell
Get-FileHash .\Luma-Setup-Basico-2.9.0-x64.exe -Algorithm SHA256
# debe coincidir con 4B456DC4B9FF9E2FA27C72C2F333BEB6054FA517F1B50E4FD4766256FE9E24AD
```

## Novedades de la versión 2.9.0 (28/12/2026)

- **EXR completo: los 96 casos publicados en [OpenEXR Test Images](https://openexr.com/en/latest/test_images/index.html)
  se abren ya**, tanto en vista previa como a tamaño completo. Antes fallaban 26: 12 EXR
  **profundos** (deep scanline) y 14 **tiled con mipmap/ripmap**. Se añade un respaldo
  gestionado **TinyEXR.NET 1.3.0** (MIT + avisos BSD; sin DLL nativa) dentro del worker
  aislado; se muestra el nivel base del primer part y, en deep, la primera muestra por píxel.
  Los 70 casos que ya funcionaban mantienen el mismo camino (Magick.NET). Se probó en proceso
  y con el worker real: **96/96**; 12 deep + 14 mipmap usan el nuevo respaldo.
- **PSD con muchas capas** (de 2.8.0): tu PSD real de 31 capas (1772×1181) abre en ~0,5 s;
  `list-length` pasó de 8 a 1024.
- **Incluye la ronda del 28/12/2026:** selector de conversión JPEG, PNG, **TIFF**, WebP, AVIF,
  JPEG XL; **comparación maximizada** de borde a borde; **95 formatos/extensiones**:
  PSD/PSB, TGA, QOI, OpenEXR, HDR, JPEG 2000, JPEG XR/HD Photo, DDS, ICO/CUR, PNM/Netpbm/PFM,
  PCX, FITS, XBM, XPM, SGI, SUN Raster, VIFF, DPX, Cineon, WPG, PICT, PhotoCD, JNG, MNG, DIB,
  XCF (solo lectura), APNG/PTIF reales y RAW K25/MDC/RMF/STI, además de los ya soportados.
- **Versión 2.9.0** en app, Ajustes/«Acerca de», 20 idiomas, instalador y manifiesto MSIX
  (`2.9.0.0`, 95 extensiones); **mismo AppId**: actualizar desde 2.8.0/2.7.0 reemplaza la
  instalación conservando ajustes y catálogo.

**Límites conocidos de EXR:** los EXR profundos muestran solo la primera muestra por píxel
(sin composición Z completa); multiparte muestra el primer part; multi-resolución muestra el
nivel base; HDR se muestra en 8 bits sRGB con recorte, sin control de exposición/tone mapping
ni gestión de cromaticidades. PSD/PSB muestran la imagen compuesta sin editar capas; >1024
capas se rechaza con error controlado. Multi-fotograma muestra el primero; el panel de
metadatos no rellena dimensiones/bitDepth/colorSpace de formatos extendidos; XCF y los 4 RAW
nuevos no tienen muestra real probada. La conversión sigue ofreciendo JPEG, PNG, TIFF, WebP,
AVIF y JPEG XL.

**MSIX/Store:** el manifiesto de trabajo es 2.9.0.0 con 95 extensiones, pero la MSIX 2.9.0.0
**no se ha construido** (falta Windows SDK/MakeAppx/WACK); la última publicada es 2.7.0.0.
Los instaladores Inno de 2.9.0 son la descarga recomendada. **Sin firma de código**.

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
   `licenses/` (23 textos, incluidos los dos de TinyEXR.NET).
3. **Los instaladores no están firmados con certificado de código**; Windows SmartScreen puede
   mostrar «Editor desconocido». Comprueba la suma SHA-256 antes de ejecutarlos.
4. Compatible con Windows 10 22H2 / Windows 11 (x64 y ARM64).

> La app se identifica internamente como «Luma» (**versión 2.9.0**). Si ya tienes instalada
> otra edición de Luma con el mismo AppId, el instalador la reemplazará.
>
> Los instaladores 2.8.0 y 2.7.0 anteriores se conservan en el historial de git; la versión
> vigente de este repositorio es la 2.9.0.

## Licencia

Luma es software gratuito bajo licencia **MIT**; los textos completos y los avisos de
terceros se incluyen dentro de la instalación. El código fuente no se publica en este
repositorio.

## Límites y auditoría

Esta es la edición **básica**. La revisión de cobertura y pendientes (traducciones, firma,
MSIX/Store, pruebas de instalación reales, AppId/versión, PSD multicapa, EXR) se documenta
para el equipo en el repositorio privado de código. El repositorio público no incluye fuente,
PDB ni archivos de proyecto.
