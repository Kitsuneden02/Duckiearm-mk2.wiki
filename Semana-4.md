# Visión Computacional
texto otra vez

# Cinemática

Se corrigió la predicción de la profundidad de la posición de la cámara, ya que anteriormente la predicción era en base a la posición de la imagen.
Para realizar este proceso se tuvo que calibrar la cámara de la RaspberryPi para saber los valores de Fx y Fy.
![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/path1357.png?raw=true)
> Nota: Los valores en la imagen son una referencia, más no los utilizados realmente.
Se obtuvo lo siguiente:
* fx = 295.65
* fy = 295.76
* cx = 147.25
* cy = 119.51

Una vez terminado esto, se hizo un script en python para utilizar lo anterior junto con el detector para realizar la toma de datos.

![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/imagen_2021-12-17_220251.png?raw=true) ![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/imagen_2021-12-17_220423.png?raw=true)
> Nota: X,Y,Z : Coordenadas Reales | U,V,R: Coordenadas de la cámara y Radio del circulo detectado | Theta1,2,3: Ángulos asociados a los servos 1,2 y 3. 

***
Ahora con los datos, se entrenará la red neuronal la próxima semana.