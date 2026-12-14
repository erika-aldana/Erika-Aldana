# Snake - Laboratorio 4

## 1. Especificación

El programa será una versión sencilla del videojuego clásico Snake, que se ejecutará directamente en el navegador mediante un archivo `index.html`, sin necesidad de instalar programas ni utilizar un servidor.

El objetivo del juego es controlar una serpiente que se desplaza por una cuadrícula y debe comer manzanas para aumentar su longitud y acumular puntos. El jugador utilizará las flechas del teclado para cambiar la dirección de movimiento. Cada manzana consumida sumará un punto y hará crecer la serpiente. La partida terminará cuando la serpiente choque contra los límites del tablero o contra su propio cuerpo.

La interfaz tendrá una estética retro, con un fondo oscuro, una serpiente verde y manzanas rojas. Se mostrará el puntaje actual y habrá controles para comenzar, pausar, reanudar y reiniciar la partida. Al finalizar, aparecerá un mensaje indicando que el juego terminó y se ofrecerá la posibilidad de volver a jugar.

El programa estará organizado en módulos separados: `game.js`, encargado de la lógica y las reglas del juego, y `ui.js`, encargado de la interfaz y de la interacción con el usuario. También tendrá un archivo `index.html` para mostrar el juego y un archivo `game.test.js` con pruebas automatizadas.

No deberá utilizar servidores, bases de datos, bibliotecas externas ni instalaciones adicionales. Tampoco incluirá sonidos, niveles de dificultad, rankings, récords ni funcionalidades que no sean necesarias para el funcionamiento básico.

Para verificar su funcionamiento, se deberán ejecutar pruebas con `node --test`. Estas deberán comprobar el movimiento de la serpiente, el consumo de manzanas, el crecimiento y aumento del puntaje, las colisiones con las paredes y el propio cuerpo, y el reinicio de la partida. Además, se deberá comprobar que el juego pueda abrirse directamente desde `index.html` y que los controles respondan correctamente.

## 2. Prompt original

Actuá como un agente de programación. Tu tarea es construir un videojuego clásico Snake a partir de la siguiente especificación.

**Ubicación:** todos los archivos deben estar dentro de `erika/snake/`. No modifiques ningún archivo fuera de esa carpeta.

**Requisitos del programa:**

- Crear un videojuego Snake funcional.
- El jugador controla la serpiente con las flechas del teclado.
- La serpiente debe comer manzanas para crecer y sumar puntos.
- Cada manzana consumida suma un punto.
- La partida termina si la serpiente choca contra una pared o contra su propio cuerpo.
- Incluir botones para comenzar, pausar, reanudar y reiniciar.
- Mostrar el puntaje y un mensaje al finalizar la partida.
- Permitir jugar nuevamente después de perder.

**Interfaz:**

- Diseño retro y minimalista.
- Fondo oscuro.
- Serpiente verde y manzanas rojas.
- Cuadrícula visible.
- Puntaje claramente visible.
- Interfaz sencilla, sin elementos decorativos innecesarios.

**Arquitectura y archivos:**

Crear y completar los siguientes archivos:

- `index.html`: estructura y visualización del juego.
- `game.js`: lógica y reglas del juego, separadas de la interfaz.
- `ui.js`: interacción con el usuario y actualización visual.
- `game.test.js`: pruebas automatizadas.
- `README.md`: documentación en español.

La lógica del juego debe poder probarse independientemente de la interfaz. Exponer una función `getState()` que devuelva el estado actual del juego como un objeto, para facilitar las pruebas y futuras modificaciones.

El código debe ser pequeño, modular y fácil de entender. Utilizar JavaScript sin bibliotecas externas. El juego debe funcionar abriendo `index.html` directamente con doble clic, sin servidor ni instalación adicional.

Para garantizar la compatibilidad con `file://`, utilizar scripts clásicos del navegador y evitar dependencias de módulos ES que requieran un servidor. La lógica debe poder importarse desde Node.js para ejecutar las pruebas.

**Restricciones:**

- No agregar sonidos.
- No agregar niveles de dificultad.
- No agregar rankings ni récords.
- No utilizar bases de datos.
- No utilizar frameworks ni bibliotecas externas.
- No modificar archivos fuera de `erika/snake/`.

**Pruebas:**

Implementar pruebas utilizando el módulo nativo `node:test`. Comprobar como mínimo:

1. El movimiento de la serpiente.
2. El consumo de una manzana.
3. El crecimiento de la serpiente.
4. El aumento del puntaje.
5. La colisión contra las paredes.
6. La colisión contra el propio cuerpo.
7. El reinicio de la partida.
8. El comportamiento de pausa y reanudación.

**Documentación:**

Escribir el README en español. Explicar cómo abrir el juego, cuáles son los controles, cómo ejecutar las pruebas y cómo está organizado el código.

**Instrucciones de trabajo:**

Primero inspeccioná los archivos existentes. Después implementá el programa completo, ejecutá las pruebas y corregí cualquier error que encuentres.

No afirmes que algo funciona si no lo verificaste.

Al terminar, informá qué archivos creaste o modificaste, qué pruebas ejecutaste y si todas pasaron.

**Cláusula de cierre obligatoria:** ejecutá `node --test` desde la carpeta `erika/snake/` y mostrá la salida cruda completa de la terminal. No resumas ni inventes los resultados. Si alguna prueba falla, corregí el problema y volvé a ejecutar los tests antes de terminar.

## 3. Ejecución y verificación

Pendiente de ejecutar el agente y probar el videojuego.

## 4. Nota de reflexión

Pendiente de completar después de la ejecución del agente.

## 5. Resultados de los tests

Pendiente de incorporar la salida original de `node --test`.
