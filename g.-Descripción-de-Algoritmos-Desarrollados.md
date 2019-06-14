
Observer: para la entrada de acciones es una buena idea utilizar un observer, este ayudará a recibir las entradas ya sea del teclado o del control. Así con cualquiera de las entradas, nada más se interpretará lo que envía el observer y se aplicará la acción solicitada.

Singleton: En cada nivel se utilizará la misma nave, por lo que no es mala idea utilizar singleton para almacenar los datos de partida en el objeto nave jugador, así como de todo el monitoreo de los grafos con respecto a sus ubicaciones de origen y partida.

Invisible: El objetivo de este algoritmo está en reconocer donde hay pixeles pintados y donde no los hay, para poder delimitar las zonas continentales de las oceánicas y así poder trabajar con el peso de los grafos según sea el camino.

![Wallpaper](https://user-images.githubusercontent.com/18080793/59537168-0ecb3780-8eb3-11e9-8584-1f4c6ab6974c.gif)

Floyd-Warshall:  Permite la ubicación de un nodo de origen hacia otro por el camino de menos peso, osea hacia otro contemplando todos los caminos existentes previamente para la ubicación del mismo.
![floyd](https://user-images.githubusercontent.com/18080793/59536999-995f6700-8eb2-11e9-8816-182ef8b0f7fd.gif)