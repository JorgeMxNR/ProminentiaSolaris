# Prominentia Solaris

Herramienta de escritorio para explorar imágenes del Sol, superponer una cuadrícula heliográfica y realizar mediciones visuales sobre el disco solar y sus prominencias.

<p align="center">
  <img src="img/main_window.jpg" alt="Ejemplo de imagen solar anotada con cuadrícula y mediciones">
</p>

## Funciones

- Abre imágenes solares PNG, JPG/JPEG y TIFF, en escala de grises o color.
- Ajusta el contorno del disco a partir de puntos que marcas sobre el limbo.
- Dibuja una cuadrícula heliográfica configurable.
- Calcula distancias sobre la superficie esférica del Sol y las muestra en grados heliográficos y kilómetros.
- Mide prominencias radiales desde el limbo y distancias lineales entre dos puntos.
- Calcula la longitud de filamentos siguiendo una curva sobre la superficie solar.
- Delimita áreas dentro del disco y presenta el resultado en millonésimas de hemisferio (MH), con corrección de perspectiva.
- Descarga y representa regiones activas del Solar Region Summary de NOAA/SWPC; permite mover sus etiquetas.
- Añade referencias visuales de la Tierra y Júpiter.
- Permite activar un coronógrafo, girar la imagen y la cuadrícula por separado, y cambiar la fecha solar usada para los parámetros de referencia.
- Exporta una imagen PNG anotada a la resolución original, con las mediciones, la cuadrícula y las referencias visibles.
- Descarga imágenes solares SUVI (Solar Ultraviolet Imager) por banda y genera videos MP4 con FFmpeg; cada banda conserva sus imágenes y su video en una carpeta independiente.
- Puede generar el video directamente a partir de imágenes descargadas previamente, muestra el avance y abre la carpeta de salida al terminar.
- Guarda y recupera la configuración, incluida la ruta predeterminada de salida de películas, y ofrece interfaz en español e inglés.

## Primeros pasos

1. Abre una imagen desde **Archivo > Abrir imagen** o arrástrala desde el Explorador a la ventana.
2. Selecciona **Modo > Contorno solar** y marca varios puntos bien distribuidos sobre el borde del Sol. Se recomiendan entre 8 y 12 puntos.
3. Revisa **Ajustes > Parámetros solares**. Allí puedes ajustar la separación de la cuadrícula, el ángulo de posición **P**, la latitud **B0**, la escala en km/píxel y el radio solar.
4. Elige el tipo de medición desde **Modo** y marca los puntos solicitados en la imagen. Para terminar las mediciones de filamentos y áreas, pulsa **F**.
5. Guarda el resultado desde **Archivo > Exportar imagen anotada**.
6. Para crear una animación solar por banda, abre la ventana **Animación solar por banda** desde su icono de la barra y sigue los pasos de [Animaciones solares por banda](#animaciones-solares-por-banda).

La fecha inicial puede estimarse a partir de la fecha del archivo de imagen. Si no corresponde a la observación, selecciona la fecha correcta con el icono de calendario; los parámetros solares asociados se recalculan para esa fecha. Para mayor precisión, verifica **B0** y **P** con los datos del ephemeris de la observación.

## Iconos de la barra

Los iconos son accesos directos a estas acciones; al dejar el puntero sobre uno aparece su nombre. Las opciones también están disponibles en los menús.
<p align="center">
  <img src="img/icons.jpg" alt="Barra de iconos">
</p>
| Acciones | Archivo | Abrir imagen, exportar imagen anotada, guardar configuración y cargar configuración. |

| Mediciones | Marcar el contorno solar, medir sobre la esfera, medir prominencia radial o lineal, medir filamentos y medir áreas solares. |

| Vista | Mostrar u ocultar la cuadrícula heliográfica y activar o desactivar el coronógrafo. |

| Referencias | Colocar la Tierra o Júpiter, descargar regiones activas de NOAA/SWPC y activar el movimiento de sus etiquetas. |

| Parámetros | Ajustar parámetros solares, elegir la fecha y abrir los controles de rotación. |

| Animación | Abrir el lienzo para seleccionar una banda SUVI, elegir la carpeta de salida, descargar imágenes y crear el video MP4. |

La rueda del ratón acerca o aleja la vista alrededor del cursor. Mantén pulsado el botón derecho y arrastra para desplazarla. Los controles de rotación también están disponibles con **Alt+M**.

## Animaciones solares por banda
<p align="center">
  <img src="img/animacion_solar.jpg" alt="animacion solar">
</p>
La ventana **Animación solar por banda** proporciona un lienzo independiente para descargar secuencias de imágenes solares SUVI(Solar Ultraviolet Imager) y convertirlas en video. Las bandas disponibles son **Fe093, Fe131, Fe171, Fe195, Fe284 y He303**. La descarga consulta el servicio de imágenes SUVI de SSEC/Wisconsin para GOES-19 y requiere conexión a Internet.

### Elegir la carpeta de salida

El campo **Carpeta base** define dónde se guardarán tanto las imágenes como los videos. El botón `...` permite elegir una carpeta existente. La ruta predeterminada se lee de `solar.ini`, en la clave `[solar] movieOutputPath`; si no hay una ruta configurada, se usa el Escritorio. Cada cambio en el campo actualiza esa clave inmediatamente, por lo que la ruta se conserva para la siguiente sesión.

### Descargar imágenes

1. Selecciona una banda SUVI.
2. Confirma que **Carpeta base** apunte a un directorio existente.
3. Pulsa **Descargar imágenes**.

La aplicación crea una estructura separada por banda:

```text
<Carpeta base>/Fe171/img/Fe171_frame_00001.jpg
<Carpeta base>/Fe171/img/Fe171_frame_00002.jpg
<Carpeta base>/Fe171/img/Fe171_frame_00003.jpg
<Carpeta base>/Fe171/img/Fe171_frame_00004.jpg
<Carpeta base>/Fe171/img/Fe171_frame_00005.jpg
...
```

Las imágenes que ya existen y tienen contenido se reutilizan en lugar de volver a descargarse. Al terminar, el estado informa cuántas imágenes se descargaron, cuántas se reutilizaron y cuántas fallaron; durante el proceso se muestra el avance de los fotogramas.

### Crear el video

El botón **Crear video** se habilita cuando hay imágenes válidas para la banda seleccionada. Por tanto, **no es necesario volver a descargarlas**: abre la ventana, selecciona la banda y la carpeta base donde ya están guardadas, y pulsa el botón.

FFmpeg lee los fotogramas numerados desde `img` y genera un MP4 en la carpeta de esa banda:

```text
<Carpeta base>/Fe171/Fe171_animation.mp4
```

El video se codifica con H.264 (`libx264`), 30 fotogramas por segundo, calidad CRF 23 y formato de píxel `yuv420p`, compatible con reproductores comunes. La secuencia de fotogramas se invierte durante el procesamiento (`reverse`), como en el flujo de generación original. Mientras FFmpeg trabaja, la barra y el texto muestran el porcentaje; al finalizar correctamente, la aplicación abre en el Explorador la carpeta de la banda y muestra la ruta del video.

La casilla **Borrar imágenes de esta banda después del video** es opcional. Si se marca, los archivos de imagen de esa banda se eliminan solo después de que FFmpeg termine correctamente; el MP4 se conserva. Déjala desmarcada si quieres reutilizar los fotogramas para generar el video otra vez.

`ffmpeg.exe` debe estar en la misma carpeta que el ejecutable de Prominentia Solaris. Si falta, la aplicación muestra un error y no inicia la conversión.

## Mediciones

| Tipo | Cómo marcarla | Resultado |
|---|---|---|
| Interior del disco | Dos puntos sobre el disco | Distancia de círculo máximo sobre la esfera solar, en grados heliográficos y kilómetros. |
| Prominencia radial | Un punto en el extremo exterior | Distancia desde el limbo en dirección perpendicular a este. |
| Prominencia lineal | Dos puntos | Distancia recta entre los puntos, convertida a kilómetros. |
| Filamento | Dos extremos y puntos intermedios para ajustar la curva; pulsa **F** para finalizar | Longitud sobre la superficie solar, en kilómetros. |
| Área solar | Al menos tres puntos que delimiten el perímetro dentro del disco; pulsa **F** para finalizar | Área corregida por perspectiva, expresada en MH. |

Cada par de puntos de una medición interior crea una nueva medida. Las mediciones permanecen visibles hasta que las borres desde **Modo > Borrar mediciones**.

## Regiones activas y referencias

Desde **Referencias**, coloca la Tierra o Júpiter haciendo clic en la posición deseada de la imagen. Puedes mostrar sus etiquetas o quitar las referencias sin borrar las mediciones.

La opción de regiones activas consulta el Solar Region Summary de NOAA/SWPC. Se necesita conexión a Internet para descargar los datos. Las etiquetas se pueden arrastrar para separarlas de las regiones; su posición sobre el disco depende de la fecha y de los parámetros solares configurados.
