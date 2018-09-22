En este apartado se explicarán los algoritmos detalladamente que fueron usados para la elaboración y crecimiento del proyecto.

- Interfaz con el usuario:

La interfaz con el usuario fue elaborada usando librerías como JavaFX e implementando otra librería y método de creación llamado "Scene Builder", este método de elaboración de interfaz funciona de la mano con un archivo de texto tipo "XFML" el cual ayuda y agiliza a la modificación que se quiera realizar. Gracias a esto, los archivos tipo "FXML" necesitarán una clase "controller" o controladora la cuál pueda poseer atributos y métodos necearios para la ejecución de dicha interfaz, en este caso es la llamada Juego.

La interfaz require de una clase Main para ser ejecutada, y así poder jugar como un cliente, en esta clase se llama un método principal para que inicialice la interfaz gráfica luego se dirige a la clase Juego para ejecutar de ella lo necesario para empezar a jugar.

- Clase "wraper" o envoltorio:

Esta claser "wraper" o envoltorio se implementa en la clase "Boton" del cliente, se usa haciendo herencia de la clase "Button" de JavaFX para crear un propio botón el cual posea más atributos y métodos que el botón original, así poder crear funcionalidades variadas. Por ejemplo el poder crear botones de manera iterativa con un "while" y que cada botón pueda ser instanseado con sus respectivos atributos.

- Clase Server:

La clase consiste en la creación de un servidor en los puertos 10000 y 10001. El servidor creado en el puerto 10000 está destinado a enviarle la información del juego a cada jugador activo, esto con el fin de que el jugador pueda actualizar el estado del juego después de cada turno. El servidor en el puerto 10001 esta destinado a verificar y meter en la cola a los jugadores que están jugando, esto con el fin de recibir la información del turno. Cada información intercambiada entre el servidor y el cliente es serializada en formato Json. Después de cada interacción se cierra el socket.

- Clase cliente:

La clase consiste en enviar y recibir la información del juego después de haber concluido un turno. De igual forma que en el servidor, la información intercambiada con el servidor es serializada y deserializada en formato Json. Los métodos encargados de enviar la información del juego se conectan al socket abierto en el puerto 10001, mientras que los métodos destinados a recibir la información se conectan al puerto 10000. Después de cada conexión se cierra la conexión con el servidor.

### La lógica de las listas:

- Lista de VérticesLa forma en que el juego detecta una 