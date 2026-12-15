# Guion del video de sustentación

Duración sugerida: 10–12 minutos. Pantalla grabada con cámara encendida. **J** = Juan, **A** = Alejandra.

Antes de grabar:
- Dejar en `historial.txt` al menos **una partida anterior** (se pide mostrar el nuevo registro junto a uno anterior).
- Poner temporalmente en `palabras.txt` una palabra con letras repetidas (por ejemplo `palabra`) para que la demostración sea predecible. Restaurar el archivo al final.
- Tener abiertos IntelliJ, `historial.txt` y el diagrama UML en GitHub.

---

## 1. Presentación (J, 30 s)
"Somos Juan Ángel Mavesoy y Alejandra Villota. Este es el mini proyecto 2, Hangman, hecho en JavaFX con arquitectura MVC."

## 2. Demostración: iniciar y jugar (A, 2 min)
1. Escribir «Sara» y pulsar **Nueva partida** → "aparecen 7 casillas, una por letra, y 6 intentos".
2. Teclear **a** sin hacer clic en ningún campo → "se revelan las tres A; los intentos no cambian".
3. Teclear **z** → "no está: baja a 5 de 6".
4. Teclear **z** otra vez → "ya la probé: avisa y sigue en 5".
5. Teclear **7** → "dato inválido: avisa en rojo y no descuenta".

## 3. Demostración: finalizar y verificar el guardado (J, 2 min)
1. Completar la palabra (p, l, b, r) → **Victoria** y palabra revelada.
2. Teclear otra letra → "ya no se procesa nada".
3. **Ver historial** → señalar la partida nueva y la anterior.
4. Abrir `historial.txt` en IntelliJ → "la línea nueva quedó al final y la anterior se conservó".
5. Cerrar y volver a pulsar **Ver historial** → "la partida aparece una sola vez".

## 4. Organización y MVC (A, 1,5 min)
- Mostrar el diagrama UML final (`docs/uml_clases.md`) y la alternativa que se consideró al inicio.
- "El **modelo** no importa nada de JavaFX: `Partida` tiene las reglas y las clases `Archivo*` manejan los archivos. La **vista** es el FXML. El **controlador** recibe los eventos, le pregunta al modelo y actualiza las Labels."
- Explicar cómo se repartió el trabajo (ver informe).

## 5. Recorrido de una tecla, de punta a punta (J, 2 min)
Con la tecla **a** como ejemplo, mostrando cada método en IntelliJ:

1. `HangmanApplication.start()` llama a `controlador.configurarTeclado(scene)`.
2. `configurarTeclado()` registra `scene.addEventFilter(KeyEvent.KEY_TYPED, this::onTeclaEscrita)`: el filtro de la escena recibe la tecla antes que cualquier control.
3. `HangmanController.onTeclaEscrita(evento)`: si no hay partida o ya terminó, no hace nada; si no, consume el evento y toma `evento.getCharacter()` → `"a"`.
4. `Partida.procesarLetra("a")`: valida que sea letra, revisa si ya estaba en `letrasProbadas`, la agrega, recorre la palabra y marca `descubiertas[i] = true` donde coincide. Devuelve `ResultadoJugada.ACIERTO` y deja `apariciones = 3`.
5. De vuelta en el controlador, el `switch` arma «La letra A aparece 3 veces.» con `mostrarMensaje()`.
6. `actualizarVista()` recorre las casillas y hace `casilla.setText(partida.getLetraCasilla(i))`, actualiza «Intentos restantes» y «Letras probadas». **Ese `setText` es el cambio visible en pantalla.**

## 6. Representación de los datos y archivos (A, 2 min)
- **Palabra:** `String palabraSecreta` + `boolean[] descubiertas` (una posición por letra).
- **Letras probadas:** `Set<Character>` (`LinkedHashSet`), que no admite repetidos y conserva el orden.
- **Intentos:** `int errores`; los restantes son `6 - errores`.
- **Dónde se lee `palabras.txt`:** `ArchivoPalabras.leerPalabras()`, llamado desde `onNuevaPartida()` en cada partida nueva. Si falta, está vacío o no se puede leer, lanza `ArchivoException` y el controlador muestra el mensaje sin bloquear el botón.
- **Por qué el resultado se guarda una sola vez:** el guardado está en `terminarPartida()`, que solo se llama en la jugada que cambia el estado a VICTORIA o DERROTA. Después, `onTeclaEscrita()` sale al inicio porque `partida.estaTerminada()` es verdadero, y `procesarLetra()` devolvería `PARTIDA_TERMINADA`. Además, la bandera `resultadoGuardado` impide un segundo guardado.
- **Cómo se conservan las líneas anteriores:** `ArchivoHistorial.agregarRegistro()` usa `Files.writeString(..., CREATE, APPEND)`: crea el archivo la primera vez y después siempre escribe al final, sin reescribir lo anterior.

## 7. Aportes individuales (1 min cada uno)
- **J:** mostrar `Partida.procesarLetra()` y `PartidaTest`; explicar la decisión de que el modelo devuelva un `ResultadoJugada` y lo aprendido.
- **A:** mostrar `ArchivoHistorial.agregarRegistro()` y `HangmanController.onTeclaEscrita()`; explicar el filtro de teclado, la corrección del espacio y lo aprendido.

## 8. Cierre (J, 15 s)
"El código mostrado corresponde al commit ______ del repositorio."
