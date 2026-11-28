# Prominentia Solaris

Herramienta de escritorio para explorar imágenes del Sol, superponer una cuadrícula heliográfica y realizar mediciones visuales sobre el disco solar y sus prominencias.

<p align="center">
  <img src="logo.png" alt="Ejemplo de imagen solar anotada con cuadrícula y mediciones" width="360">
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
- Guarda y recupera la configuración, y ofrece interfaz en español e inglés.

## Primeros pasos

1. Abre una imagen desde **Archivo > Abrir imagen** o arrástrala desde el Explorador a la ventana.
2. Selecciona **Modo > Contorno solar** y marca varios puntos bien distribuidos sobre el borde del Sol. Se recomiendan entre 8 y 12 puntos.
3. Revisa **Ajustes > Parámetros solares**. Allí puedes ajustar la separación de la cuadrícula, el ángulo de posición **P**, la latitud **B0**, la escala en km/píxel y el radio solar.
4. Elige el tipo de medición desde **Modo** y marca los puntos solicitados en la imagen. Para terminar las mediciones de filamentos y áreas, pulsa **F**.
5. Guarda el resultado desde **Archivo > Exportar imagen anotada**.

La fecha inicial puede estimarse a partir de la fecha del archivo de imagen. Si no corresponde a la observación, selecciona la fecha correcta con el icono de calendario; los parámetros solares asociados se recalculan para esa fecha. Para mayor precisión, verifica **B0** y **P** con los datos del ephemeris de la observación.

## Iconos de la barra

Los iconos son accesos directos a estas acciones; al dejar el puntero sobre uno aparece su nombre. Las opciones también están disponibles en los menús.

| Grupo | Acciones |
|---|---|
| Archivo | Abrir imagen, exportar imagen anotada, guardar configuración y cargar configuración. |
| Mediciones | Marcar el contorno solar, medir sobre la esfera, medir prominencia radial o lineal, medir filamentos y medir áreas solares. |
| Vista | Mostrar u ocultar la cuadrícula heliográfica y activar o desactivar el coronógrafo. |
| Referencias | Colocar la Tierra o Júpiter, descargar regiones activas de NOAA/SWPC y activar el movimiento de sus etiquetas. |
| Parámetros | Ajustar parámetros solares, elegir la fecha y abrir los controles de rotación. |

La rueda del ratón acerca o aleja la vista alrededor del cursor. Mantén pulsado el botón derecho y arrastra para desplazarla. Los controles de rotación también están disponibles con **Alt+M**.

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

## Imágenes en GitHub

El ejemplo de arriba se carga desde `logo.png`, que está en la raíz del repositorio. Para añadir capturas propias, crea una carpeta como `docs/images/`, incorpora allí los archivos de imagen y enlázalos desde este README con una ruta relativa:

```markdown
![Ventana principal de Prominentia Solaris](docs/images/ventana-principal.png)
```

Para mostrar una imagen con un ancho limitado, como el ejemplo de este README, GitHub también permite HTML:

```html
<img src="docs/images/ventana-principal.png" alt="Ventana principal" width="700">
```

Las imágenes deben formar parte del repositorio para que aparezcan en GitHub. Usa texto alternativo descriptivo y evita rutas locales de tu computadora.

## Manual

Consulta el [manual de usuario](auxiliares/MANUAL_USUARIO.md) para ver instrucciones detalladas y sugerencias de uso.
