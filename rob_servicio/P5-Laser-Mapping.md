# P5 – Laser Mapping

## Introducción

En este proyecto he desarrollado un sistema de navegación autónoma basado únicamente en sensores láser, capaz de desplazarse por un entorno desconocido mientras construye en tiempo real un mapa de ocupación probabilístico. El robot utiliza un comportamiento reactivo para evitar obstáculos y, al mismo tiempo, genera un mapa bidimensional marcando zonas libres y obstáculos detectados mediante el procesamiento de rayos láser en formato Log-Odds. El sistema combina una navegación sencilla pero robusta con un proceso continuo de actualización del mapa, lo que permite que el robot avance por el entorno de manera eficiente sin necesidad de planificación global.

El funcionamiento del robot se apoya en dos módulos principales:  
- Un **mapeador láser**, que interpreta cada rayo, proyecta su trayectoria sobre el mapa mediante un tamaño de paso optimizado e identifica tanto espacios transitables como puntos de impacto acumulando evidencia matemática.
- Un **controlador reactivo**, que analiza sectores clave del láser y decide cómo avanzar, detenerse o girar según la proximidad de los obstáculos.

---

## 1. Sistema de navegación reactiva

El robot realiza su navegación dividiendo la lectura del láser en tres sectores clave: frontal, lateral izquierdo y lateral derecho. A partir del valor mínimo en cada sector, decide la acción más segura.  
Cuando el espacio frontal está libre, avanza en línea recta. Si detecta un obstáculo por delante, gira hacia el lado con mayor distancia disponible. Cuando detecta obstáculos en alguno de los laterales mientras el frente está bloqueado, modifica la velocidad angular para girar hacia la zona con mayor espacio libre.

Este enfoque reactivo evita la necesidad de planificadores avanzados y resulta especialmente eficaz en entornos estrechos o cambiantes, ya que las decisiones se toman de forma inmediata en función de la percepción directa del sensor.

---

## 2. Construcción del mapa mediante Log-Odds

Para lograr un mapa denso y resistente al ruido, el sistema incorpora el modelo probabilístico sensorial y la combinación de evidencias siguiendo la regla de Bayes. En lugar de utilizar valores binarios fijos o realizar costosas multiplicaciones de probabilidades condicionales tradicionales, la actualización se realiza de forma elegante mediante una representación en Log-Odds. Esta formulación matemática simplifica la regla de Bayes convirtiendo los productos probabilísticos en sumas y restas algebraicas directas sobre la rejilla.

Cada rayo del láser se transforma según la orientación del robot y se recorre su trayectoria. El mapa comienza en un gris neutro absoluto (0.0 en Log-Odds, que equivale a una probabilidad inicial de ocupación del 50% o zona desconocida) y combina las nuevas evidencias de forma incremental en cada ciclo:

- **Zona libre (Evidencia Bayesiana Negativa)**: se resta el valor `L_PROB_FREE = -0.3` a cada celda por la que transita el haz, aclarando progresivamente el suelo al disminuir su probabilidad de estar ocupada.
- **Punto de impacto (Evidencia Bayesiana Positiva)**: cuando el láser detecta un obstáculo válido, se suma `L_PROB_OCC = 2.5` a la celda final, aumentando drásticamente la confianza de ocupación y oscureciéndola con fuerza.

Para evitar la sobreconfianza y la inercia excesiva, se aplica un mecanismo de saturación restrictiva (`L_MIN_SATURATE = -5.0` y `L_MAX_SATURATE = 5.0`). Además, para garantizar la independencia de las medidas, el mapa solo se actualiza si el robot ha realizado un movimiento mínimo respecto a su última posición válida.

---

## 3. Binarización y visualización en tiempo real

Al final de cada ciclo, la matriz matemática de Log-Odds se mapea a una imagen visual en escala de grises (**0**-**255**). Se han establecido umbrales estrictos de certeza para evitar fluctuaciones:

- Si **Log-Odds > 0.8** se binariza a Negro (0), generando muros gruesos y definidos.
- Si **Log-Odds < -0.8** se binariza a Blanco (255), asegurando un pasillo limpio.

La interfaz WebGUI muestra frame a frame esta evolución, lo que permite observar visualmente cómo se descubren los pasillos.

---

## 4. Desarrollo Iterativo y Progreso

El desarrollo del sistema de mapeo 2D mediante rejillas de ocupación (*occupancy grids*) se centró en refinar el modelo probabilístico de actualización del mapa y analizar el impacto de la localización sobre la calidad de la reconstrucción, manteniendo una navegación reactiva básica para el desplazamiento por el entorno:

1. **Control de sobreconfianza mediante Log-Odds y saturación**
   * **Representación probabilística (`map_logodds`):** Para evitar que la acumulación de lecturas ruidosas saturara las celdas de forma irreversible, implementé una matriz en formato **Log-Odds**, aplicando incrementos de `L_PROB_OCC = 2.5` en los impactos del láser y decrementos de `L_PROB_FREE = -0.3` a lo largo de los rayos libres (`step_size = 0.3`).
   * **Acotación del rango (`[-5.0, 5.0]`):** Introduje límites de saturación (`L_MIN_SATURATE` y `L_MAX_SATURATE`) para evitar una inercia excesiva, permitiendo que el mapa pueda corregir celdas mal clasificadas previamente. La imagen final se renderiza aplicando umbrales sobre esta matriz (`> 0.8` ocupado, `< -0.8` libre y gris `127` para zona desconocida).

2. **Filtro de movimiento mínimo para evitar falsos positivos**
   * **Actualización condicionada al desplazamiento:** Durante las pruebas en simulación, cuando el robot permanecía detenido o giraba en el sitio para esquivar obstáculos, la acumulación repetida de lecturas sobre las mismas celdas inflaba artificialmente su probabilidad de ocupación. Para corregirlo, añadí una condición previa en `update_map()` que omite el cálculo salvo que el robot se haya desplazado al menos `0.05 m` o rotado `0.03 rad`.

3. **Evaluación de degradación por deriva odométrica**
   * **Pose ideal frente a odometría ruidosa:** Tras validar la construcción geométrica del mapa utilizando la pose exacta del simulador (`HAL.getPose3d()`), sustituí la fuente de localización por las lecturas de odometría (`HAL.getOdom()`). Este cambio permitió observar y documentar cómo la acumulación progresiva de error angular y traslacional degrada la alineación de las paredes durante recorridos prolongados, limitación propia del mapeo sin corrección de cierre de bucle (*SLAM*).
---

## 5. Resultados y conclusiones

El robot fue capaz de desplazarse de forma autónoma evitando obstáculos y generando un mapa en tiempo real.
Cabe destacar que debido a la naturaleza puramente reactiva y aleatoria del algoritmo implementado no garantiza una cobertura óptima ni completa de la nave lo que impide garantizar una cobertura completa del entorno y, por tanto, la obtención de un mapa totalmente reconstruido.

En conjunto, el sistema demuestra que es posible realizar navegación autónoma y construcción de mapas utilizando únicamente información procedente del sensor láser y odometría. Aunque la estrategia de navegación no maximiza la exploración del entorno, resulta suficientemente robusta para generar mapas coherentes en los distintos escenarios de prueba.

---

## 6. Funcionamiento

### Galería de mapas obtenidos

A continuación se muestran algunos de los mapas obtenidos utilizando los diferentes niveles de ruido proporcionados por el simulador.

| Nivel de Odometría | Visualización del Mapa Generado |
| :--- | :--- |
| **Odometría Perfecta**<br>_HAL.getPose3d_ | ![Mapa con Odometría Perfecta](recursos/halgetpose.png) |
| **Ruido Bajo**<br>_Low Noise_ | ![Mapa con Ruido Bajo](recursos/lownoise_buena.png) |
| **Ruido Medio**<br>_Medium Noise_ | ![Mapa con Ruido Medio](recursos/mediumnoise.png) |
| **Ruido Alto**<br>_High Noise_ | ![Mapa con Ruido Alto](recursos/highnoise.png) |

### Escenario A: Simulación con Odometría Perfecta

<video width="600" controls>
  <source src="rob_mov/nonoise.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

### Escenario B: Simulación con Ruido Bajo

<video width="600" controls>
  <source src="rob_mov/mediumnoise.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

### Escenario C: Simulación con Ruido Alto

<video width="600" controls>
  <source src="rob_mov/highnoise.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>


---

<style>
  body {
    background-color: #121212; /* Fondo oscuro */
    color: #E0E0E0; /* Texto claro */
  }

  h1, h2, h3 {
    color: #BB86FC; /* Púrpura para encabezados */
  }

  a {
    color: #03DAC6; /* Verde azulado para enlaces */
  }

  video {
    border: 2px solid #BB86FC; /* Borde púrpura */
  }
</style>
