DEBER 01 SEGUNDO BIMESTRE 
RODRIGO ALEJANDRO ROJAS DELGADO

Funciones y métodos en Python

Una función (o método) es la forma de definir una determinada acción que realiza un objeto.

Definir Funciones
Para definir una función, se escribe:

def nombre_de_la_funcion(parámetros):
    # aquí escribimos el código que realiza la acción que definimos
Los parámetros son datos contenidos en variables (una o más), que la función necesitará para realizar la acción. No siempre son necesarios. En nuestro caso, el parámetro self indica que la función requerirá de los atributos contenidos en la clase (los que ya vimos recientemente).

Referencia a propiedades
Cuando necesito recurrir a un atributo de la clase, dentro de una función, escribo self.nombre_del_atributo

Todo el código contenido dentro de una función (es decir, el que esté debajo de la definición de la función, con tabulado), se llama algoritmo, y es el que indicará a la función, qué es lo que debe hacer.

La acción que realiza raw_input('Texto que le mostraré al usuario'), es:

Muestra al usuario el texto que se encuentra entre comillas, dentro de los parántesis (es decir, que este texto es un parámetro requerido por la función)
Espera que el usuario escriba algo
Luego, almacena lo que el usuario escribió. En nuestro caso, será almacenado en los atributos de la clase, empresa y cliente.
# Float() otra función nativa (propia) de Python
 
		importe = raw_input('\tImporte bruto: $') 
		self.importe = float(importe)
Hemos almacenado en la variable “importe” un dato ingresado por el usuario:

importe = raw_input('\tImporte bruto: $')
Luego, asignamos esa variable (importe) como valor del atributo importe, pero esta vez, es el atributo importe de la clase:

## Operadores matemáticos: Sumar, restar, dividir y multiplicar con Python
        self.monto_iva = self.importe*self.alicuota_iva/100 
        self.neto = self.importe+self.monto_iva 
Podemos realizar sumas, restas, multiplicaciones y divisiones con Python. Y podemos almacenar los resultados de nuestras operaciones matemáticas en variables, incluso aquellas que sean atributos de la clase.

Podemos realizar operaciones matemáticas con números: 1+1 y también con variables cuyos valores sean números: variable_1+variable_2

Operadores matemáticos
Para sumar, utilizamos +
Para restar utilizamos –
Para dividir flotantes utilizamos /
Para dividir enteros utilizamos //
Para multiplicar utilizamos *
Para obtener el resto de una división utilizamos %
Para exponenciar utilizamos **


### Dando formato a cadenas de texto
        txt += '\tImporte: $%0.2f | IVA: $%0.2f\n' % (self.importe,
                                                      self.monto_iva) 
¿Haz visto lo difícil de entender que parece este código? Pues ¡Piérdele el miedo! Es mucho más sencillo de lo que parece.

Python nos da la posibilidad de utilizar comodines en nuestras cadenas de texto, para poder reemplezar datos, que necesiten un formato especial.

El comodín es el signo del porcentaje %.

A este comodín, le segurirá un patrón, que identifique el tipo de dato (formato) que queremos darle al dato.

Por ejemplo: %0.2f, está indicando que en ese lugar (en vez del comodín y el patrón), debe ir un número flotante con dos decimales. Es decir que el patrón 0.2f significa número con dos decimales.

Hasta allí, entonces, asignamos comodines y patrones. Pero luego, hay que decirle a Python qué datos debe formatear. Para ello, luego de la cadena de texto, escribimos un comodín % segudio de un espacio, y entre parantésis y separados por coma, las variables que contienen los datos a reemplazar.


Cuando quieres mostrar texto en la pantalla, solo debes escribir print y lo que desees mostrar.

Pueden ser tanto los datos contenidos en una variable (como en nuestro código) o directamente un dato, como en los siguientes ejemplos:

print 25
print "Cadena de texto"
Creación de objetos
# Instanciar clase 
presupuesto = ModeloDePresupuesto()
¿Recuerdas cuando hablamos de la diferencia entre clases y objetos? Decíamos que una clase es un “modelo” que sirve como base para crear un objeto.

Pues bien. Es hora de crear nuestro nuevo objeto: un nuevo presupuesto.

Crear objetos
Para instanciar una clase y crear un nuevo objeto se escribe:

nombre_del_objeto = NombreDeLaClase()
Con lo anterior, hemos iniciado un nuevo objeto que será creado según el modelo NombreDeLaClase.

### #  Método constructor de la clase: __init__
    # Método constructor 
    def __init__(self): 
def __init__(self): es la definición de una función, al igual que todas las anteriores ¿lo notas?

Pero el nombre de la función __init__, Python lo reserva para los métodos constructores.

Un método constructor de una clase, es una función que se ejecuta automáticamente cuando crea un objeto.
Estos métodos son sumamente útiles, cuando (como en nuestro caso), necesitamos automatizar todas las tareas.

Anteriormente, vimos como crear el objeto. Si no hubiésemos generado un método __init__, lo que vimos al comienzo cuando ejecutamos presupuesto.py en la consola, no hubiese sido posible, ya que tendríamos que haberle dicho manualmente a nuestro objeto, que realice cada una de las acciones, por ejemplo:


Pero, el método __init__ nos facilita la vida. Pues allí dentro, os encargamos de llamar a todas las funciones (acciones) en el orden correcto, ahorrándonos mucho tiempo:

 
### ## Llamar función dentro de otra
Para llamar a una función y que ésta, se ejecute en el interior de otra, se utiliza self.nombre_de_la_funcion()