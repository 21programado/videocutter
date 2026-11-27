# Recortador de video

Aplicación de escritorio para Windows con interfaz sencilla que permite **recortar fragmentos de un video y unirlos en uno solo**. Funciona de dos maneras:

- **Por URL**: descarga el video (por ejemplo de YouTube) y recorta los fragmentos elegidos.
- **Con un archivo local**: recorta un video que ya tienes en tu computadora.

## ⚠️ Aviso de uso

Esta herramienta es para **uso personal**. Descargar, recortar o redistribuir videos que no son de tu propiedad puede infringir derechos de autor y los términos de servicio de las plataformas. Cada usuario es responsable del uso que le dé. Para trabajar con videos propios o con permiso, usa preferentemente el modo de archivo local.

## Descarga y uso (Windows)

1. Ve a la sección [**Releases**](../../releases) y descarga `RecortadorDeVideo.exe`.
2. Ejecútalo con doble clic. No necesitas instalar Python ni nada más.
3. Elige el origen: **URL** o **Archivo local**.
4. Agrega los fragmentos a conservar con su **Inicio** y **Fin** (formato `MM:SS` u `HH:MM:SS`).
5. Elige dónde guardar el resultado con **Guardar como...**.
6. Pulsa **Recortar y unir** y espera a que aparezca el mensaje de finalización.

> La primera vez que se abre puede tardar unos segundos. Es normal.

## 🔄 Si la descarga por URL deja de funcionar

El modo URL depende de [yt-dlp](https://github.com/yt-dlp/yt-dlp). Plataformas como YouTube cambian su funcionamiento con frecuencia, y cuando eso pasa, versiones anteriores de yt-dlp dejan de poder descargar. Como el `.exe` incluye una versión fija de yt-dlp, **es probable que de vez en cuando necesite actualizarse**.

Si ves errores al descargar por URL:

- **Si usas el `.exe`**: revisa la sección [Releases](../../releases) y descarga la versión más reciente. Si no hay una nueva, abre un *Issue* avisando del problema.
- **Si ejecutas el script con Python**: actualiza yt-dlp con `pip install -U yt-dlp`.

El modo **archivo local** no depende de yt-dlp, así que no se ve afectado.

## 🔓 Desbloquear el archivo (importante)

Al descargar el `.exe` desde internet, Windows lo marca como "bloqueado" y puede impedir que se abra o hacer que falle al iniciar. Antes de ejecutarlo la primera vez:

1. Haz **clic derecho** sobre `RecortadorDeVideo.exe` y elige **Propiedades**.
2. En la pestaña **General**, al final, marca la casilla **Desbloquear** (en el apartado "Seguridad").
3. Pulsa **Aplicar** y luego **Aceptar**.

Si no ves la casilla "Desbloquear", el archivo no está bloqueado y puedes ejecutarlo directamente.

Si al abrirlo aparece el mensaje azul **"Windows protegió su PC"** (SmartScreen), pulsa **Más información** y luego **Ejecutar de todas formas**. Esto ocurre porque el programa no tiene firma digital, no porque tenga algún problema.

> Si lo descargaste dentro de un archivo `.zip`, desbloquea primero el `.zip` (mismo procedimiento) y después extráelo. Así los archivos extraídos no heredan el bloqueo.

## Aviso sobre antivirus

Algunos antivirus, incluido Windows Defender, pueden marcar como sospechosos los ejecutables creados con PyInstaller (falso positivo). El código fuente completo está en este repositorio, así que puedes revisarlo o generar el `.exe` tú mismo.

## Ejecutar desde el código fuente

Requisitos: Python 3.10 o superior.

```bash
pip install moviepy yt-dlp imageio-ffmpeg
python recortador_video_app.py
```

## Generar el ejecutable

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name RecortadorDeVideo --collect-all imageio_ffmpeg --collect-all moviepy --collect-all yt_dlp --copy-metadata imageio --copy-metadata imageio-ffmpeg --copy-metadata moviepy --copy-metadata yt-dlp --copy-metadata tqdm --copy-metadata proglog --copy-metadata numpy --copy-metadata pillow recortador_video_app.py
```

El resultado queda en la carpeta `dist`.

## Tecnologías

[Python](https://www.python.org/) · [tkinter](https://docs.python.org/3/library/tkinter.html) · [MoviePy](https://zulko.github.io/moviepy/) · [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [PyInstaller](https://pyinstaller.org/)

## Licencia

Agrega aquí la licencia que elijas (por ejemplo MIT).
