# Registros de corrección

> Cada registro se reproduce quitando temporalmente la línea que lo corrige. Después de reproducirlo, se vuelve a dejar el código como está y se repite la prueba.

## Corrección 1: las letras de la partida también se escribían en el campo del nombre

**Problema.** Durante la partida, al teclear una letra el juego la procesaba, pero la misma letra aparecía escrita en el campo *Nombre del jugador*.

**Pasos para reproducirlo.**
1. En `HangmanController.onTeclaEscrita()`, comentar `evento.consume();`; en `onNuevaPartida()`, comentar `txtNombre.setDisable(true);`.
2. Ejecutar, escribir «Sara» y pulsar **Enter** dentro del campo (Enter también inicia la partida).
3. Teclear «a» y «z».

**Causa.** El filtro de teclado de la escena procesaba la letra, pero no detenía el evento. El evento seguía su camino hasta el control con el foco —el `TextField`— y este también escribía la letra.

**Cambio.** El filtro consume el evento (`evento.consume()`) cuando hay una partida en curso; además, el campo del nombre se deshabilita durante la partida. Al terminar la partida, el campo se vuelve a habilitar.

**Resultado de la nueva prueba.** _(completar: qué se observó al repetir los pasos con el código corregido)_

**Enlace al cambio:** _(enlace al commit)_

## Corrección 2: la barra espaciadora reiniciaba la partida sin avisar

**Problema.** Con una partida a medias, al pulsar la barra espaciadora aparecía el mensaje de tecla inválida, pero un instante después las casillas quedaban vacías y los intentos volvían a 6 de 6: la partida se había reiniciado y se perdía el avance.

**Pasos para reproducirlo.**
1. En `HangmanController.onNuevaPartida()`, comentar la última línea: `panelPartida.requestFocus();`.
2. Ejecutar, escribir el nombre y pulsar **Nueva partida con el mouse**.
3. Teclear «a» (aparecen letras) y luego pulsar la barra espaciadora.

**Causa.** Después del clic, el foco se queda en el botón **Nueva partida**. El filtro del controlador consume el evento `KEY_TYPED` del espacio, pero un `Button` de JavaFX se activa con los eventos `KEY_PRESSED`/`KEY_RELEASED` de la barra espaciadora, que el filtro no toca. El botón se "pulsaba" solo y ejecutaba `onNuevaPartida()` otra vez.

**Cambio.** Al iniciar la partida se pasa el foco al panel de la palabra (`panelPartida.requestFocus()`; en el FXML el panel tiene `focusTraversable="true"`). Así ninguna tecla activa el botón por accidente; para reiniciar hay que pulsarlo de forma explícita.

**Resultado de la nueva prueba.** _(completar: qué se observó al repetir los pasos con el código corregido)_

**Enlace al cambio:** _(enlace al commit)_
