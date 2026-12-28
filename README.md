# Luma IMG Básico — instaladores oficiales

Este repositorio contiene **únicamente los instaladores oficiales** de **Luma IMG Básico
2.9.0-REV001** (edición base para Windows 10/11) y sus sumas SHA-256. **No contiene código
fuente**: el código permanece en un repositorio privado. El ZIP reducido de fuentes que se
entregó privadamente al usuario que lo solicitó no se publica aquí.

**Política de privacidad:** [PRIVACIDAD.md](PRIVACIDAD.md) —
<https://github.com/JDSEIKA/luma-img-basico/blob/main/PRIVACIDAD.md> (v1.2, 28/12/2026,
Luma 2.9.0-REV001). URL para el campo «Privacy policy URL» de Microsoft Store.

**Política de versiones desde esta revisión:** la versión visible es **`2.9.0-REV001`**
(base `2.9.0` + revisión de mantenimiento `REV001`). La base **2.9.0 no se cambia** hasta un
cambio grande; de ahora en adelante solo mantenimiento (`REV001 → REV002 → …`). El equivalente
numérico **Store-safe** para Windows/.NET/MSIX es **`2.9.0.0`** (revisión 0; mantenimiento en el 3.er componente: `REV001→2.9.0.0`, `REV002→2.9.1.0`). La Microsoft Store **prohíbe revisión ≠ 0**: el primer paquete `2.9.0.1` fue rechazado; el paquete corregido es `2.9.0.0`.

## Descargas

| Arquitectura | Instalador | Tamaño | SHA-256 |
|---|---|---:|---|
| Windows x64 | [`Luma-Setup-Basico-2.9.0-REV001-x64.exe`](Luma-Setup-Basico-2.9.0-REV001-x64.exe) | 58 752 353 B (56,04 MiB) | `2A80B973249238869289EB0BFAA6B19A3552D4B976E488C15A69CE8E6708F168` |
| Windows ARM64 | [`Luma-Setup-Basico-2.9.0-REV001-arm64.exe`](Luma-Setup-Basico-2.9.0-REV001-arm64.exe) | 49 818 203 B (47,51 MiB) | `E7C8524D5D52037EA09F885F86B04F37E4DB9434F2BF7E857C41B11F079A0C15` |

Sumas en [`SHA256SUMS`](SHA256SUMS) y en cada archivo `.sha256`.

**Verificación (PowerShell):**

```powershell
Get-FileHash .\Luma-Setup-Basico-2.9.0-REV001-x64.exe -Algorithm SHA256
# debe coincidir con 2A80B973249238869289EB0BFAA6B19A3552D4B976E488C15A69CE8E6708F168
```

## Novedades de esta revisión (2.9.0-REV001, 28/12/2026 · mantenimiento)

- **Mantenimiento, sin cambios funcionales respecto a 2.9.0:** nueva etiqueta visible
  **2.9.0-REV001** en app/Ajustes/idiomas/instaladores y equivalente numérico **2.9.0.0**
  (metadatos PE/MSIX e Inno). La base queda congelada en 2.9.0.
- **MSIX para la Store construidas** (2.9.0.0): x64 y ARM64, 95 extensiones, 23 licencias
  (incluidas las de TinyEXR.NET), `runFullTrust`, sin firmar (la Store re-firma); se subirán
  a Partner Center. **La MSIX publicada en la Store sigue siendo 2.7.0.0** hasta esa subida.
  El `.msixupload` contiene los dos `.msix` individuales (no se pudo generar `.msixbundle`
  en el entorno de compilación: `MakeAppx bundle` devuelve `0x80070005`; Microsoft admite el
  formato con `.msix` individuales).
- **Incluye 2.9.0:** **96/96 casos EXR** de OpenEXR Test Images (12 deep + 14 tiled con
  mipmap/ripmap corregidos mediante el respaldo gestionado TinyEXR.NET 1.3.0, MIT/BSD, dentro
  del worker aislado), **PSD con muchas capas** (list-length 8→1024), **95 formatos**,
  selector de conversión JPEG/PNG/**TIFF**/WebP/AVIF/JPEG XL y comparación maximizada de borde
  a borde.
- **Versión 2.9.0-REV001** en app, Ajustes, 20 idiomas, scripts, instalador y manifiesto
  MSIX (`2.9.0.0`); **mismo AppId/identidad** que 2.9.0/2.8.0/2.7.0: actualizar conserva
  ajustes y catálogo.

**Límites conocidos de EXR:** los EXR profundos muestran solo la primera muestra por píxel
(sin composición Z completa); multiparte muestra el primer part; multi-resolución muestra el
nivel base; HDR se muestra en 8 bits sRGB con recorte, sin control de exposición/tone mapping
ni gestión de cromaticidades. PSD/PSB muestran la imagen compuesta sin editar capas; >1024
capas se rechaza con error controlado. Multi-fotograma muestra el primero; el panel de
metadatos no rellena dimensiones/bitDepth/colorSpace de formatos extendidos; XCF y los 4 RAW
nuevos no tienen muestra real probada. La conversión sigue ofreciendo JPEG, PNG, TIFF, WebP,
AVIF y JPEG XL. **MSIX 2.9.0.0:** sin firmar, sin `resources.pri`, sin WACK/instalación local
ejecutada; no subida aún a Partner Center. **Instaladores sin firma de código.**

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

> La app se identifica internamente como «Luma» (**versión 2.9.0-REV001**). Si ya tienes
> instalada otra edición de Luma con el mismo AppId, el instalador la reemplazará.
>
> Los instaladores 2.9.0, 2.8.0 y 2.7.0 anteriores se conservan en el historial de git; la
> versión vigente de este repositorio es la **2.9.0-REV001**.

## Licencia

Luma es software gratuito bajo licencia **MIT**; los textos completos y los avisos de
terceros se incluyen dentro de la instalación. El código fuente no se publica en este
repositorio. La política de privacidad pública es [PRIVACIDAD.md](PRIVACIDAD.md).

## Límites y auditoría

Esta es la edición **básica**. La revisión de cobertura y pendientes (traducciones, firma,
MSIX/Store, pruebas de instalación reales, AppId/versión, PSD multicapa, EXR) se documenta
para el equipo en el repositorio privado de código. El repositorio público no incluye fuente,
PDB ni archivos de proyecto.
