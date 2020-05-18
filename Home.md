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

Creamos un fichero con nuestros datos guardados que serán utilizados para iniciar sesión. El fichero está estructurado de tal manera que cada usuario está en una linea apareciendo el nombre, primer apellido, segundo apellido y el numero de matrícula separados por un espacios.

Abrimos el fichero en modo lectura, que será utilizado posteriormente.
`pfichero = fopen("UsuariosTresEnRaya.txt","r");`

Pasamos los datos del fichero al vector de estructuras.
```
while(fscanf(pfichero, "%s %s %s %d", jugadores[contador].nombre, jugadores[contador].apellido, jugadores[contador].apellido2, &jugadores[contador].matricula) != EOF){
      	//printf("%s %s %s %d\n", jugadores[contador].nombre, jugadores[contador].apellido, jugadores[contador].apellido2, jugadores[contador].matricula);
      	contador++;
      	njugadores++;
	  }
```

Cuando damos la opción de iniciar sesión, pedimos el número de matricula y mediante un strcmp, el programa busca si este número coincide con alguno guardado en el vector de estructuras. Si es así, se iniciaría sesión para ese jugador.

```
if( opcion == 'A'|| opcion == 'a') {
    		printf("Bienvenido de nuevo, identifiquese para iniciar sesion Jugador 1\n");
    		printf("Introduzca su numero de matricula\n");
    		fflush(stdin);
    		scanf("%d", &buscamatricula);
    	
    		for(i=1; i<=njugadores; i++){
    			if(strcmp(jugadores[i].matricula, buscamatricula) == 0){
    				printf("Bienvenido %s %s %s.\nUsted es el Jugador 1\n", jugadores[i].nombre, jugadores[i].apellido, jugadores[i].apellido2);
    				jugador1=i;
    				break;
				}
			}
		}
```

Para registrarse abrimos el fichero en modo 'a' lo que nos permitirá añadir los datos del jugador al fichero ya creado.
Una vez registrado, la próxima vez que juegue podrá iniciar sesión con su número de matrícula.

```
else if( opcion == 'B' || opcion == 'b'){
			pfichero=fopen("UsuariosTresEnRaya.txt", "a");
			printf("Bienvenido al tres en raya, para poder jugar registrate\nSeras el jugador 1\n");
			printf("Introduzca su nombre\n");
			fflush(stdin);
			scanf("%s", &jugadores[njugadores+1].nombre);
			fprintf(pfichero, "\n%s ", jugadores[njugadores+1].nombre);
			printf("Introduzca su primer apellido\n");
			fflush(stdin);
			scanf("%s", &jugadores[njugadores+1].apellido);
			fprintf(pfichero, "%s ", jugadores[njugadores+1].apellido);
			printf("Introduzca su segundo apellido\n");
			fflush(stdin);
			scanf("%s", &jugadores[njugadores+1].apellido2);
			fprintf(pfichero, "%s ", jugadores[njugadores+1].apellido2);
			printf("Introduzca su numero de matricula\n");
			fflush(stdin);
			scanf("%s", &jugadores[njugadores+1].matricula);
			fprintf(pfichero, "%s", jugadores[njugadores+1].matricula);
			njugadores=njugadores+1;
			jugador1=njugadores;
			printf("øPreparado para jugar? Buena suerte %s %s %s\n",jugadores[jugador1].nombre, jugadores[jugador1].apellido, jugadores[jugador1].apellido2);
		}
```

Por ultimo, si el jugador no desea ninguna de las anteriores opciones, se le ofrecerá la opción de salir del juego.

```
else if ( opcion == 'C' || opcion == 'c'){
			printf("°Nos vemos pronto!\n");
			return 0;
			}
```

Este proceso será repetido para ambos jugadores.