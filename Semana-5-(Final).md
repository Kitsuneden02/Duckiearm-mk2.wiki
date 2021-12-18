Para la red neuronal se hizo un script en python que utiliza la arquitectura MLPRegresor junto con la activación ReLu.
Sin embargo, cuando se hacía el entrenamiento la red otorgaba puntajes bajos (40 < Score < 50) por lo que se hizo una jornada extensa para intentar elevar este puntaje y que la red fuera más precisa.

Durante este proceso se aumentaron las Hidden Layers como también se normalizaron los datos para ayudar a la red neuronal a procesar todo de mejor forma.
No obstante, esto no aumentó de forma significativa el puntaje, solo se logró aumentar 5 puntos (45 < Score < 55). Después de investigar a fondo se determinó que una causante del bajo puntaje podría ser que la cantidad de datos usados no podría ser suficiente (Se utilizaron aproximadamente 1200 datos), esto se notaba ya que al insertar posiciones en los extremos el margen de error era enorme (podía llegar hasta 15 grados), en cambio, con los valores de posiciones centrales el error disminuía drásticamente (máximo 7 grados de error). Por falta de tiempo no se pudo tomar una nueva tanda de datos con muchas más posiciones, por lo que se decidió realizar una ronda de entrenamientos a la red y seleccionando la que tuviera mejores resultados dentro de lo posible.

Para finalizar este proyecto se realizó una interfaz en Python en la cual uno puede ingresarle una posición deseada en milímetros del mundo real y a través de la red neuronal, ésta le entrega al brazo los ángulos que necesita para desplazarse a la posición deseada.

![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/imagen_2021-12-17_221732.png?raw=true)

![](https://github.com/Kitsuneden02/Duckiearm-mk2/blob/main/Imagenes/VID_21610213_183642_051.gif?raw=true)
> Nota: Las dos imágenes no tienen relación en cuanto a las coordenadas mostradas.