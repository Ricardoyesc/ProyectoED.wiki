# Reglas de juego 
El juego consiste en un tablaero con rejillas donde caen las fichas de cada jugador, distinguidas por su color (Amarrillo y Rojo).<br/>
Cada jugador en su turno deja caer una de sus fichas en la columna donde quiera tirar, por lo que solo elige la columna donde tirar no la fila, el primer jugador que consigue alinear 4 fichas de su color, horizontalmente, verticalmente o en diagonal gana la partida.<br/>
Si la rejilla se llena completamente sin que ningún jugador logre alinear 4 fichas de su color, la partida es declarada empate.<br/>
![Teblero conecta 4](https://upload.wikimedia.org/wikipedia/commons/e/e9/Connect4.PNG)

# Desarrollo de una IA que logre jugar conecta 4

## IA Random.
Como primer aproximación 

## Usando teoria de juegos.
Pueden existir 21^10 tableros distintos.

## Sistema de puntajes.

## Predicción de movimientos

## Algoritmo Max-Min

## Aproximación con distintas estructuras
### Lista
Si intentáramos hacer estas búsquedas utilizando cualquier tipo de lista, yo lo implementaría de la siguiente manera:
a partir del primer tiro del usuario generaría una lista con los siguientes 7 posibles tiros que puede hacer la "maquina", evaluaría uno por uno para revisar cual puede ser una jugada ganadora, o en su defecto, cual jugada podría evitar que perdiera.
Sin embargo, estoy seguro de que se podría implementar de otra manera, pero me parece que esta seria la más fácil.
Por otra lado, no seria muy "inteligente" el algoritmo, ya que no sería capaz de prever los movimientos del usuario, por lo tanto la mayoría de tiros serian solo para evitar perder.
### Pila
### Cola
En este caso con una cola utilizaría una cola de prioridad, en donde definiría tres prioridades, la más importante serian las jugadas que hacen que la "maquina" gane , en segunda prioridad pondría las jugadas que evitan que pierda, y por ultimo las jugadas que no hacen que ganes ni pierdas.
De esta forma, se atenderían primero las jugadas más importantes, pero al igual que la lista, no seria muy "inteligente". 
### Tabla ha-ash
### Árbol
### Árbol Binario de busqueda
Es una mejor opción que los anteriores ya que nos ayuda a visualizar de donde viene cada juego, es posible hacerlo de esta manera, el problema es que al ser binario solo es posible tener dos hijos, al querer hacer una tirada es necesario generar un arbol de 3 niveles y se desperdiciaria un nodo, lo cual, lo hace poco eficiente ya que al querer "ver" las siguientes n jugadas tendriamos que hacer un arbol de 3*n niveles. 
### Árbol AVL
Similarmente al ABB al ser binario nos limita al requerir 3 niveles por tiradas, pero lo complica más al tener que estar balanceado ya que al generar un arbol binario de 3 niveles y solo requerir 7 hijos, sobraría uno, lo cual desbalancearía al arbol y obligatoriamente tendriamos que realizar rotaciones, lo cual nos quitaría tiempo en procesos y que hacer una busqueda sería poco eficiente encontrar de donde vino cada tiro al momento despues de que se encuentre balanceado. 
### Árbol B

# Conclusión

# Jojos References