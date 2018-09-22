En este apartado se explicarán los algoritmos detalladamente que fueron usados para la elaboración y crecimiento del proyecto.

- Interfaz con el usuario:

Esta fue elaborada usando librerías como JavaFX e implementando otra librería y método de creación llamado "Scene Builder", este método de elaboración de interfaz funciona de la mano con un archivo de texto tipo "XFML" el cual ayuda y agiliza a la modificación que se quiera realizar. Gracias a esto, los archivos tipo "FXML" necesitarán una clase "controller" o controladora la cuál pueda poseer atributos y métodos necearios para la ejecución de dicha interfaz, en este caso es la llamada Juego.

La interfaz require de una clase Main para ser ejecutada, y así poder jugar como un cliente, en esta clase se llama un método principal para que inicialice la interfaz gráfica luego se dirige a la clase Juego para ejecutar de ella lo necesario para empezar a jugar.

- Clase "wraper" o envoltorio: