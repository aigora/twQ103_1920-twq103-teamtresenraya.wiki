Welcome to the twQ103_1920-twq103-teamtresenraya wiki!

"El objetivo de este trabajo es que dos jugadores se registren para poder jugar al tres en raya entre ellos. Si empatan el juego se repetirá hasta que uno gane."

Este fue nuestro objetivo antes de empezar a desarrollar el trabajo. 
Una vez desarrollado, hemos conseguido cumplir el objetivo y ademas conseguimos mas maneras de comenzar el juego (inicio de sesión). También hemos añadido que no fuera necesario empatar para continuar jugando, es decir, damos la opción de continuar jugando sea cual sea el resultado de la partida.


Para este trabajo, hemos utilizado:
-Funciones.
-Ficheros.
-Vectores de estructuras.
-Bucles (Do-While y For).
-Condicionales (If y Switch case).
-Y otras fucionalidades como el `goto`, `system("cls")` y `system("pause")`.

Ahora vamos a explicar la aplicación de cada una de ellas.
Dentro de todas las fuciones encontramos un `char tab[3][3]`, que es la matriz donde se escribirá el tablero.

```
void primera (char tab[3][3]); // Esta función establece el tablero vacío donde no hay ninguna ficha colocada.
void jugador_a (char tab[3][3]); // El jugador 1 coloca sus fichas en el tablero. Le corresponde la X. En caso de que esta posición esté ocupada, se le pedirá asignar otra casilla.
void jugador_b (char tab[3][3]); // El jugador 2 coloca sus fichas en el tablero. Le corresponde la O. En caso de que esta posición esté ocupada, se le pedirá asignar otra casilla.
void tablero (char tab[3][3]); // Muestra el tablero con las fichas asignadas.
int ganadordeljuego (char tab[3][3]); // Determina quien gana el juego. Es de tipo int ya que imprime un número dependiendo del resultado. Si gana el jugador 1 se le asigna 0, si gana el 2 se le asigna un 1 y en caso de empate se asignará un 2.
```
Creamos un vector de estructuras donde se va a guardar el nombre y apellidos del jugador y su matricula.
Esto sirve para el registro, inicio de sesión y para guardar los datos del fichero.
De esta manera llamaremos a los jugadores por su nombre para una mayor cercanía. 
```
struct jugadores {
	char nombre[50];
	char apellido[50];
	char apellido2[50];
	char matricula[10]; };
```

```

