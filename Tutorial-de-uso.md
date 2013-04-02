# Uso básico

Al principio del programa invocar la función:

`int nivel_gui_inicializar(void);`

Dado que la biblioteca utiliza toda la pantalla, los límites del mapa los podrá conocer mediante la función:

`int nivel_gui_get_area_nivel(int * rows, int * cols);`

Cada vez que se modifique algo en la pantalla y necesite su actualización deberá invocar:

`int nivel_gui_dibujar(ITEM_NIVEL* items);`

Esta función recibe una lista de items descripta en nivel.h. Para cada item, se indicarán atributos tales como su caracter de impresión y su ubicación en el mapa. Revisar la estructura completa para más información.

Antes de cerrar el proceso, para liberar los recursos se debe invocar a:

`int nivel_gui_terminar(void);`


# Manejo de errores

Todas las funciones devuelven 0 si hubo éxito o un valor distinto de 0 si ocurrió un error. También se imprimirá una breve descripción del error en la salida estándar de error (stderr). Una manera sencilla de redireccionar los posibles errores a un archivo es ejecutar el binario de la siguiente forma: **./nivel 2>error.log **