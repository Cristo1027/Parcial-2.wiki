Para instalar y ejecutar el proyecto, sigue estos pasos:

Clona el repositorio:

git clone https://github.com/tu_usuario/nombre_del_repositorio.git
cd nombre_del_repositorio

Compila el código: Asegúrate de tener un compilador de C++ instalado. Puedes usar g++ para compilar el proyecto:

g++ -o juego main.cpp carta.cpp jugador.cpp mazo.cpp tablero.cpp

Ejecuta el juego:

./juego //para Mac y Linux

juego.exe //para Windows

Uso:

Al ejecutar el juego, se te pedirá que ingreses el número de jugadores (entre 2 y 4) y los nombres de cada jugador. Luego, el juego repartirá cartas y comenzará a jugar rondas. Cada jugador elegirá una carta de su mano en cada ronda, y el jugador con la carta de mayor valor ganará la ronda.

Ejemplo de Uso:

¡Bienvenido al juego de cartas! Por favor, ingresa el número de jugadores (2-4):

3

Ingrese el nombre del jugador 1: Maria

Ingrese el nombre del jugador 2: Alex

Ingrese el nombre del jugador 3: Juan