# Christopher State RP

Juego 3D de roleplay para navegador con controles adaptados a iPhone, ciudad explorable, vehículos, NPCs, minimapa, chat, trabajos y actividades en edificios.

## Controles

- **Móvil:** usa la cruceta para moverte, arrastra sobre el mundo para girar la cámara y toca los botones de acción para interactuar, usar el teléfono y conducir.
- **Teclado:** WASD o flechas para moverte, **E** para interactuar, **F** para entrar o salir de un vehículo y **P** para abrir el teléfono.
- **Conducir:** usa los botones de acelerar y frenar; gira con izquierda y derecha.

El juego se puede abrir desde `index.html` o desplegar con GitHub Pages. Three.js se carga desde `vendor/three.min.js`. El multijugador y el chat usan Gun.js y relays públicos, por lo que dependen de la conexión y disponibilidad de esos servicios.

La administración está desactivada en la versión estática: una contraseña incluida en el HTML sería visible para todos. Para proteger permisos y acciones globales se necesita un backend autenticado.
