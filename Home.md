Al abrir el programa se van a encontrar tres opciones: la primera es el inicio de sesión, si son ustedes usuarios registrados, introduciendo su numero de matricula de la UPM podrán comenzar a jugar; a ambos se os dará la opción tanto de iniciar sesión como de registraros. Para poder uno registrarse debe introducir, segun el programa le va indicando, su nombre, apellidos y número de matrícula de la UPM. Una vez estén ya registrados, iniciando sesión podrán jugar todas la veces que quieran. Siempre tendrán la opción de salir del juego.

Una vez se han hecho los procedimientos para reconocer a los jugadores, dará comienzo el juego, para colocar la ficha deberán presionar el número correspondiente a la casilla deseada y pulsar enter. Cada vez que se acabe una partida, independientemente del resultado, presionando la tecla 'j' del teclado podrán volver a jugar sin tener que volver a los procedimientos iniciales.


![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/diagramadeflujo.png)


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

![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/1.PNG)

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

![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/2.PNG)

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

![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/3.PNG)

Por ultimo, si el jugador no desea ninguna de las anteriores opciones, se le ofrecerá la opción de salir del juego.

```
else if ( opcion == 'C' || opcion == 'c'){
			printf("°Nos vemos pronto!\n");
			return 0;
			}
```

Este proceso se repetirá para ambos jugadores.


Ahora empezamos con el juego.

La parte del juego que se encuentra dentro del main, utiliza las funciones que posteriormente serán explicadas.
La funcionalidad es para dar el nombre del jugador cuando gana o empata, pero esto se podría haber hecho dentro de otra función.
De esta manera podemos decir que el desarrollo del juego se mete dentro del do-while y en el se elige el orden en el que juegan y se muestra el resultado de la partida. 
También se da la opción de volver a jugar sin depender del resultado mediante un goto que te lleva al comienzo del juego. Así los jugadores podrán volver a jugar sin tener que volver a iniciar sesión.
Dentro de esas lineas se encuentra el desarrollo del juego.

```
jugardenuevo:
		
	e=0;
	primera(tab);



	do{
		system("cls");
		tablero(tab);
		if(e%2==0){
			jugador_a(tab);
		}
		else{
			jugador_b(tab);
		}
		g=ganadordeljuego(tab);
		
		if(g==0){
			printf("\n\nENHORABUENA %s... HAS GANADO!!\n\n",jugadores[jugador1].nombre);
			printf("øQuieren volver a jugar? Presionar 'J' para volver a jugar y cualquier otra tecla para salir\n");
			fflush(stdin);
			scanf("%c",&option);
			if(option=='J'||option=='j'){
				goto jugardenuevo;
			}
		}
		else if(g==1){
			printf("\n\nENHORABUENA %s... HAS GANADO!!\n\n",jugadores[jugador2].nombre);
			printf("øQuieren volver a jugar? Presionar 'J' para volver a jugar y cualquier otra tecla para salir\n");
			fflush(stdin);
			scanf("%c",&option);
			if(option=='J'||option=='j'){
				goto jugardenuevo;
			}
		}
		else if(g==2&&e>=8){
			printf("\n\nOH, NO... EMPATE!! ø%s, %s, quereis jugar de nuevo?\n\n",jugadores[jugador1].nombre,jugadores[jugador2].nombre);
			printf("øQuieren volver a jugar? Presionar 'J' para volver a jugar y cualquier otra tecla para salir\n");
			fflush(stdin);
			scanf("%c",&option);
			if(option=='J'||option=='j'){
				goto jugardenuevo;
			}
			else{
				break;
			}
		}
		e++;
	}while(e<=8&&g==2);

	
	system("pause");
	return 0;
```

![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/4.PNG)
![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/5.PNG)

Vamos a comenzar a explicar brevemente cada una de las funciones.
Comenzaremos con la `void primera` que abre el tablero y asigna un número del 1 al 9 a cada casilla de la matriz tab, para ello utilizamos 2 bucles.

```
void primera (char tab[3][3]){	
	int i,j;
	char aux;
	
	aux='1';
	
	for(i=0;i<3;i++){
		for(j=0;j<3;j++){
			tab[i][j]= aux++;
		}
	}
}
```

Las funciones `void jugador_a` y `void jugador_b`, sirven para colocar la ficha de cada jugador. Una vez que el jugador elija un número asignado a la casilla correspondiente, lo que hace este bucle es comprobar si esa casilla está ocupada.
Si está ocupada se le volverá a pedir que asigne otro número y si no, se colocara la ficha.

```
void jugador_a (char tab[3][3]){
	char ficha;
	int i,j,k;
	
	do{
		do{
			printf("Jugador 1, coloca tu ficha:\n");
			fflush(stdin);
			scanf("%c",&ficha);
		}while(ficha<'1'||ficha>'9');
		
		k=0;
		
		switch(ficha){
			case '1':{
				i=0;
				j=0;
				if(tab[i][j]=='X' ||tab[i][j]=='O'){
					k=1;
					printf("\nOCUPADO, PRUEBA EN OTRO LUGAR\n");
				}
				break;
			}
```

Esto continua hasta `case '9'`.

Utilizamos la función `void tablero` para construir el tablero donde se jugará.

```
void tablero (char tab[3][3]){
	int i,j;
	
	for(i=0;i<3;i++){
		for(j=0;j<3;j++){
			if (j<2){
				printf(" %c |",tab[i][j]);
			}
			else{
				printf(" %c ",tab[i][j]);
			}
		 }
		 if(i<2){
		 	printf("\n-----------\n");
		 }
	}
	printf("\n\n\n");
}
```

Por ultimo tenemos la función `int ganadordeljuego`. Esta función es un int ya que guarda un número dependiendo del resultado.
Lo que hace esta función es asignar el ganador del juego. Sabemos que en la diagonal '1' '5' '9', están todas las combinaciones que hay para ganar. Por lo tanto, a cada número de esa diagonal se le asignan todas las combinaciones posibles que hay para ganar. Una vez reconoce que se ha conseguido un tres en raya, comprueba si es del jugador 1 o del jugador 2. Dependiendo del resultado, guarda los números 0, 1 o 2. 

```
int ganadordeljuego (char tab[3][3]){
	if(tab[0][0]=='X'||tab[0][0]=='O'){
		if(tab[0][0]==tab[0][1]&&tab[0][0]==tab[0][2]){
			if(tab[0][0]=='X'){
				return 0;//gana 1
			}
			else if(tab[0][0]=='O'){
				return 1;//gana 2
			}	
		}
		if(tab[0][0]==tab[1][0]&&tab[0][0]==tab[2][0]){
			if(tab[0][0]=='X'){
				return 0;//gana 1
			}
			else if(tab[0][0]=='O'){
				return 1;
		}
	}
```
Esto servirá para la casilla 1, 5 y 9.

![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/6.PNG)
![](https://github.com/aigora/twQ103_1920-twq103-teamtresenraya/blob/master/trabajo/7.PNG)
