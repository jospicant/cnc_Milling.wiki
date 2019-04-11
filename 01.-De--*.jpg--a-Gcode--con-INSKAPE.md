Vamos a intentar resumir como se puede pasar de un archivo con formato *.jpg a fichero Gcode entendible por nuestra cnc.  
La idea principal es que partiendo de un dibujo con trazos en blanco y negro se pueda llegar a un fichero Gcode con el cual podemos realizar un grabado.  

# Los pasos a seguir son:  

## 1. Conseguir un dibujo en blanco-negro con formato *.jpg.
 * Este se puede realizar a mano y escanearse para obtener el fichero jpg o se puede obtener por otros medios. Como el objetivo, es crear un grabado, se obtendrán mejores resultados cuando el trazado del dibujo esté lo mejor marcado posible (más oscuro posible).
## 2. Una vez obtenido el fichero:
* abrimos el programa "inskcape"
* damos a "Archivo -> Importar" y abrimos el fichero *.jpg seleccionado
* Edición ->Ajustar la página a la selección
## 3. Una vez introducido el dibujo y adaptado el tamaño de la página al del dibujo.
* Teniendo seleccionada la imagen...
* Trayecto -> Vectorizar mapa de bits
* Se abre un cuadro donde marcaremos "Vista en directo" para ver los cambios en el dibujo conforme se modifican algunos parámetros para adecuar el dibujo a lo que queremos obtener.
* Marcamos "Corte por luminosidad" (Se pueden elegir otras de las opciones para conseguir el dibujo final que queremos ) y cambiando el Umbral de detección ( aumentamos o disminuimos el umbral ) ajustamos el dibujo resultante hasta que quede a nuestro gusto y damos al botón "Aceptar".
* Al aceptar, nos habrá creado una imagen con los trazos que deseamos realizar encima de la original, podemos pues, seleccionar la imagen, arrastrarla, borrar la original y re-colocar la imagen deseada sobre la página ( la centramos,o la ponemos en 0,0 ( esquina izq-abajo ), la posición será la que usará el cogido gcode para saber donde está el punto 0,0 del grabado ).
## 4. Continuamos adaptando el trayecto
* Seleccionamos el dibujo...
* Trayecto -> Objeto a trayecto
* Nos aseguramos que está seleccionada la imagen...
* Trayecto -> Desvío dinámico  ( Se nos cambiará la flecha del ratón al de selección dinámica)
## 5. Necesitamos tener instalada la extensión GcodeTools para poder seguir.
* Extensión -> Gcodetools -> Puntos de orientación
* Se nos abre un cuadro de diálogo donde escogemos tipo de orientación a 2 puntos y donde indicamos a que profundidad llegará nuestra herramienta ( por ejemplo a 0.8 mm de profundidad )
* Extensión -> Gcodetools -> biblioteca de Herramientas donde elegiremos el tipo de herramienta a usar y se configurarán los parámetros de trabajo ( velocidad, profundidad en cada pasada ... ), tendremos que probar la que mejor se adapte a nuestra máquina. La opción "cilindro" es una buena opción para empezar.
* Seleccionamos la herramienta y damos a "aplicar" y se puede cerrar la ventana.
* se nos abrirá un cuadro de diálogo verde donde seleccionando la herramienta de texto y pinchando sobre el campo deseado, se pueden modificar los parámetros de uso de la herramienta seleccionada en nuestra máquina.

## 6. Algunos parámetros a configurar:
* diameter = 1  ( diámetro de nuestra fresa )
* feed = 700 rpm, velocidad de fresado
* ángulo de penetración = 90 º ( entra en vertical )
* Velocidad de penetración = 200 rpm
* profundidad en cada pasada = 0.2 mm  ...

## 7. Crear el fichero Gcode
* Con la herramienta de desvío dinámico, seleccionamos el dibujo 
* Extensiones -> Gcodetools -> trayecto a Gcode
* Se nos abre un cuadro de diálogo donde solo indicaremos el nombre con el que se guardará y la ruta donde se guardará.
* en la ruta marcada tendremos el fichero gcode a cargar en nuestra máquina cnc.

## 8. Cargar en la cnc y grabar









