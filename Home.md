# Reglas de juego 
El juego consiste en un tablaero con rejillas donde caen las fichas de cada jugador, distinguidas por su color (Amarrillo y Rojo).<br/>
Cada jugador en su turno deja caer una de sus fichas en la columna donde quiera tirar, por lo que solo elige la columna donde tirar no la fila, el primer jugador que consigue alinear 4 fichas de su color, horizontalmente, verticalmente o en diagonal gana la partida.<br/>
Si la rejilla se llena completamente sin que ningún jugador logre alinear 4 fichas de su color, la partida es declarada empate.<br/>
![Teblero conecta 4](https://upload.wikimedia.org/wikipedia/commons/e/e9/Connect4.PNG)

# Desarrollo de una IA que logre jugar conecta 4
El propósito del proyecto es proporcionarle inteligencia suficiente a la máquina para que logre vencer a un humano en el juego Conecta 4 utilizando una estructura de datos que sea concisa y lo suficientemente rápida para llevar una partida normal.  
## IA Random.
Como primer aproximación se genera un número aleatorio de donde va a tirar la máquina, esto es poco eficaz ya que cada tiro tiene 1/7 de probabilidad de caer en cierta columna por lo que en 4 tiros seguidos que la máquina tira en 4 columnas para ganar tiene una probabilidad de (4/7) * (3/7) * (2/7) * (1/7) que nos da una probabilidade de 0.99958% de probabilidades de que suceda, siendo este el caso mas simple esta claro que esta toma de decisiones no es lo suficientemente buena como para vencer a un humano.
## Usando teoria de juegos.
El tamaño del árbol del juego es el número total de las instancias posibles que puedan ser aplicadas al juego, es decir, es el número de los nodos hoja en el árbol del juego cuya raíz es la posición inicial.El árbol del juego es sumamente más grande que la complejidad del estado-espacio porque las mismas posiciones pueden ocurrir en muchas instancias del juego, haciendo movimientos en diverso orden (por ejemplo, en una partida del Tres en raya con dos X y un O en el tablero, esta posición se habría podido alcanzar de dos maneras diferentes, dependiendo de dónde fue puesto el primer X). Un límite superior para el tamaño del árbol del juego puede ser computado a veces, simplificando el juego de manera que aumente sólo el tamaño del árbol del juego (por ejemplo, permitiendo movimientos ilegales) hasta que llega a ser manejable<br>
La complejidad del árbol de juego del conecta 4 es aproximadamente de 21^10 por lo que si quisiéramos generar una estructura con todos los caminos posibles y esta solo utilizara 1 byte ocuparía alrededor de 10000000000 terabytes por lo que su construcción es imposible.
## Sistema de puntajes.
Ya que la construcción de todo el árbol de de juego es imposible de crear utilizaremos un sistema de puntaje para darle "inteligencia" suficiente a la máquina para tomar la decisión de donde tirar para esto puntuamos el valor de cada jugada los distintos valores son:<br>
* Completar 2 fichas juntas: 5pts.
* Completar 3 fichas 20pts
* Completar 4 fichas 1000pts
## Predicción de movimientos
Con el sistema de puntaje implementado la máquina empieza a hacer jugadas basadas en la información del juego, sin embargo toda esta información es muy básica, cuando un humano juega intenta anticipar los movimientos de su rival cosa que la máquina no logra con esta aproximación para ello se genera información parcial del árbol de juego con todas las posibles jugadas del rival y también se le da una puntuación, esto con el motivo de simular el pensamiento del rival.
## Algoritmo Max-Min
Una vez se tiene la información de los movimientos del rival se asume que siempre hará la jugada que a futuro le dará mas probabilidad de ganar. Esta es la base del algoritmo Max-Min y con el cual mejorará el rendimiento de la inteligencia ya que ahora la información procesada no es de un solo turno sino de varios a futuro.
## Aproximación con distintas estructuras
### Lista
No es posible una representación lineal del árbol de juego por lo que cualquier lista no podría almacenar la información por si misma, se tendría que almacenar otra estructura dentro de la lista, en el caso que planteamos cada lista contendría una lista dentro con las 7 siguientes jugadas, por cada turno que se quisiese prevenir se añadiría una lista esto nos da una funcionalidad bastante parecida a la de un árbol pero a la hora de implementar el algoritmo máx-min el recorrido se vuelve mas pesado ya que hay que comparar los datos entre si y el que estén en una lista provocara que para comparar 2 datos tengamos que recorrer 2 veces la lista complejidad de 7^n a la busqueda, esto sin contar que el manejo de apuntadores deberá ser muy preciso y el código sera propenso a fallas por este motivo.
### Pila
Al igual que la lista no se puede representar la información en una pila como tal y en el caso de hacer una pila con pilas dentro, se necesitara una estructura auxiliar ya que las funciones push y pop de la pila solo nos dejan trabajar con un dato a la vez , esto mas que una ventaja sera una limitante, esta estructura extra solo estará ocupando memoria que se podría implementar para realizar mejores predicciones.
### Cola
En este caso con una cola utilizaría una cola de prioridad, en donde definiría tres prioridades, la más importante serian las jugadas que hacen que la "maquina" gane , en segunda prioridad pondría las jugadas que evitan que pierda, y por ultimo las jugadas que no hacen que ganes ni pierdas.
De esta forma, se atenderían primero las jugadas más importantes, pero al igual que la lista, no seria muy "inteligente". 
### Tabla ha-ash
Al tener que solicitar memoria lo adecuado sería pedir el doble del que se va a ocupar, pero los juegos incluso disminuyendo lo mas posible, solicitaria mucho espacio.
### Árbol
### Árbol Binario de busqueda
Es una mejor opción que los anteriores ya que nos ayuda a visualizar de donde viene cada juego, es posible hacerlo de esta manera, el problema es que al ser binario solo es posible tener dos hijos, al querer hacer una tirada es necesario generar un arbol de 3 niveles y se desperdiciaria un nodo, lo cual, lo hace poco eficiente ya que al querer "ver" las siguientes n jugadas tendriamos que hacer un arbol de 3*n niveles. 
### Árbol AVL
Similarmente al ABB al ser binario nos limita al requerir 3 niveles por tiradas, pero lo complica más al tener que estar balanceado ya que al generar un arbol binario de 3 niveles y solo requerir 7 hijos, sobraría uno, lo cual desbalancearía al arbol y obligatoriamente tendríamos que realizar rotaciones, lo cual nos quitaría tiempo en procesos y que hacer una busqueda sería poco eficiente encontrar de donde vino cada tiro al momento despues de que se encuentre balanceado. 
### Árbol B
El inconveniente de usar árbol B es al momento de generar el árbol ya que se debe generar todos los estados en el mismo nivel, entonces la relación de padres e hijos lo hace inconveniente.
Por otra parte el uso de disco duro lo hace mejor a la hora de poder generar mas niveles, pero el inconveniente viene al momento de tratar de buscar la mejor jugara que seria necesario pasar los datos del disco duro, lo cual lo haría más lento, ya que en cada paso copiaría una parte del árbol y después recorrerlo  
# Conclusión

# Jojos References