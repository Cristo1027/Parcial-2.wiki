
Clases y Atributos:

Clase Carta:

Atributos:

* std::string color: Color de la carta (ej. "Rojo", "Azul").
* int numero: Número de la carta (rango de 1 a 9).

Métodos:

* Carta(std::string color, int numero): Constructor que inicializa una carta.
* std::string getColor() const: Devuelve el color de la carta.
* int getNumero() const: Devuelve el número de la carta.
* void mostrar() const: Muestra la carta en la consola.

Clase Jugador:

Atributos:

* std::string nombre: Nombre del jugador.
* std::vector<Carta> mano: Mano del jugador (cartas en posesión).
* int puntos: Puntos acumulados por el jugador.

Métodos:

* Jugador(std::string nombre): Constructor que inicializa un jugador.
* Carta jugarCarta(int indice): Permite al jugador jugar una carta.
* bool manoVacia() const: Verifica si la mano está vacía.
* void recibirCarta(const Carta& carta): Recibe una carta.
* void mostrarMano() const: Muestra las cartas en la mano.
* int getNumeroCartas() const: Devuelve el número de cartas en la mano.
* void ganarPunto(): Incrementa los puntos del jugador.
* int getPuntos() const: Devuelve los puntos del jugador.
* std::string getNombre() const: Devuelve el nombre del jugador.

Clase Mazo:

Atributos:

* std::vector<Carta> cartas: Vector que contiene las cartas del mazo.

Métodos:

* Mazo(): Constructor que inicializa el mazo con cartas.
* void barajar(): Baraja las cartas del mazo.
* std::vector<Carta> repartirCartas(int cantidad): Reparte cartas a los jugadores.
* bool estaVacio() const: Verifica si el mazo está vacío.

Clase Tablero:

Atributos:

* std::vector<Jugador> jugadores: Jugadores en el juego.
* bool juegoFinalizado: Estado del juego.

Métodos:

* Tablero(std::vector<Jugador> jugadores): Constructor que inicializa el tablero.
* void jugarRonda(): Controla el flujo de una ronda del juego.
* bool juegoTerminado() const: Verifica si el juego ha terminado.
* void mostrarPuntajes() const: Muestra los puntajes actuales.
* void mostrarGanador() const: Muestra el ganador del juego

Diagrama De Clase:
![diagrama de clase 2](https://github.com/user-attachments/assets/19d15e5b-def6-420d-8007-73ee7afa9121)
