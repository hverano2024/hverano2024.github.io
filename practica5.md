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

## Enfoque de la Solución y datos obtenidos

He implemntado un bucle principal que se ejecuta a 30 Hz donde primero defino los parametros del mapa calculo los pesos de Bayes y creo una rejilla de 970x1500 llena de ceros que equivale a una probabilidad de 0.5 osea zona desconocida

Dentro del bucle leo el sensor laser y la odometria mediante HAL.getOdom() saco las distacias del frente izquierda y derecha y decido las velocidades segun el modo en el que este el robot y al final del bucle actualizo el mapa solo cuando es la primera vez o cuando el robot va recto (w == 0.0) y ha avanzado al menos 1 metro para asegurar que las observaciones sean independientes

Para combinar las evidencias con Bayes uso log-odds en vez de multiplicar probabilidades directamente asique solo sumo un numero negativo cuando el rayo cruza un espacio libre (prob_vacio = 0.30) y un numero positivo cuando choca contra una pared (prob_muro = 0.92) y luego aplico np.clip con sat_min = 0.05 y sat_max = 0.98 para saturar los valores y evitar que la inercia probabilistica sea excesiva

Aqui estan explicadas las funciones mas importantes que implemente:

- pasar_a_peso convierte una probabilidad p a log-odds usando math.log(p / (1.0 - p)) para sacar los valores iniciales de peso_muro peso_vacio peso_min y peso_max

- min_en_cono recorre un rango de grados del laser ignorando lecturas menores a 0.25 m para no pillar el propio chasis y trata los valores infinitos como 10.0 metros para determinar el obsatculo mas cercano en ese cono

- media_lateral en lugar de tomar el minimo en los laterales calcula la media de distancias a la izquierda (50 a 115 grados) y a la derecha (-115 a -50 grados) considerando los infinitos como 10.0 metros asi un pasillo abierto tiene mas peso que una pared cercana

- mundo_a_px convierte coordenadas del mundo a coordenadas de la rejilla usando WebGUI.poseToMap(x, y, 0.0) y comprueba que no se salga de los limites 1500x970

- hay_gris_al_lado esta funcion evita que el robot de vueltas repetidas por la misma zona revisa si en un lateral hay un paso libre de mas de 1.3 metros y comprueba varios puntos por delante en la rejilla para ver si esas celdas siguen cerca de 0 osea zonas grises sin explorar

- pintar_escaneo aplica geometria axial recorriendo los 360 rayos del laser donde para cada rayo saca el punto final segun el yaw y la distancia (con un tope de 3.0 m) y traza los pixeles de la linea recta usando np.linspace guardando en dos mascaras m_libre y m_muro que celdas son libres y cuales tienen impacto para evitar que los rayos del mismo escaneo se borren entre si y al final suma los pesos de vacio y pared al mapa y aplica np.clip

- rejilla_a_img convierte los log-odds de nuevo a probabilidades usando 1.0 / (1.0 + np.exp(-rejilla)) y transforma las probabilidades en una imagen uint8 poniendo 0 (negro) si supera 0.55, 255 (blanco) si baja de 0.45 y 127 (gris) en el resto para enviarlo a WebGUI.setUserMap

Para la navegacion he implemntado tres modos AVANZAR ESQUIVAR y GIRAR_PASILLO donde cuando el robot va recto a 0.70 m/s si detecta un obstaculo a menos de 0.65 m pasa al modo ESQUIVAR girando hacia donde hay una zona sin explorar o hacia el lateral mas abierto hasta que el frente supere 1.30 m y ademas añado un giro extra aleatorio (entre 6 y 20 ticks) para evitar quedarse en bucle. Tambien cuando va recto y espera_giro llega a 0 llama a hay_gris_al_lado y si detecta un pasillo lateral sin explorar pasa al modo GIRAR_PASILLO para girar 90 grados y entrar a mapear esa zona

En cuanto a las pruebas con diferentes niveles de ruido en HAL.getOdom() (mundos Low Noise Medium Noise y High Noise) se nota rapido como depende la calidad del mapa de la localizacion

- Con ruido bajo el mapa queda bastante limpio los pasillos salen rectos y las paredes encajan cuando el robot vuelve por la misma zona

- Con ruido medio y alto el error de odometria se acumula y los impactos se pintan desplazados apareciendo paredes dobles giros torcidos y zonas deformadas lo que demuestra que sin SLAM el mapeado se degrada rapido cuando hay deriva en la pose

---

## Dificultades Encontradas y Soluciones

- Al principio el robot se quedaba atrapado en una zona de la nave sin explorar el resto porque ignoraba los valores infinitos del laser en los laterales lo que hacia que los pasillos abiertos devolvieran distancias mas cortas que las paredes cerradas asique cambie los infinitos a 10.0 metros use la media en media_lateral y añadi hay_gris_al_lado junto con el modo GIRAR_PASILLO para buscar zonas sin explorar

- Cuando actualizaba el mapa mientrs el robot giraba las paredes salian borrosas y desplazadas por el pequeño desfase entre el laser y la odometria lo solucione limitando la llamada a pintar_escaneo solo cuando w == 0.0 y se ha avanzado al menos 1 metro desde la ultima actualizacion

- Tenia problemas tambien porque en un mismo escaneo los rayos vecinos que rozaban una pared borraban el impacto que acababa de pintar el rayo anterior entoncs meti las mascaras m_libre y m_muro poniendo m_libre[m_muro] = False antes de sumar los pesos y asi las paredes quedaron mucho mas definidas

- En algunas esquinas el robot dudaba entre izquierda y derecha y se quedaba temblando o rebotando siempre en el mismo pasillo lo solucione manteniendo fija giro_dir dentro del modo ESQUIVAR hasta que supera d_seguir = 1.30 m y añadiendo unos ticks de giro aleatorios con random para romper los bucles

---

## Conclusión

El robot consigue recorrer la nave de forma autonoma e ir construyendo un mapa probabilistico en rejilla usando solo el laser y la odometria aplicando Bayes y saturacion para mantener el mapa estable evitando una inercia excesiva. Ademas las pruebas con ruido bajo medio y alto muestran lo sensible que es este metodo ya que sin ruido se mapea bastante bien y preciso el mapa, pero al subir el ruido se hace imposbible ahcer un mapa complejo asi de preciso, en medium todavia hace la silueta con algunos errores pero fatal, y en high ya hace un ampa horrible que no sirve deformado y sin utilidad obviamente, asique mi programa funcion bajo demandas con ruido bajp
