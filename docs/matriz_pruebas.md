# Matriz de pruebas

Hay dos grupos de pruebas:

- **Modelo:** pruebas automáticas con JUnit (`./mvnw test`), con palabras y archivos controlados en carpetas temporales. No necesitan abrir la ventana.
- **Interfaz:** se juegan desde la ventana siguiendo los escenarios del enunciado. La columna *Evidencia* enlaza la captura o el minuto del video.

> Para las pruebas de interfaz con una sola palabra, se reemplaza temporalmente el contenido de `palabras.txt` por esa palabra y se restaura al terminar.

## Pruebas del modelo (JUnit)

| # | Condiciones iniciales | Acción | Resultado esperado | Resultado observado | Evidencia |
|---|---|---|---|---|---|
| M1 | Partida nueva con «palabra» | Revisar casillas e intentos | 7 casillas vacías, 6 intentos, estado EN_CURSO | 7 casillas vacías, 6 intentos, EN_CURSO | `PartidaTest.nuevaPartidaEmpiezaConCasillasVaciasYSeisIntentos` |
| M2 | Partida con «palabra» | Probar «a» | «_ a _ a _ _ a», aparece 3 veces, intentos sin cambio | «_ a _ a _ _ a», 3 apariciones, 6 intentos | `letraRepetidaEnLaPalabraSeRevelaEnTodasSusPosiciones` |
| M3 | Partida con «palabra» | Probar «A» y luego «a» | La mayúscula cuenta como la misma letra; la segunda es repetida | ACIERTO y luego REPETIDA | `mayusculaCuentaComoLaMismaLetra` |
| M4 | Partida con «palabra», 6 intentos | Probar «z» por primera vez | FALLO; intentos 6 → 5 | FALLO; 5 intentos | `letraIncorrectaPorPrimeraVezDescuentaUnIntento` |
| M5 | «z» ya probada, 5 intentos | Probar «z» otra vez; probar «p» dos veces | REPETIDA; intentos siguen en 5 | REPETIDA; 5 intentos | `letraYaProbadaNoDescuentaIntentos` |
| M6 | Partida con «palabra», 6 intentos | Enviar «5», «#», espacio, «á», Enter, Retroceso, vacío, «ab» | INVALIDA en todos; intentos siguen en 6; ninguna letra registrada | INVALIDA en los 8; 6 intentos; 0 letras probadas | `datoInvalidoNoDescuentaIntentos` |
| M7 | Partida con «palabra» | x, p, a, l, b, r | VICTORIA con 1 error | VICTORIA, 1 error | `victoriaAlRevelarTodaLaPalabra` |
| M8 | Partida con «palabra» | Seis letras que no están (q, w, e, t, y, u) | Tras 5 errores sigue en curso; al sexto, DERROTA, 0 intentos y casillas con la palabra | En curso con 1 intento; luego DERROTA, 0 intentos, casillas P…R | `derrotaAlSextoErrorYSeRevelaLaPalabra` |
| M9 | Partida ganada con «sol» | Probar «z» | PARTIDA_TERMINADA; estado, errores y letras sin cambio | PARTIDA_TERMINADA; VICTORIA, 0 errores, 3 letras | `despuesDelResultadoNoSeProcesanMasJugadas` |
| M10 | — | Validar «», «   », null, «Sara,Lopez», «Sara», «Juan Angel» | Los cuatro primeros con error; los dos últimos válidos | Igual al esperado | `validacionDelNombre` |
| M11 | `palabras.txt` con «palabra», línea vacía, «  banana  », «sol» | Leer palabras | [palabra, banana, sol] | [palabra, banana, sol] | `ArchivosTest.leePalabrasIgnorandoLineasEnBlanco` |
| M12 | `palabras.txt` con una sola palabra | Elegir al azar 20 veces | Siempre «palabra» | Siempre «palabra» | `archivoDeUnaSolaPalabraSiempreEligeEsaPalabra` |
| M13 | `palabras.txt` no existe | Leer | Error «No se encontró…» | Error «No se encontró palabras…» | `palabrasAusenteDaError` |
| M14 | `palabras.txt` solo con líneas en blanco | Leer | Error «… está vacío» | Error «está vacío» | `palabrasVacioDaError` |
| M15 | `palabras.txt` es una carpeta (no se puede leer) | Leer | Error «No se pudo leer…» | Error «No se pudo leer» | `palabrasIlegibleDaError` |
| M16 | `historial.txt` no existe | Guardar dos partidas y leer | Se crea; 2 líneas en orden; la primera se conserva | «Sara,palabra,Victoria,2» y «Juan,banana,Derrota,6» | `historialAgregaUnaLineaPorPartidaYConservaLasAnteriores` |
| M17 | Partida «sol» ganada con 1 error | Armar la línea del historial | «Sara,sol,Victoria,1» | «Sara,sol,Victoria,1» | `registroSeArmaDesdeUnaPartidaTerminada` |
| M18 | `historial.txt` con una línea válida y dos dañadas | Leer | Solo 1 registro | 1 registro | `lineasMalFormadasSeOmitenAlLeer` |
| M19 | `historial.txt` es una carpeta (no se puede escribir) | Guardar | Error «No se pudo guardar…» | Error «No se pudo guardar» | `falloAlGuardarHistorialDaError` |

Resultado de la ejecución: **20 de 20 pruebas pasan.** _(pegar captura de la ejecución de `mvnw test` en IntelliJ)_

## Pruebas de la interfaz

Fecha: ________ · Equipo donde se probó: ________

| # | Condiciones iniciales | Acción | Resultado esperado | Resultado observado | Evidencia |
|---|---|---|---|---|---|
| I1 | `palabras.txt` solo con «palabra» | Nombre «Sara», Nueva partida | 7 casillas vacías, «Intentos restantes: 6 de 6», «Pulsa una letra en el teclado» | | |
| I2 | Igual que I1 | Teclear «a» (sin escribir en ningún campo) | Casillas `_ A _ A _ _ A`; «La letra A aparece 3 veces.»; intentos 6 de 6 | | |
| I3 | Partida en curso, 6 intentos | Teclear «z» | «La letra Z no está…»; intentos 6 → 5; «Letras probadas: A Z» | | |
| I4 | «z» ya probada, 5 intentos | Teclear «z» otra vez | «Ya probaste la letra Z…»; intentos siguen en 5 | | |
| I5 | Partida en curso, 5 intentos | Teclear «7», «#» y Enter | Mensaje de dato inválido en rojo; intentos siguen en 5 | | |
| I6 | Partida en curso | Completar la palabra | «Victoria»; palabra revelada; «Resultado guardado…» | | |
| I7 | Partida ganada | Teclear otra letra | Nada cambia en pantalla | | |
| I8 | I7 terminada | Ver historial | Aparece la partida una sola vez | | |
| I9 | Partida nueva | Seis letras incorrectas | «Derrota»; palabra revelada (letras no adivinadas en rojo); 0 de 6 | | |
| I10 | Partida perdida | Teclear otra letra y volver a Ver historial | No cambia la partida ni aparece otro registro | | |
| I11 | Dos partidas terminadas | Ver historial y abrir `historial.txt` | Una línea por partida; se conservó la primera | | |
| I12 | Borrar `historial.txt` | Ver historial | «Todavía no hay partidas guardadas.» | | |
| I13 | — | Nueva partida con nombre vacío | «Escribe el nombre del jugador…»; no inicia | | |
| I14 | — | Nueva partida con «Sara,Lopez» | «El nombre no puede contener comas.»; no inicia | | |
| I15 | Renombrar `palabras.txt` | Nueva partida | «No se encontró palabras.txt…»; Nueva partida sigue disponible | | |
| I16 | Restaurar el archivo después de I15 | Nueva partida | La partida inicia sin cerrar el juego | | |
| I17 | `palabras.txt` vacío | Nueva partida | «palabras.txt está vacío…» | | |
| I18 | `palabras.txt` inaccesible (en Windows: crear una carpeta llamada `palabras.txt`; en macOS/Linux: `chmod 000 palabras.txt`) | Nueva partida | «No se pudo leer palabras.txt…» | | |
| I19 | `historial.txt` reemplazado por una carpeta con ese nombre | Terminar una partida | Mensaje de error de guardado; «Victoria»/«Derrota» y la palabra siguen visibles | | |
