# Visión Computacional
En vista de que la detección por color que se aplicó mantenía algunas fallas, tanto en materias de que detectaba más de lo necesario como con que la línea de en medio del marcador verde separaba el punto en dos zonas; se decidió optar por usar la detección por forma, usando la función Hough Circles. Se tuvo que probar con distintos parámetros pero finalmente se pudo obtener una detección consistente. De igualmente seguían ciertas sobretdetecciones que nos propondríamos arreglar.


![Captura de la detección funcionando con el marcador](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/bf0418b3d61cbe3bc2697dc58cd3f50d55d81066/Imagenes/Captura%20de%20Pantalla%202021-12-17%20a%20la(s)%2023.38.33.png)

# Cinemática

Se desarrolló un script en python Transforma las posiciones (en pixeles) de la cámara a posiciones (en milimetros) del brazo.
![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/Captura%20de%20pantalla%202021-12-17%20214357.png?raw=true)

También se logró mover el robot a través de un script con el siguiente comando:

`robot_serial.write_servo(número_de_servo, ángulo)`

Para la próxima semana se espera tomar datos para entrenar la red neuronal.