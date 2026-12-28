# Política de privacidad de Luma

**Última actualización:** 28 de diciembre de 2026 · **Versión:** 1.2 (Luma 2.9.0-REV001)

Luma es un visor fotográfico de escritorio para Windows 10 y Windows 11 (x64 y ARM64),
distribuido como aplicación autocontenida y gratuita. **Su código fuente es privado y no se
publica**; los ejecutables públicos se distribuyen a través de Microsoft Store (Luma IMG
Visor) y de los instaladores oficiales publicados en GitHub
(`JDSEIKA/luma-img-basico`, solo instaladores y hashes). Los binarios de Luma se distribuyen
bajo licencia MIT.
Esta política explica qué hace Luma con la información que hay en tu equipo. En resumen:
**Luma funciona en local, no requiere cuenta, no incluye telemetría ni publicidad y no envía
tus fotos, metadatos ni datos de uso a ningún servidor.**

**Responsable:** Luma Project (Mini Software).
**Contacto de privacidad y soporte:** canal de soporte de la ficha de
[Luma IMG Visor en Microsoft Store](https://apps.microsoft.com/detail/9NKD0CDXZLMT).

---

## 1. Ámbito

Esta política se aplica a la aplicación de escritorio Luma para Windows (el ejecutable, sus
instaladores x64 y ARM64 y el paquete MSIX). No se aplica a Microsoft Store, a Windows Update
ni a otros sitios y servicios de terceros, que se rigen por sus propias políticas. El código
fuente es privado y no se distribuye públicamente.

## 2. Información que Luma NO recopila

- **No** crea cuentas ni pide inicio de sesión, correo electrónico, nombre o teléfono.
- **No** incluye telemetría, analítica, informes de fallos automáticos ni identificadores de
  dispositivo o publicidad.
- **No** envía a Internet tus fotografías, miniaturas, nombres de archivo, metadatos EXIF/IPTC/XMP,
  rutas, catálogo, ajustes ni registros.
- **No** vende ni comparte información con terceros.
- **No** rastrea tu actividad en otras aplicaciones ni en sitios web.

La aplicación no realiza peticiones de red para funcionar. El único contenido externo que
puede abrirse es el enlace a la Microsoft Store para instalar las extensiones HEIF/HEVC de
Windows (botones «Abrir HEIF Image Extensions», «Buscar HEVC Video Extensions» y similares en
Ajustes › RAW o en el aviso de HEIF). Ese enlace se abre en tu navegador **solo si haces clic**
y ya no depende de Luma.

## 3. Datos que se tratan en tu equipo

Luma accede únicamente a lo necesario para ser un visor de fotos:

| Dato | Dónde está | Para qué |
|---|---|---|
| Fotografías y carpetas que abres | En la ubicación que elijas (disco local, unidad de red, extraíble…) | Leerlas y mostrar vistas previas, miniaturas, histograma, metadatos e impresión. **Nunca se modifica el original.** |
| Metadatos EXIF/IPTC/XMP e ICC | Incrustados en las fotos elegidas | Mostrarlos en español en el panel de información y en la comparación. Solo lectura. |
| `settings.json` | `%LOCALAPPDATA%\Luma` (o la carpeta indicada con `LUMA_DATA_DIR`) | Guardar tus preferencias (tema, RAW, caché, atajos, campos visibles…). |
| `catalog.db` | `%LOCALAPPDATA%\Luma` | Guardar tu clasificación: estrellas, banderas, etiquetas de color y rotación visual, por ruta de archivo. No se escribe en tus fotos ni se sincroniza entre equipos. |
| Miniaturas e índice de caché | `%LOCALAPPDATA%\Luma\cache` (ruta configurable) | Acelerar la navegación. Se pueden borrar desde Ajustes › Caché y rendimiento. |
| Registros (`logs`) | `%LOCALAPPDATA%\Luma\logs` | Diagnóstico local: nombre de archivo, tiempos de decodificación, tamaño/dimensiones y mensajes de error. Pueden incluir nombres de archivo o rutas; **no** incluyen el contenido de las imágenes. Rotan por día y son locales. |
| Temporales de trabajo | `%LOCALAPPDATA%\Luma` y carpetas temporales de los procesos de decodificación | Archivos de paso (`w-<token>\out.bin`, etc.) que se borran al terminar cada decodificación; se limpian los huérfanos antiguos. |

La ubicación por defecto es `%LOCALAPPDATA%\Luma`. Si defines la variable de entorno
`LUMA_DATA_DIR`, se usa esa carpeta. Puedes eliminar estos datos en cualquier momento borrando
la carpeta (con Luma cerrado); al desinstalar, la aplicación se elimina y los datos locales
pueden permanecer en `%LOCALAPPDATA%\Luma` hasta que los borres manualmente.

**Acciones que escriben algo, siempre por indicación tuya:**

- **Ajustes › Guardar cambios:** guarda tus preferencias.
- **Guardar copia rotada:** crea un archivo **nuevo** en la carpeta que elijas; el original no
  se toca.
- **Eliminar:** mueve la fotografía actual a la **Papelera de reciclaje** de Windows (pide
  confirmación y usa el mecanismo de Windows; en unidades de red o extraíbles puede advertir
  de que no habrá Papelera). Luma no borra permanentemente por su cuenta.
- **Copiar metadatos:** escribe el texto elegido en el portapapeles de Windows.
- **Imprimir:** envía la imagen a la impresora que elijas mediante el sistema de impresión de
  Windows.
- **Asociaciones / acceso directo (opcional):** solo si marcas la casilla en el instalador o
  pulsas «Registrar» en Ajustes › Asociaciones; se guardan en tu perfil de usuario (HKCU).
- **Abrir carpeta de caché / Mostrar archivo:** abre el Explorador de Windows en una ruta
  local.

No se envía nada de lo anterior fuera de tu equipo.

## 4. Terceros y componentes incluidos

Luma incorpora componentes de terceros que se ejecutan **localmente** como parte de la
aplicación y no transmiten datos por sí mismos: .NET 10 y WPF (Microsoft), FFmpeg 9.1 (solo
decodificación HEVC, LGPL), LibRaw 0.23, Magick.NET/ImageMagick, **TinyEXR.NET 1.3.0**
(respaldo de EXR profundos y multinivel; MIT/BSD), MetadataExtractor, XmpCore,
SQLitePCLRaw/SQLite (Microsoft.Data.Sqlite) y luma_heif. Las licencias y avisos se incluyen con la aplicación instalada (`NOTICE`, `THIRD-PARTY-NOTICES.md` y `licenses/`), también en el paquete MSIX.

No hay anuncios, SDK de analítica, servicios de suscripción ni compras integradas.

**Servicios de terceros que puedes usar por tu cuenta:** si usas Microsoft Store para
descargar o actualizar Luma, o contactas con el soporte a través de la ficha de Store, esa
plataforma trata datos según sus propias políticas (Microsoft). Luma no recibe copia de esa
información.

## 5. Seguridad y conservación

- El procesamiento ocurre en tu equipo. Los formatos modernos y el RAW se decodifican en
  procesos hijos aislados con límites de recursos y tiempo; los archivos se leen en modo de
  solo lectura.
- Los datos locales se conservan hasta que los borres o desinstales la aplicación (y borres
  `%LOCALAPPDATA%\Luma`). Los registros rotan a diario; la caché se puede podar o vaciar desde
  Ajustes.
- Ningún sistema es infalible: protege el acceso a tu sesión de Windows y a tus unidades como
  lo harías con cualquier visor de imágenes. Luma no cifra el catálogo ni la caché local.

## 6. Menores

Luma no está dirigida a menores de 13 años y no recopila conscientemente información de
menores. Al no existir cuentas ni recogida de datos, no hay datos personales que podamos
eliminar a petición; aun así, puedes contactarnos mediante el canal de soporte de la ficha de
Microsoft Store.

## 7. Tus derechos y cómo ejercerlos

Como Luma no recopila datos personales en servidores, no hay un registro que debamos
entregar o suprimir: toda la información está en tu equipo y puedes verla, editarla o
eliminarla desde la propia aplicación o borrando `%LOCALAPPDATA%\Luma`. Si tienes dudas o
quieres plantear una solicitud, escríbenos mediante el canal de soporte de la ficha de
[Luma IMG Visor en Microsoft Store](https://apps.microsoft.com/detail/9NKD0CDXZLMT), sin
incluir información personal sensible.

## 8. Cambios en esta política

Cualquier cambio se publicará en la URL pública de esta política
(<https://github.com/JDSEIKA/luma-img-basico/blob/main/PRIVACIDAD.md>) y en la ficha de la
aplicación, con la fecha de «Última actualización» revisada. Si una versión futura añadiera funciones en red (por ejemplo,
actualizaciones o sincronización), se documentaría aquí y en la ficha de la aplicación antes
de activarlas.

## 9. Contacto

- **Aplicación:** [Luma IMG Visor — Microsoft Store](https://apps.microsoft.com/detail/9NKD0CDXZLMT)
- **Soporte y privacidad:** canal de soporte de la ficha de Luma IMG Visor en Microsoft Store
- **Código fuente:** privado, no publicado

---

*Este documento es la política de privacidad de Luma. Está publicada en
<https://github.com/JDSEIKA/luma-img-basico/blob/main/PRIVACIDAD.md> y enlazada desde la
ficha de Microsoft Store en el campo «Privacy policy URL».*
