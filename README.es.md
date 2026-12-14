<div align="center">

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Apex FPS Fix — FPS booster y optimizador de configuración gratis para Apex Legends en Windows">
</a>

<h1>Apex FPS Fix — subir FPS en Apex Legends gratis y optimizar la configuración</h1>

<p>
<b>Apex FPS Fix</b> es un <b>FPS booster y optimizador de configuración para Apex Legends</b> gratis y de código abierto para Windows 10 y 11 que <b>quita las caídas de FPS y los tirones</b> ajustando <b>videoconfig.txt</b>, las <b>opciones de inicio</b> y algunos ajustes de Windows.<br>
Después <b>bloquea el archivo de configuración para que las actualizaciones de temporada dejen de reiniciarlo</b>. Cada cambio se muestra antes de aplicarse, se respalda y se puede restaurar en un clic. Licencia MIT, sin cuenta, sin anuncios.
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases"><img src="https://img.shields.io/github/downloads/typhoonhealerfly/apex-fps-fix/total?style=flat-square&labelColor=171717&color=262626&label=downloads" alt="Descargas totales de Apex FPS Fix"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square&labelColor=171717" alt="Licencia MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-262626?style=flat-square&labelColor=171717" alt="Windows 10 y Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <b>Español</b> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">Descargas</a> ·
<a href="#funciones">Funciones</a> ·
<a href="#descarga-e-instalación">Instalación</a> ·
<a href="#antitrampas-y-seguridad">Antitrampas</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a>
</p>

<img src="assets/gifs/apply-fps-fixes.gif" width="92%" alt="Demo de Apex FPS Fix: al hacer clic en Apply 9 fixes se aplica cada arreglo de Apex Legends uno por uno y luego Undo devuelve la configuración anterior">

</div>

---

## De un vistazo

| | |
|---|---|
| **Qué es** | FPS booster y optimizador de configuración hecho solo para Apex Legends |
| **Precio** | Gratis. Sin versión de pago, sin cuenta, sin anuncios |
| **Licencia** | MIT, código abierto |
| **Plataformas** | Windows 10 y 11 (64 bits); Apex Legends de la EA app o de Steam |
| **Datos** | Sin telemetría. La única petición de red es la búsqueda de actualizaciones en GitHub Releases, y la puedes desactivar |
| **Funciones principales** | 9 arreglos en un clic con estimación de antes y después, editor de `videoconfig.txt` con bloqueo de solo lectura, opciones de inicio para tu tasa de refresco, benchmark en el Campo de tiro (Firing Range) con 1% low, copias de seguridad y restauración en un clic |
| **Qué cambia / qué nunca toca** | Cambia `videoconfig.txt`, las opciones de inicio que pegas, el plan de energía de Windows, las capturas de Game Bar, la programación de GPU y la caché de sombreadores de DirectX. Nunca inyecta código, no lee la memoria del juego, no engancha DirectX ni modifica archivos del juego |
| **Antitrampas** | Apex Legends usa Easy Anti-Cheat; nada en esta app toca el proceso del juego. Ninguna herramienta de terceros puede prometer nada en nombre de EA o Respawn |
| **Alternativa a** | Guías manuales de YouTube / Reddit, Razer Cortex, Hone |

## Contenido

- [Qué hace](#qué-hace)
- [Funciones](#funciones)
- [Descarga e instalación](#descarga-e-instalación)
- [Inicio rápido](#inicio-rápido)
- [Comparación con guías y otros boosters](#comparación-con-guías-y-otros-boosters)
- [Casos de uso](#casos-de-uso)
- [Antitrampas y seguridad](#antitrampas-y-seguridad)
- [Copia de seguridad y restauración](#copia-de-seguridad-y-restauración)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Hoja de ruta](#hoja-de-ruta)
- [Cómo contribuir](#cómo-contribuir)
- [Licencia y aviso legal](#licencia-y-aviso-legal)

## Qué hace

Casi todas las guías para subir FPS en Apex Legends se reducen a los mismos pocos pasos: editar `videoconfig.txt`, poner un par de opciones de inicio, cambiar algunos ajustes de Windows y repetirlo todo después del siguiente parche de temporada. Apex FPS Fix hace esos pasos por ti y te muestra exactamente qué cambió.

- **Hecho para Apex Legends.** Lee tu `videoconfig.txt` actual, tu GPU, tu VRAM y tu monitor, y recomienda valores para tu PC, no un preset genérico.
- **Transparente.** Cada valor aparece como *actual → recomendado* antes de escribir nada. No hay nada escondido detrás de un botón de "boost".
- **Reversible.** Se guarda una copia de seguridad antes de cada cambio. Tu configuración original de la primera ejecución nunca se borra.
- **Gratis y de código abierto.** Licencia MIT, sin cuenta, sin anuncios, sin telemetría.

En la PC de prueba de las capturas (RTX 3070, Ryzen 7 5800X3D, monitor de 240 Hz, 1080p, Campo de tiro) el promedio pasó de **162 a 214 FPS** y el 1% low de **88 a 139 FPS**. Tu resultado depende de tu hardware y de cómo estaba tu configuración antes.

## Funciones

<table>
<tr>
<td width="50%" valign="top">

### Arreglos en un clic con estimación de antes y después
La pantalla Fixes muestra 9 arreglos ordenados por impacto: renderizado en todos los núcleos de la CPU (`mat_queue_mode 2`), resolución adaptativa desactivada, sombras y luz volumétrica más bajas, un presupuesto de texturas que cabe en tu VRAM, una caché de sombreadores de DirectX nueva, un límite de FPS para tu tasa de refresco y 3 ajustes de Windows. Desmarca lo que quieras conservar y haz clic en **Apply**.

</td>
<td width="50%"><img src="assets/screenshots/apex-fps-fixes.png" width="100%" alt="Pantalla de arreglos de Apex FPS Fix: 9 arreglos pueden sumar 52 FPS, promedio de 162 a 214 FPS y 1% low de 88 a 139 FPS en Apex Legends"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-videoconfig-settings.png" width="100%" alt="Editor de videoconfig.txt de Apex con valores actuales y recomendados y un bloqueo de solo lectura para que las actualizaciones no reinicien la configuración"></td>
<td width="50%" valign="top">

### Editor de videoconfig.txt con bloqueo de solo lectura
Ve lado a lado cada línea modificada de `videoconfig.txt`: valor actual, valor recomendado y qué hace en palabras simples. **Lock file** pone el archivo en solo lectura para que un parche de temporada no pueda sobrescribirlo, que es la razón habitual por la que se reinicia la configuración de Apex después de una actualización. Desbloquéalo antes de cambiar los gráficos dentro del juego.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Opciones de inicio para tu monitor
Apex FPS Fix detecta tu tasa de refresco y arma las opciones de inicio por ti: `+fps_max 237 -novid` en un monitor de 240 Hz (tasa de refresco menos 3, que funciona bien con NVIDIA Reflex). Las opcionales como `-fullscreen` o `-preload` vienen explicadas, y `-high` está marcada como no recomendada. Copia la línea y pégala en la EA app o en Steam.

</td>
<td width="50%"><img src="assets/screenshots/apex-launch-options.png" width="100%" alt="Mejores opciones de inicio de Apex Legends: +fps_max 237 y -novid para un monitor de 240 Hz, con dónde pegarlas en la EA app y en Steam"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fps-benchmark.gif" width="100%" alt="Benchmark de FPS de Apex Legends en el Campo de tiro: la línea de FPS después de los arreglos se dibuja durante 60 segundos y el promedio de FPS cambia de 162 a 214"></td>
<td width="50%" valign="top">

### Benchmark integrado
Corre 60 segundos en el Campo de tiro antes y después. Apex FPS Fix registra los tiempos de fotograma desde Windows con PresentMon y muestra el promedio de FPS, el 1% low y el tiempo de fotograma en una sola gráfica, así ves si un cambio ayudó en tu PC en lugar de fiarte de un video.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Copias de seguridad y restauración en un clic
Antes de cada cambio se guarda una copia de seguridad del archivo de configuración, las opciones de inicio y los ajustes de Windows, además de una semanal y tu configuración original de la primera ejecución. Elige una copia, revisa qué va a volver a como estaba y haz clic en **Restore**.

</td>
<td width="50%"><img src="assets/screenshots/apex-settings-backup-restore.png" width="100%" alt="Copias de seguridad de Apex FPS Fix: restaurar la configuración de Apex Legends, videoconfig.txt y las opciones de inicio desde una copia"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-fps-fix-settings.png" width="100%" alt="Ajustes de Apex FPS Fix: carpeta del juego, monitor, GPU y CPU detectados, aviso de reinicio por parche y bloqueo de la configuración"></td>
<td width="50%" valign="top">

### Ajustes
La carpeta del juego, el launcher, el monitor, la GPU y la CPU se detectan automáticamente. Puedes activar un aviso cuando un parche reinicia tu configuración, mantener el archivo bloqueado, hacer copias semanales y restaurar tu configuración original al desinstalar.

</td>
</tr>
</table>

## Descarga e instalación

| | Paquete | Enlace / comando |
|---|---|---|
| **Windows 10 / 11** (64 bits) | Instalador `.exe` | [ApexFPSFix-Setup-1.0.0-x64.exe](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-Setup-1.0.0-x64.exe) |
| | Portable `.zip` | [ApexFPSFix-1.0.0-portable-x64.zip](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-1.0.0-portable-x64.zip) |
| | winget | `winget install ApexFPSFix.ApexFPSFix` |
| | Scoop | `scoop bucket add extras && scoop install apex-fps-fix` |

**Requisitos:** Windows 10 u 11 (64 bits), Apex Legends instalado con la EA app o con Steam. Unos 9 MB. Los permisos de administrador se piden una sola vez, solo para el ajuste de programación de GPU (se aplica después de reiniciar).

> Las versiones están firmadas e incluyen sumas de verificación SHA-256. Descarga solo desde [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases).

## Inicio rápido

1. **Cierra Apex Legends** y abre Apex FPS Fix. Encuentra el juego y tu archivo de configuración por sí solo.
2. **Revisa los arreglos** en la pantalla Fixes y haz clic en **Apply 9 fixes**. Primero se guarda una copia de seguridad.
3. **Pega las opciones de inicio** de la pantalla Launch options en la EA app o en Steam y luego inicia el juego.

Opcional: corre el benchmark en el Campo de tiro antes del paso 2 y otra vez después del paso 3 para ver la diferencia en tu PC.

## Comparación con guías y otros boosters

| | **Apex FPS Fix** | Guías manuales (YouTube, Reddit) | "FPS boosters" de pago | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| Precio | **Gratis (MIT)** | Gratis | Pago único o suscripción | Gratis | Plan gratis y plan de pago |
| Hecho para Apex Legends | Sí | Sí | Normalmente genérico | No, booster general de juegos | Presets para algunos juegos |
| Edita `videoconfig.txt` | Sí, valor por valor | A mano | Depende | No | Depende |
| Muestra cada cambio antes de aplicarlo | Sí | Tú haces cada cambio | Pocas veces | En parte | En parte |
| Copia de seguridad y restauración en un clic | Sí | Copia manual | Depende | En parte | En parte |
| Bloqueo de solo lectura contra reinicios por parche | Sí | A mano | Pocas veces | No | No que sepamos |
| Benchmark de antes y después | Sí | No | Depende | Contador de FPS | En parte |
| Código abierto | Sí | No aplica | Pocas veces | No | No |

Las guías manuales son una buena forma de aprender qué hace cada ajuste, y Apex FPS Fix sigue los mismos consejos. Solo te ahorra el tiempo y guarda una copia de seguridad. Razer Cortex y Hone son herramientas más amplias que cubren muchos juegos y Windows en general; Apex FPS Fix se enfoca en un solo juego con más detalle.

<sub>Basado en información pública a la fecha de la v1.0.0; se agradecen correcciones. Los productos cambian seguido. Si algo aquí está mal, por favor [abre un issue](https://github.com/typhoonhealerfly/apex-fps-fix/issues). Las marcas pertenecen a sus dueños.</sub>

## Casos de uso

### Quitar las caídas de FPS en Apex Legends durante las peleas
Las caídas de FPS en las peleas suelen venir de las sombras, la luz volumétrica y la resolución adaptativa. La pantalla Fixes baja los ajustes más pesados y conserva el resto de tu configuración. El 1% low del benchmark muestra si las caídas se hicieron más pequeñas.

### Quitar tirones en Apex (stutter)
Los tirones al cargar zonas nuevas muchas veces se deben a un presupuesto de texturas demasiado grande para tu VRAM o a una caché de sombreadores vieja. Apex FPS Fix ajusta `stream_memory` a tu tarjeta y limpia la caché de sombreadores de DirectX. La primera partida después de eso va un poco más irregular mientras se reconstruyen los sombreadores.

### La configuración de Apex se reinicia después de cada actualización
Los parches de temporada muchas veces reemplazan `videoconfig.txt`. Bloquea el archivo (solo lectura) y activa *Warn me when a patch resets my settings*. Si aun así se reinicia, restaura la última copia de seguridad en un clic.

### Apex Legends en una PC de bajos recursos o laptop
En una GPU de 4 GB o en una laptop, lo que más importa son los arreglos de presupuesto de texturas y de sombras. La app elige valores para tu VRAM y el benchmark te dice si un cambio ayudó. No puede hacer que una GPU sea más rápida de lo que es; quita ajustes que cuestan mucho y se ven casi igual.

### Mejores opciones de inicio de Apex para 144 Hz y 240 Hz
Usa `+fps_max` con tu tasa de refresco menos 3 (`141` en 144 Hz, `162` en 165 Hz, `237` en 240 Hz) y `-novid`. La mayoría de las otras opciones de inicio de las guías viejas no hacen nada en las versiones actuales o pueden causar problemas.

## Antitrampas y seguridad

Apex Legends usa Easy Anti-Cheat. Apex FPS Fix solo hace lo que tú podrías hacer a mano en los menús del juego, en los archivos de configuración y en los ajustes de Windows:

| Sí hace | Nunca hace |
|---|---|
| Editar `videoconfig.txt`, el mismo archivo que escribe el menú de video del juego | Inyectar código ni cargar DLL en el juego |
| Poner ese archivo en solo lectura | Leer ni escribir la memoria del juego |
| Darte opciones de inicio para pegar en la EA app o en Steam | Enganchar DirectX ni dibujar un overlay sobre el juego |
| Cambiar el plan de energía de Windows, las capturas de Game Bar y la programación de GPU | Modificar archivos del juego, el proceso del juego ni Easy Anti-Cheat |
| Limpiar la caché de sombreadores de DirectX | Enviar entradas al juego ni automatizar nada en una partida |
| Leer los tiempos de fotograma desde Windows (PresentMon) durante el benchmark | Ejecutarse mientras juegas, salvo que inicies un benchmark |

Nada toca el proceso del juego. Dicho esto, ninguna herramienta de terceros puede prometer nada en nombre de EA o Respawn, y esta tampoco. Si sus reglas cambian, sigue sus reglas.

## Copia de seguridad y restauración

<img src="assets/gifs/restore-backup.gif" width="92%" alt="Restaurar la configuración de Apex Legends desde una copia de seguridad: los valores de videoconfig.txt, las opciones de inicio y los ajustes de Windows vuelven al estado guardado">

- Se guarda una copia de seguridad **antes de cada cambio**: archivo de configuración, opciones de inicio y los ajustes de Windows que tocó la app.
- Se conserva una **copia semanal** durante 8 semanas. Tu **configuración original** de la primera ejecución nunca se borra.
- Al restaurar, primero se guarda el estado actual como una copia nueva, así que también puedes deshacer una restauración.
- Las copias son archivos normales en `%LOCALAPPDATA%\ApexFPSFix\backups`. Si prefieres, puedes copiar `videoconfig.txt` de vuelta a mano.
- Con *Restore original settings on uninstall* activado, al desinstalar todo vuelve a como estaba.

## Preguntas frecuentes

<details>
<summary><b>¿Apex FPS Fix es gratis?</b></summary>

Sí. Es gratis y de código abierto con licencia MIT. No hay versión de pago, ni cuenta, ni anuncios.
</details>

<details>
<summary><b>¿Me pueden banear por usar Apex FPS Fix?</b></summary>

Ninguna herramienta puede prometer eso en nombre de EA o Respawn, pero Apex FPS Fix solo hace lo que tú podrías hacer a mano. Cambia el propio archivo de configuración del juego, te da opciones de inicio y cambia algunos ajustes de Windows. Nada toca el proceso del juego, y no hay inyección ni acceso a memoria. Consulta [Antitrampas y seguridad](#antitrampas-y-seguridad).
</details>

<details>
<summary><b>¿Por qué se reinicia la configuración de Apex Legends después de una actualización?</b></summary>

Porque los parches de temporada a veces reemplazan `videoconfig.txt` con los valores por defecto. Activa **Lock file** para ponerlo en solo lectura y que el parche no pueda sobrescribirlo. Desbloquéalo antes de cambiar los gráficos dentro del juego, o esos cambios no se van a guardar.
</details>

<details>
<summary><b>¿Dónde está el archivo videoconfig.txt de Apex Legends?</b></summary>

`%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt`. Es la misma ruta para la EA app y para Steam. Apex FPS Fix lo encuentra automáticamente y lo puede abrir por ti.
</details>

<details>
<summary><b>¿Cuáles son las mejores opciones de inicio para Apex Legends?</b></summary>

`+fps_max` con tu tasa de refresco menos 3 (por ejemplo `+fps_max 237` en 240 Hz) y `-novid` para saltar el video de introducción. `-fullscreen`, `-refresh` y `-preload` solo ayudan en casos específicos. `-high` casi nunca ayuda y puede causar tirones.
</details>

<details>
<summary><b>¿Quita los tirones y las caídas de FPS?</b></summary>

Sí, si vienen de la configuración: arregla sombras, luz volumétrica, resolución adaptativa, presupuesto de texturas, caché de sombreadores y plan de energía. No puede arreglar el lag del servidor, el sobrecalentamiento, un disco lleno ni un driver que falla. Corre el benchmark antes y después para ver qué cambió en tu PC.
</details>

<details>
<summary><b>¿Sirve en una PC de bajos recursos o en una laptop?</b></summary>

Sí, muchas veces más que en una PC potente, porque el presupuesto de texturas y las sombras cuestan más en GPU pequeñas. En laptops, conecta el cargador: con batería, Windows limita la GPU sin importar la configuración que uses.
</details>

<details>
<summary><b>¿Cómo deshago todo?</b></summary>

Abre **Backups**, elige *Original settings* y haz clic en **Restore**. O desinstala con *Restore original settings on uninstall* activado. Consulta [Copia de seguridad y restauración](#copia-de-seguridad-y-restauración).
</details>

<details>
<summary><b>¿Funciona con Steam y con la EA app?</b></summary>

Sí. El archivo de configuración es el mismo para los dos. Las opciones de inicio se muestran como texto para pegar en el launcher que uses.
</details>

<details>
<summary><b>¿Apex FPS Fix envía algún dato?</b></summary>

No. No hay telemetría. La única petición de red es la búsqueda de actualizaciones en GitHub Releases, y la puedes desactivar en Settings.
</details>

## Hoja de ruta

- [x] Pantalla de arreglos con estimación de antes y después
- [x] Editor de `videoconfig.txt` con bloqueo de solo lectura
- [x] Opciones de inicio para tu tasa de refresco
- [x] Benchmark en el Campo de tiro (PresentMon)
- [x] Copias de seguridad, copias semanales y restauración en un clic
- [ ] Perfiles para laptop con batería y conectada a la corriente
- [ ] Escribir las opciones de inicio de Steam directamente mientras Steam está cerrado
- [ ] Traducciones al español, portugués y alemán

Las ideas y los votos van en [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions).

## Hecho con

<p>
<img src="https://img.shields.io/badge/Rust-core-262626?style=flat-square&labelColor=171717&logo=rust&logoColor=f0f0f0" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-262626?style=flat-square&labelColor=171717&logo=tauri&logoColor=f0f0f0" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-262626?style=flat-square&labelColor=171717&logo=typescript&logoColor=f0f0f0" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-262626?style=flat-square&labelColor=171717" alt="PresentMon">
</p>

El código fuente de la interfaz está en [`design/`](design/DESIGN.md). Todas las capturas y GIF de este README se generan a partir de él.

## Cómo contribuir



<a href="https://github.com/typhoonhealerfly/apex-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=typhoonhealerfly/apex-fps-fix" alt="Colaboradores de Apex FPS Fix"></a>

### Historial de estrellas

<a href="https://star-history.com/#typhoonhealerfly/apex-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=typhoonhealerfly/apex-fps-fix&type=Date&theme=dark" alt="Gráfica del historial de estrellas de Apex FPS Fix" width="600">
</a>

## Licencia y aviso legal

Apex FPS Fix se publica bajo la [Licencia MIT](LICENSE). Se ofrece tal cual; lo usas bajo tu propio riesgo. Respalda todo lo que te importe y sigue los términos de servicio del juego.

Not affiliated with or endorsed by Electronic Arts Inc. or Respawn Entertainment. Apex Legends is a trademark of Electronic Arts Inc.

No está afiliado ni respaldado por Electronic Arts Inc. ni Respawn Entertainment. Apex Legends es una marca comercial de Electronic Arts Inc.

---

<div align="center">

**Si Apex FPS Fix te ayudó, dale una estrella al repo para que otros jugadores lo encuentren.**

<sub>Palabras clave: subir FPS Apex Legends · aumentar FPS Apex · quitar tirones Apex · caídas de FPS Apex · mejores opciones de inicio Apex · se reinicia la configuración de Apex · Apex videoconfig.txt · Apex Legends en PC de bajos recursos · optimizador de configuración de Apex gratis para Windows</sub>

</div>
