# Conway's Game of Life

Implementación del **Juego de la Vida de Conway** desarrollada en Python como parte del curso **Computación Paralela y Distribuida** por la estudiante **Stacy Quesada Wallace**.

Este proyecto incluye:

- Implementación orientada a objetos del Juego de la Vida de Conway.
- Versión secuencial en Python.
- Versión acelerada con Numba.
- Visualización estática y animada.
- Patrones clásicos (Blinker, Block, Glider).
- Benchmarking empírico y análisis de complejidad.
- Comparación de rendimiento entre implementación secuencial y acelerada.

---

# Requisitos

Instalar las siguientes dependencias:

```bash
pip install numpy matplotlib numba ipython
```

---

# Estructura del notebook

El notebook se encuentra organizado en las siguientes secciones:

1. Imports y funciones helper.
2. Clase `GameOfLife` (implementación secuencial).
3. Clase `GameOfLifeNumba` (implementación acelerada).
3. Patrones clásicos del juego.
4. Visualización estática y animada.
5. Benchmarking de implementación secuencial (empirica y log-log).
6. Benchmarking de implementación con Numba (empirica y log-log).
7. Comparación de rendimiento secuencial vs Numba.
8. Análisis de resultados.

---

# Cómo ejecutar la simulación

Abrir el notebook (`.ipynb`) en:

- **Jupyter Notebook**
- **VSCode (Jupyter extension)**

Ejecutar las celdas en orden desde el inicio.

---

## Crear un tablero manualmente

Ejemplo usando el patrón **Blinker**:

```python
game = GameOfLife(
    rows=5,
    cols=5,
    initial_state=create_blinker()
)

show_board(
    game.get_state(),
    title="Blinker"
)
```

---

## Crear un tablero aleatorio

```python
game = GameOfLife(
    rows=128,
    cols=128
)
```

Si no se provee un estado inicial, el tablero se inicializa aleatoriamente.

---

# Cómo generar visualizaciones

---

## Visualización estática

Mostrar una generación específica:

```python
show_board(
    game.get_state(),
    title="Estado actual"
)
```

---

## Animaciones

Crear una animación del juego:

```python
create_animation(
    game,
    frames=20,
    interval=300
)
```

El notebook incluye ejemplos con:

- Blinker
- Block
- Glider
- Tableros aleatorios de distintos tamaños

---

# Cómo reproducir los experimentos de rendimiento

La evaluación empírica se realiza variando el tamaño de la grilla.

Ejemplo:

```python
sizes = [
    32,
    64,
    128,
    256,
    512,
    1024
]
```

Ejecutar:

```python
avg_times = benchmark_game_of_life(
    sizes
)
```

para obtener tiempos promedio por iteración.

---

## Benchmark Numba

Ejecutar:

```python
avg_times_numba = benchmark_game_of_life_numba(
    sizes
)
```

para medir la implementación acelerada.

---

## Gráficas generadas

El notebook produce:

- Tiempo vs tamaño de entrada.
- Comparaciones empíricas.
- Comparaciones log-log.
- Curvas teóricas:
  - O(n)
  - O(n log n)
  - O(n²)
- Comparación **Secuencial vs Numba**.
- Gráfica de **speedup**.

---

# Archivos de salida esperados

La ejecución del notebook genera:

- Visualizaciones estáticas.
- Animaciones HTML del juego.
- Gráficas de rendimiento.
- Comparaciones empíricas y log-log.


---

# Análisis de Resultados

- El consumo de memoria escala de forma lineal respecto al número total de celdas del tablero. Esto ocurre porque la implementación almacena matrices de tamaño rows×cols para representar el estado del juego. Además, durante cada iteración se crea una matriz adicional (new_board) para construir la siguiente generación, incrementando temporalmente el uso de memoria.

![alt text](screenshots/crecimiento_emp.png)

- El principal cuello de botella computacional corresponde al recorrido completo del tablero y al conteo de vecinos para cada celda en cada generación. Aunque cada evaluación tiene costo constante (máximo 8 vecinos), el número total de operaciones crece con el tamaño del tablero. La versión secuencial también se ve afectada por el overhead de los loops de Python, lo cual motiva el uso de Numba para optimizar estas secciones críticas.

- La implementación acelerada con Numba mostró mejoras significativas frente a la versión secuencial. El speedup observado aumentó aproximadamente desde 190× hasta estabilizarse cerca de 300× en tamaños grandes de tablero. Ambas implementaciones mantienen un patrón de crecimiento similar, sin embargo, Numba reduce considerablemente el overhead asociado a los loops de Python, disminuyendo de forma importante el tiempo de ejecución.

![alt text](screenshots/sec_vs_numba.png)

![alt text](screenshots/speedup.png)

- La representación log-log utiliza la misma información del benchmark empírico, pero reescala los ejes usando una escala logarítmica para facilitar la comparación entre órdenes de magnitud y patrones de crecimiento. En este caso, la curva observada se aproxima más a O(n) que a O(n²), consistente con el recorrido completo del tablero y el costo constante del conteo de vecinos.

![alt text](screenshots/complejidad-teorica.png)

---




