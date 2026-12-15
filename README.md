# NeuralDino 🦖

Juego del dinosaurio que salta obstáculos, controlado por **neuroevolución** y con visualización del entrenamiento época a época.
Todo está en un único `index.html` autocontenido (sin dependencias ni build).

**▶ Demo en vivo:** https://nicoyanez2023.github.io/neuralDino/
(modo pájaro: https://nicoyanez2023.github.io/neuralDino/?juego=flappy · modo coches: https://nicoyanez2023.github.io/neuralDino/?juego=cars)

## Juegos

- **Dinosaurio**: salta cactus y se agacha bajo pájaros (8 sensores, 2 salidas: saltar / agacharse).
- **Pájaro entre columnas** (estilo flappy): aletea para pasar por los huecos (6 sensores, 1 salida: aletear).
- **Coches en un circuito** (vista cenital): 5 rayos tipo LIDAR + velocidad + rumbo; salidas: dirección y acelerador. Épocas de 40 s, el circuito varía en cada época.

Se elige en el selector *Juego* o directamente por URL: `?juego=dino`, `?juego=flappy` o `?juego=cars`.

## Algoritmos seleccionables

| Algoritmo | Qué evoluciona |
|---|---|
| **NEAT** (Neuroevolución de Topologías Aumentadas) | Pesos **y** estructura: añade neuronas/conexiones con innovaciones históricas, especiación y fitness compartido |
| **Algoritmo genético** | Pesos de una red de topología fija (torneo, cruce uniforme/un punto/aritmético, mutación gaussiana, elitismo) |
| **Estrategias evolutivas** (OpenAI-ES) | Vector central θ actualizado con gradiente estimado por ruido antitético + Adam |
| **Evolución diferencial** (DE/rand/1/bin) | Vectores de prueba compiten contra sus objetivos en la misma pista |
| **Enjambre de partículas** (PSO) | Partículas en el espacio de pesos atraídas por su mejor personal y el global |
| **Escalada estocástica** (1+λ) | Línea base: un padre y λ mutantes |

## Visualización

- Toda la población corriendo a la vez (color por especie/élite), con los sensores del líder.
- Red neuronal del líder en vivo (activaciones, pesos y señales).
- Gráfica de fitness (mejor / media / récord) por época.
- Especiación de NEAT (proporción por especie) o diversidad genética para los demás.
- Historial de épocas y parámetros ajustables en caliente.

## Publicar en GitHub Pages

1. Sube `index.html` a la rama `main`.
2. En GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La página quedará en `https://<usuario>.github.io/neuralDino/`.

Para probarla en local basta con abrir `index.html` en el navegador.
