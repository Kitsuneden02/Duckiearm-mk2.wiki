# Visión Computacional
Se mejoró la detección del brazo. Primeramente se reemplazó el círculo verde con una línea por una figura sin esta misma. Además, para disminuir fallas, se fusionaron las máscaras. Tanto

# Cinemática

Se desarrolló un script en python Transforma las posiciones (en pixeles) de la cámara a posiciones (en milimetros) del brazo.
![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/Captura%20de%20pantalla%202021-12-17%20214357.png?raw=true)

También se logró mover el robot a través de un script con el siguiente comando:

`robot_serial.write_servo(número_de_servo, ángulo)`

Para la próxima semana se espera tomar datos para entrenar la red neuronal.