# Luma IMG Básico — instaladores oficiales

Este repositorio contiene **únicamente los instaladores oficiales** de **Luma IMG Básico
2.8.0** (edición base para Windows 10/11) y sus sumas SHA-256. **No contiene código fuente**:
el código permanece en un repositorio privado.

## Descargas

| Arquitectura | Instalador | Tamaño | SHA-256 |
|---|---|---:|---|
| Windows x64 | [`Luma-Setup-Basico-2.8.0-x64.exe`](Luma-Setup-Basico-2.8.0-x64.exe) | 58 540 757 B (55,83 MiB) | `6ADD9F6948484BCF4D2018872F533ACD659C18E4A1D2FF3B47893BB174EEC88A` |
| Windows ARM64 | [`Luma-Setup-Basico-2.8.0-arm64.exe`](Luma-Setup-Basico-2.8.0-arm64.exe) | 49 595 134 B (47,30 MiB) | `F6A0610BA333C4BB952CF985A4C4B2323DE342968C1EF6D68CEA28C4581A02C9` |

Sumas en [`SHA256SUMS`](SHA256SUMS) y en cada archivo `.sha256`.

**Verificación (PowerShell):**

```powershell
Get-FileHash .\Luma-Setup-Basico-2.8.0-x64.exe -Algorithm SHA256
# debe coincidir con 6ADD9F6948484BCF4D2018872F533ACD659C18E4A1D2FF3B47893BB174EEC88A
```

## Novedades de la versión 2.8.0 (28/12/2026)

- **Corregido el fallo al abrir PSD reales con muchas capas** (p. ej. el archivo
  `PROM - 2023 SANBARTOLO.psd`: 1772×1181, RGB 8 bits, **31 capas**, 37,2 MB). ImageMagick
  comparaba las capas declaradas contra un límite `list-length` de 8 antes de omitirlas; ahora
  el límite es **1024** y se muestra la composición del PSD. Probado con ese archivo real
  (~0,5 s, en proceso y por worker) y con un PSD sintético de 15 capas.
- **Versión 2.8.0** en la aplicación, Ajustes, instaladores, manifiesto y scripts; **mismo
  AppId**, por lo que actualizar desde 2.7.0 reemplaza la instalación conservando ajustes y
  catálogo.
- Incluye la ronda del 28/12/2026:
  - **Selector de conversión:** JPEG, PNG, **TIFF**, WebP, AVIF, JPEG XL (TIFF por encima de
    WebP); TIFF sin pérdida ZIP con alfa.
  - **Comparación maximizada y de borde a borde:** la ventana se abre maximizada; las fotos
    llenan el panel (sin margen ni padding; 2 px entre A y B).
  - **Formatos extendidos con los códecs ya incluidos (95 extensiones en total):** PSD/PSB,
    TGA, QOI, OpenEXR, Radiance HDR, JPEG 2000, JPEG XR/HD Photo, DDS, ICO/CUR,
    PNM/Netpbm/PFM, PCX, FITS, XBM, XPM, SGI, SUN Raster, VIFF, DPX, Cineon, WPG, PICT,
    PhotoCD, JNG, MNG, DIB, XCF (solo lectura), APNG/PTIF reales y RAW K25/MDC/RMF/STI,
    además de los formatos ya soportados.
  - **Límites conocidos:** HDR/EXR/DPX se vuelcan a 8 bits sin tone mapping ni conversión de
    color específica; PSD/PSB muestran la imagen compuesta sin editar capas; multi-fotograma
    muestra el primero; el panel de metadatos no rellena dimensiones/bitDepth/colorSpace de
    los formatos extendidos; XCF y los 4 RAW nuevos no tienen muestra real probada. La
    conversión sigue ofreciendo JPEG, PNG, TIFF, WebP, AVIF y JPEG XL. PSD con más de 1024
    capas se rechaza con error controlado.
  - **MSIX/Store:** el manifiesto de trabajo es 2.8.0.0 con 95 extensiones, pero la MSIX
    2.8.0.0 **no se ha construido** (falta Windows SDK/MakeAppx/WACK); la última publicada es
    2.7.0.0. Los instaladores Inno de 2.8.0 son la descarga recomendada.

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

> La app se identifica internamente como «Luma» (**versión 2.8.0**). Si ya tienes instalada
> otra edición de Luma con el mismo AppId, el instalador la reemplazará.
>
> Los instaladores 2.7.0 anteriores se conservan en el historial de git; la versión vigente
> de este repositorio es la 2.8.0.

## Licencia

Luma es software gratuito bajo licencia **MIT**; los textos completos y los avisos de
terceros se incluyen dentro de la instalación. El código fuente no se publica.

## Límites y auditoría

Esta es la edición **básica**. La revisión de cobertura y pendientes (traducciones, firma,
MSIX/Store, pruebas de instalación reales, AppId/versión, PSD multicapa) se documenta para el
equipo en el repositorio privado de código. El repositorio público no incluye fuente, PDB ni
archivos de proyecto.
