# MASize

Analizador de espacio en disco: analiza una unidad entera (C:, un disco externo o una unidad de red) o cualquier carpeta y enseña qué ocupa el espacio y cómo recuperarlo. Solo lee: borra únicamente lo que tú eliges y, de serie, a la Papelera.

**Software gratuito desarrollado por [Masoft.es](https://masoft.es)**

[![Descargar](https://img.shields.io/github/v/release/MaSoft/MASize?label=Descargar&style=for-the-badge)](https://github.com/MaSoft/MASize/releases/latest)

Más información y el manual también en [masoft.es](https://masoft.es/descargas.html#masize).

![Carpetas](capturas/01-carpetas.webp)

## Características
- Análisis rápido: como administrador lee la tabla NTFS de la unidad (unos 800.000 archivos en unos 15 segundos); si no, varias carpetas a la vez.
- Árbol de carpetas de mayor a menor, con «% del padre» en barra, archivos, carpetas y fecha.
- Mapa de cuadros: cada carpeta del tamaño de lo que ocupa, con el color del tipo que domina.
- Tipos y extensiones: vídeo, fotos, música, documentos, comprimidos, programas y temporales.
- Archivos grandes desde el tamaño que elijas, por tipo, antigüedad y nombre, con «Información»: qué es y si se puede eliminar.
- Repetidos de verdad: mismo contenido comparado byte a byte, con tamaño mínimo y la copia que se conserva.
- Aplicaciones de Sistema, Usuario o Tienda, con lo que ocupan de verdad y desinstalar.
- Limpieza: temporales, cachés, Papeleras, Windows Update, Windows.old, hibernación y controladores antiguos, medido antes de limpiar.
- Historial: cada análisis se guarda para comparar y ver qué ha crecido.
- Informe HTML para leer o imprimir y listas a Excel (CSV).

## Capturas

| | |
|---|---|
| ![Mapa](capturas/02-mapa.webp)<br>**Mapa.** Cada carpeta del tamaño de lo que ocupa; doble clic para entrar. | ![Tipos de archivo](capturas/03-tipos.webp)<br>**Tipos de archivo.** Qué clase de archivos llena el espacio, por tipo y por extensión. |
| ![Archivos grandes](capturas/04-grandes.webp)<br>**Archivos grandes.** Desde el tamaño que elijas, con filtros por tipo y antigüedad. | ![Repetidos](capturas/05-repetidos.webp)<br>**Repetidos.** Archivos con el mismo contenido; se marca solo lo que sobra. |
| ![Limpieza](capturas/06-limpieza.webp)<br>**Limpieza.** Primero se mide; luego se limpia lo marcado, de serie a la Papelera. | ![Historial](capturas/07-historial.webp)<br>**Historial.** Compara un análisis con el anterior y mira qué ha crecido. |

## Requisitos

| | |
|---|---|
| Sistema | Windows 10 u 11 de 64 bits |
| Permisos | Usuario normal. Como administrador: análisis por tabla NTFS (más rápido), carpetas cerradas visibles y la limpieza de Windows. |
| Unidades | NTFS, FAT32, exFAT, ReFS y de red. La lectura por tabla solo en NTFS local; el resto, carpeta a carpeta. |
| Instalación | Instalador para tu usuario, sin permisos de administrador, o ejecutable único que se copia y se abre; no hace falta instalar nada más. |

Analizar no cambia nada. Avisa de lo que es de Sistema y protege las carpetas principales; revisa antes de borrar definitivamente.

## Descarga y comprobación

En [Releases](https://github.com/MaSoft/MASize/releases/latest) están el instalador (`MASize_Setup_v1.0.5.exe`), el ejecutable único (`MASize_v1.0.5.exe`), sus huellas SHA-256 y el manual. Para comprobar que la descarga está completa, en PowerShell:

```powershell
Get-FileHash .\MASize_Setup_v1.0.5.exe
Get-FileHash .\MASize_v1.0.5.exe
```

Deben coincidir con `a78eb5c0f98a0066353b81af0b5f92cf63064c74bb11ec866b4937c45d76198e` (instalador) y `fae873a1c5f86ec5cd34248ed6b4093993d68a0ae0fbbe17273cc4ea4b90327b` (ejecutable único).

## Manual

[manual_MASize.html](https://github.com/MaSoft/MASize/releases/latest/download/manual_MASize.html): descárgalo y ábrelo en el navegador.

## Aviso legal

MASize es gratuito y se entrega tal cual, sin garantía de ningún tipo. Al descargarlo y usarlo aceptas el aviso legal y las limitaciones de su manual.

> ⚠ Borrar archivos es responsabilidad de quien los borra. MASize avisa de lo que es de Sistema y protege las carpetas principales, pero no puede saber si un archivo concreto es necesario para ti o para un programa. Revisa antes de borrar definitivamente y ten copias de seguridad.

**Limitaciones y exclusión de responsabilidad**
- La lectura de la tabla NTFS es solo de lectura y necesita administrador; si la tabla tiene una forma rara (muy fragmentada), se analiza carpeta a carpeta.
- Los flujos alternativos de datos (por ejemplo, la marca «descargado de Internet») no se suman.
- Los tamaños de las apps de la Tienda pueden no incluir sus datos guardados en el perfil del usuario.
- La limpieza de componentes (DISM), la hibernación (powercfg) y los controladores (pnputil) los hace Windows; MASize solo los lanza y muestra su avance.
- MASize se proporciona tal cual, sin garantía de ningún tipo.

Este repositorio solo contiene el programa compilado y su documentación. © Masoft.es. Todos los derechos reservados.
