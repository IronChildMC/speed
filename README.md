# DriveSim Web — modelos incluidos

## Instalación
1. Descomprime todo el ZIP en una carpeta.
2. Sube la carpeta completa a tu repositorio de GitHub Pages (no subas solo `index.html`).
3. En GitHub Pages, abre la web. Necesita conexión para cargar Three.js desde jsDelivr.

## Contenido
- `assets/car 1.glb`, `car 2.glb`, `car 3.glb`: modelos 3D asignados a los tres coches del selector.
- `assets/map 1.glb` y `map 2.glb`: se elige uno al azar cada vez que se carga la página.
- Los botones superiores para importar un coche o mapa propio siguen disponibles.

## Importante sobre la pista y el minimapa
Los GLB de los circuitos se cargan como escenario 3D. La conducción, las colisiones, las vueltas y la ruta dibujada en el minimapa siguen usando el circuito físico procedural que ya tenía esta versión. Los GLB no contienen una ruta central normalizada lista para el sistema de físicas; especialmente el segundo mapa necesita identificar y reconstruir su superficie de carretera antes de poder sincronizar correctamente coche, colisiones y minimapa. Por eso el nombre del mapa elegido aparece en el minimapa, pero la línea sigue siendo la ruta física actual y no debe confundirse con la ruta real de los dos modelos.


### Mapa 1 dividido en partes
El archivo `map 1.glb` se distribuye como `assets/map-1-part-01.bin` y `assets/map-1-part-02.bin` (ninguna parte supera 25 MB). La aplicación descarga ambas partes, las concatena en memoria y entrega el GLB reconstruido al cargador de Three.js. Mantén ambas partes en la carpeta `assets`; no las renombres.
