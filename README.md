# 🤖 Técnicas de los Sistemas Inteligentes

**Grado en Ingeniería Informática · Universidad de Granada · Curso 2021/22**

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![PDDL](https://img.shields.io/badge/PDDL-planificación-555)

Prácticas de agentes inteligentes: búsqueda heurística en videojuegos y planificación automática con PDDL.

## 📚 Prácticas

| Práctica | Problema | Técnicas |
| --- | --- | --- |
| [**P1 · Agentes de búsqueda en GVGAI**](P1) | Cinco agentes que guían a un avatar por los niveles de *Labyrinth*, un laberinto con muros y trampas | BFS · DFS · A* · IDA* · RTA* |
| [**P3 · Planificación con PDDL**](P3) | Un juego de estrategia: gestionar unidades, edificios y recursos para cumplir un objetivo | 7 dominios PDDL de dificultad creciente |

### P1 · Agentes de búsqueda en GVGAI

Agentes en Java para el framework [GVGAI](https://github.com/GAIGResearch/GVGAI) (*General Video Game AI*) en el juego *Labyrinth*. Comparé los algoritmos por longitud de la ruta, nodos expandidos y tiempo:

- **BFS** encuentra siempre la ruta más corta, pero explora y guarda más nodos.
- **DFS** encuentra una ruta antes y con menos memoria, pero no siempre la óptima.
- **A\*** e **IDA\*** usan una heurística para encontrar la ruta óptima explorando menos.
- **RTA\*** decide en tiempo real, paso a paso, para niveles donde no da tiempo a planificar entero.

📄 Código en [`src_MARTINEZ_SANCHEZ_JUAN_ANTONIO`](P1/src_MARTINEZ_SANCHEZ_JUAN_ANTONIO) y análisis en [documentacion.pdf](P1/documentacion.pdf).

### P3 · Planificación con PDDL

Siete pares dominio/problema que van añadiendo complejidad a un juego de estrategia: tipos de unidades, edificios y recursos, y acciones para **navegar, asignar, construir, reclutar y recolectar**. Los planes encontrados van de 3 a 44 acciones.

📄 Dominios y problemas en [`P3/P3`](P3/P3) y resultados en [memoria.pdf](P3/P3/memoria.pdf).

## 📁 Estructura

```
TSI/
├── P1/   Agentes en Java y entorno GVGAI
└── P3/   Dominios y problemas PDDL, memoria y enunciado
```
