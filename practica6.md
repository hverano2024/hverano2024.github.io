---
layout: page
title: "Práctica 5: Laser Mapping"
---

# Práctica 5: Laser Mapping

El objetivo de esta practica es programar un robot con sensor laser y autolocalizacion (HAL.getOdom) para explorar una nave industrial desconocida y construir un mapa de ocupacion probabilistico en forma de rejilla aplicando el modelo sensorial Bayes y una saturacion de probabilidades

## Vídeo Demostrativo

Video del mapeo y navegacion:

-Videos Small Laser Mapping Warehouse

[![Vídeo  Small Laser Mapping Warehouse](https://img.youtube.com/vi/q9DA_iiDLo4/0.jpg)](https://youtu.be/q9DA_iiDLo4)

-Video Small Laser Mapping Warehouse Medium Noise

[![Vídeo  Small Laser Mapping Warehouse Medium Noise](https://img.youtube.com/vi/YHIQ6eoAnQc/0.jpg)](https://youtu.be/YHIQ6eoAnQc)

-Video Small Laser Mapping Warehouse High Noise

[![Vídeo  Small Laser Mapping Warehouse High Noise](https://img.youtube.com/vi/601_-cC4f8E/0.jpg)](https://youtu.be/601_-cC4f8E)

---
## Enfoque de la solución y datos obtenidos

El bucle principal se repite en cada paso con este orden: leo el láser y la odometría, muevo todas las partículas con el movimiento que marca la odometría, calculo el peso de cada una comparando el láser real con el que se vería desde su posición, estimo la pose del robot, dibujo las partículas y la pose, y por último genero la población siguiente con la ruleta

La navegación reutiliza la de la práctica 1, simplificada a dos estados: AVANZAR y GIRAR. El robot avanza recto a 0.3 m/s y, si detecta un obstáculo delante, gira hacia el lado más despejado. El filtro no decide por dónde va el robot: solo necesita que se mueva sin chocar para ir viendo sitios distintos y así descartar deduciones falsas.

Estas son las funciones más importantes:

- particulas_aleatoria elige un píxel al azar del mapa hasta encontrar uno de suelo (valor mayor que 0.5), lo convierte a coordenadas del mundo y le da una orientación aleatoria creo la población inicial, que queda repartida de forma uniforme por toda la casa

• es_libre convierte una posición del mundo a píxel con comprueba que no se sale de la imagen y devuelve si ese píxel es suelo o pared

• calcular_laser_particulas es la observación teórica. Para cada partícula lanzo 18 rayos (uno cada 10 grados, empezando por la derecha del robot avanzo en pasos de 10 cm hasta un máximo de 10 m y paro en el primer píxel que no es libre. La distancia recorrida es la lectura simulada de ese rayo.

• comparar_particula_areal es el modelo de observación. Compara cada rayo simulado con el rayo correspondiente del láser real y cuenta como acierto los que difieren menos de 0.2 m. El peso bruto es el número de aciertos entre 36.

• asignar_peso_particulas calcula el peso de todas las partículas, guarda la mejor nota bruta (mejor) y después normaliza para que los pesos sumen 1. La nota bruta hay que guardarla antes de normalizar, porque después se pierde.

• mover_particulas es el modelo de movimiento. Calcula con la odometría el avance (distancia entre dos lecturas) y el giro (diferencia de yaw, ajustada al rango −π a π). Cada partícula gira y avanza en la dirección en la que mira ella, con ruido gaussiano independiente (0.05 rad en el giro y 0.02 m en el avance).

• ruleta genera la población siguiente. Para cada partícula nueva saco un número al azar entre 0 y el peso total, voy sumando los pesos de la población actual hasta superarlo y copio la partícula elegida añadiéndole un pequeño ruido gaussiano de 0.05. Así las partículas con más peso se copian más veces y las malas desaparecen.

• estimar_pose_robot calcula la pose estimada como media ponderada por el peso. En x e y es una media normal. Para el ángulo promedio los senos y los cosenos por separado y recupero el ángulo con atan2, porque promediar los ángulos directamente falla cerca de ±π. La pose se muestra con WebGUI.showPosition.

• ajuste_numero_particulas es la parte adaptativa. Decide el tamaño de la siguiente población y la fracción que se reparte al azar, a partir de mejor y de la dispersión de las partículas buenas (las que pesan al menos el 80 % de la mejor), si esta perdido (mejor < 0.5): ninguna partícula se parece al láser. Subo el tamaño al máximo y la mitad de la nueva población se reparte al azar por la casa. Es el reinicio cuando la población degenera. Si todos los pesos valen 0, la ruleta devuelve la población entera al azar. Si esta localizado (mejor > 0.8 y dispersión de las buenas menor de 0.3 m): reduzco el tamaño un 10 % en cada iteración, hasta el mínimo. Ya sé dónde estoy, y así bajo el coste de calcular el láser de cada partícula.

He observado que en la mayoria de los casos se ubica inicialmente en unos 3 segundos aproximadamente, y en las pruebas de secuestro del robot enetre 3 y 7 segundos

---

## Dificultades encontradas y soluciones

• El filtro se quedaba en un sitio equivocado con pocas partículas. Con 100 a 250 partículas repartidas por toda la casa, casi ninguna cae cerca del robot y además con la orientación correcta y la ruleta se agarraba a una zona que solo se parece al láser. Aumenté el tamaño inicial de la población y añadí la reducción progresiva cuando se localiza, para no pagar ese coste todo el tiempo.

• Las partículas no seguían al robot. Al principio sumaba el desplazamiento de la odometría directamente a todas las partículas. Eso solo vale si todas miran igual que el robot. Lo corregí calculando una sola distancia recorrida y aplicándola en la dirección propia de cada partícula, con ruido distinto en cada una.

• Orden del bucle. Si puntuaba las partículas antes de moverlas, comparaba el láser actual con hipótesis de la iteración anterior. Ahora las muevo primero y después las puntúo.

• Tolerancia y paso del láser simulado. Con una tolerancia de 5 cm hasta la partícula perfecta sacaba nota baja, porque el láser simulado no coincide al milímetro con el real. La subí a 20 cm. También pasé el paso del rayo de 2 cm a 10 cm, lo que acelera mucho el cálculo sin afectar al resultado.

---

## Conclusión

El robot consigue situarse en el mapa de la casa usando solo el láser y la odometría. Parto de una población repartida uniformemente y, a medida que el robot se mueve, las hipótesis que no cuadran con el láser desaparecen, hasta que la nube se concentra sobre la posición real. La población se reduce cuando está localizado y se amplía y se reinicia en parte al azar cuando se pierde. Obteniendo resultados bastante rapidos y fiables en la mayoria de los casos de entre 3 y 7 segundos en el caso de secuestro en el peor de los casos.
