# Shell-Dash

**English** · [Español](#español)

Welcome! This is a 2D platformer video game developed in **C++** using the **SFML** multimedia library. This project was developed individually during the early stages of my university career to apply and integrate advanced concepts of **Dynamic Data Structures** (Stacks and Queues) within a real-world game development environment.

---

## Game Description

The game is inspired by classic Mario platforming mechanics. The main objective is to guide Mario through different levels, evading obstacles (the well-known Koopa *shells*) to reach the **exit door** located at the top before the **timer reaches zero**.

### Key Features:
* **Movement and Inertia:** Smooth controls to move left (`A`), right (`D`), and jump (`Space`).
* **Platform Detection:** A dynamic system that independently updates the minimum and maximum height limits for the character's jump on each floor.
* **Distributed Obstacles:** Enemy shells moving across the screen are managed internally using dynamic Stacks and Queues that control their flow, movement, and respawn behavior.

---

## Architecture & Data Structures

The highlight of this project is that **no standard C++ containers (`std::queue` or `std::stack`) were used**. Instead, the data structures were manually implemented from scratch using pointers.

* **Nodo (Node) Class:** The foundational element that stores the texture, the SFML sprite (`sf::Sprite`), and a pointer to the next node.
* **Queues (FIFO - First In, First Out):** Utilized on specific floors of the stage. Shells exit from one side of the screen (being dequeued) and, upon crossing the graphical boundary, are enqueued back at the opposite side, visually shifting the rest of the elements (`empujarNodo`).
* **Stacks (LIFO - Last In, First Out):** Used on other levels to create a "bouncing" or back-and-forth effect for the shells. When a stack is completely emptied by sending elements in one direction, the system detects the state flags (`pila_vacia` / `pila_vacia2`) and inverts the movement vector (`direccion`). This activates the secondary stack structure to receive and accumulate elements in the opposite direction.

---

## Technologies Used

* **Language:** C++
* **Graphics Library:** [SFML (Simple and Fast Multimedia Library)](https://www.sfml-dev.org/)
* **IDE:** Visual Studio

---

## Code Structure

The codebase is modularized into well-defined classes to separate game loop logic, entities, and data structures:

* `main.cpp`: Entry point that initializes the game window and starts the match.
* `juego.cpp` / `juego.h`: Core manager (*Game Loop*). It handles keyboard inputs, updates the on-screen timer, manages global collision detection, and renders all elements.
* `mario.cpp` / `mario.h`: Character logic. Controls physical movement, jump states, custom artificial gravity, and falling behaviors upon collision.
* `Nodo.cpp` / `Nodo.h`: Base dynamic node class for custom data structures.
* `cola.cpp` / `cola.h`: Custom linked-list Queue implementation for the moving obstacles.
* `pila.cpp` / `pila.h`: Custom linked-list Stack implementations managing the obstacle bouncing mechanics.

---

## How to Run the Project

### Prerequisites:
1. **Visual Studio** installed.
2. **SFML** dependencies (Linker and Includes) properly configured in your Visual Studio project properties.

### Steps:
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git)

---

## Español

Juego de plataformas 2D hecho en **C++** con la biblioteca **SFML**, desarrollado de forma individual en los primeros años de la facultad.

Está inspirado en las plataformas clásicas de Mario: hay que llegar a la puerta de salida esquivando los caparazones que cruzan la pantalla. Lo más destacado es que **no usa los contenedores estándar de C++** (`std::queue` ni `std::stack`): las pilas y colas que manejan los caparazones están implementadas desde cero con punteros.

**Tecnologías:** C++, SFML, estructuras de datos propias.
