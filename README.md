# Luma IMG Básico — instaladores oficiales

Este repositorio contiene **únicamente los instaladores oficiales** de **Luma IMG Básico**
(edición base de Luma 2.7.0 para Windows 10/11) y sus sumas SHA-256. **No contiene código
fuente**: el código permanece en un repositorio privado.

## Descargas

| Arquitectura | Instalador | Tamaño | SHA-256 |
|---|---|---:|---|
| Windows x64 | [`Luma-Setup-Basico-2.7.0-x64.exe`](Luma-Setup-Basico-2.7.0-x64.exe) | 58 530 209 B (55,82 MiB) | `05B15E251D5BAC3B9E2DF6DF9D3931EE061FB5BD3022785B54F6BB5F13364983` |
| Windows ARM64 | [`Luma-Setup-Basico-2.7.0-arm64.exe`](Luma-Setup-Basico-2.7.0-arm64.exe) | 49 589 300 B (47,29 MiB) | `B79012AE4C593A7A4E78EB46688C1512853360E24B0CE1FB9420F1CEC73979D3` |

Sumas en [`SHA256SUMS`](SHA256SUMS) y en cada archivo `.sha256`.

**Verificación (PowerShell):**

```powershell
Get-FileHash .\Luma-Setup-Basico-2.7.0-x64.exe -Algorithm SHA256
# debe coincidir con 05B15E251D5BAC3B9E2DF6DF9D3931EE061FB5BD3022785B54F6BB5F13364983
```

## Novedades de esta entrega (27/12/2026)

- **Conversión a TIFF clásico sin pérdida** en «Convertir imágenes»: 8 bits/canal sRGB,
  alfa conservado, compresión ZIP y redimensionado opcional.
- **Interfaz multiidioma (20 idiomas)** con selector en **Ajustes › Apariencia › Idioma de la
  interfaz** (español por defecto): English, 简体中文, हिन्दी, العربية, Português (Brasil),
  বাংলা, Русский, 日本語, Deutsch, Français, 한국어, Italiano, Türkçe, Tiếng Việt,
  Bahasa Indonesia, ไทย, Polski, Українська, فارسی.
- Resto de funciones: visor rápido de fotografías y RAW, metadatos EXIF/IPTC/XMP,
  comparación, impresión, presentación, etiquetas y conversión a JPEG/PNG/WebP/AVIF/JPEG XL/TIFF.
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
