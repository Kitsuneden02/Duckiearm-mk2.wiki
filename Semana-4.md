# Visión Computacional
En esta ocasión, para eliminar todo error en la detección remanente del paso anterior, se decidió mezclar ambos tipos de detección. Así, con estas dos máscaras fusionadas, se obtendría una detección limpia, precisa, y centrada en el punto que se quiso desde el principio.
De esta forma también se mostraban las coordenadas y se almacenaban como un dato a usar junto a la cinemática.

![Captura de la visión obtenida esta semana](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/523af9d7bf2fcc2d667e0248f2904e3758052390/Imagenes/Captura%20de%20Pantalla%202021-12-17%20a%20la(s)%2023.42.06.png)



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