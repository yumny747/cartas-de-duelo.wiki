Welcome to the cartas-de-duelo wiki!
Juego de Cartas 
Descripción
En este es un juego de cartas  se permite jugar con 2 a 4 jugadores. Cada jugador recibe un conjunto de cartas con valores y colores. Durante la partida, los jugadores eligen cartas y compiten en duelos basados en el color y valor de las carta lanzada por el primer jugador. El jugador con más puntos al final de la partida es el ganador.
Requisitos
•	Un compilador de C++ compatible con C++11 o superior (g++, MSVC, Clang, etc.).
•	Un entorno de desarrollo como VS Code, Code::Blocks o cualquier terminal con soporte para C++.
Estructura del Proyecto
El proyecto está compuesto por los siguientes archivos:
main.cpp------ Archivo principal que gestiona el juego
Carta.h  ------- Definición de la clase Carta
Carta.cpp----- Implementación de la clase Carta
Jugador.h------ Definición de la clase Jugador
Jugador.cpp--- Implementación de la clase Jugador
Mazo.h--------- Definición de la clase Mazo
Mazo.cpp------ Implementación de la clase Mazo
Colores.h------ Definiciones de colores para la interfaz

Reglas del Juego
•	Se permite de 2 a 4 jugadores.
•	Cada jugador recibe una cantidad específica de cartas dependiendo del número de jugadores.
•	En cada ronda, los jugadores eligen una carta para jugar.
•	Se determina un color de duelo y el jugador con la carta más alta de ese color gana la ronda.
•	El ganador obtiene puntos y la partida continúa hasta que todos los jugadores se queden sin cartas.
•	El jugador con más puntos al final gana la partida.
Clases y Funcionalidades
Carta
Representa una carta con un valor y un color.
 


Jugador
Representa un jugador con un nombre, un conjunto de cartas y un puntaje.
 

Mazo
Maneja la creación de cartas, la distribución de cartas a los jugadores y los duelos entre ellos.


