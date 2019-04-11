Vamos a intentar resumir como se puede pasar de un archivo con formato *.jpg a fichero Gcode entendible por nuestra cnc.  
La idea principal es que partiendo de un dibujo con trazos en blanco y negro se pueda llegar a un fichero Gcode con el cual podemos realizar un grabado.  

Los pasos a seguir son:  

1. Conseguir un dibujo en blanco-negro con formato *.jpg, este se puede realizar a mano y escanearse para obtener el fichero jpg o se puede obtener por otros medios. Como el objetivo, es crear un grabado, se obtendrán mejores resultados cuando el trazado del dibujo esté lo mejor marcado posible (más oscuro posible).
2. Una vez obtenido el fichero:
* abrimos el programa "inskcape"
* damos a "Archivo -> Importar" y abrimos el fichero *.jpg seleccionado
* Edición ->Ajustar la página a la selección
3. Una vez introducido el dibujo y adaptado el tamaño de la página al del dibujo.
* Teniendo seleccionada la imagen...
* Trayecto -> Vectorizar mapa de bits
* Se abre un cuadro donde marcaremos "Vista en directo" para ver los cambios en el dibujo conforme se modifican algunos parámetros para adecuar el dibujo a lo que queremos obtener.
* Marcamos "Corte por luminosidad" (Se pueden elegir otras de las opciones para conseguir el dibujo final que queremos ) y cambiando el Umbral de detección ( aumentamos o disminuimos el umbral ) ajustamos el dibujo resultante hasta que quede a nuestro gusto y damos al botón "Aceptar".




