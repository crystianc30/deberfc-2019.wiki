# Tarea 3
## INVESTIGACIÓN:
### Sistemas de numeración.
Se conoce como un sistema de numeración a un conjunto finito de símbolos que se emplea con algún método para asignarles numerales, o símbolos numéricos, a los números.

* **Conversión de decimal a binario.**

Una vez que tengas el nnúmero decimal que tienes que transformar a binario, deberas comenzar a dividirlo entre 2 todas la veces que sea posible. De esta forma, tus resultados siempre tendran como resto 0 o 1. El resto será 0 cuando el dividendo sea par y será 1 cuando el mismo sea impar.
T e quedará una sucesión conformada por ceros y unos pero ese no será el número binario que corresponde, sino que deberas colocarlos en el orden inverso, es decir, situando como primer cifra al último resultado obtenido y luego los restos desde el último hasta el primero.

  * **EJEMPLOS:**

![imagen3](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen3.png)

**EJERCICIOS.**

![iamgen4](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen4.png)
![imagen5](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen5.png)
* **Conversión de binario a decimal.**

Si tenemos el número binario 1 0 0 0 0 1 1 0 1 1 y queremos saber cuál es si equivalente en la notación decimal, debemos escribir las potencias de dos.
De derecha a izquierda, comenzamos por 2ˆ0, luego 2ˆ1, 2ˆ2, 2ˆ3, etc.
El segundo paso es escribir debajo el número binario colocando cada cifra en el valor corrrespondiente de la potencia de dos. Luego, sumamos solamente las potencias de dos que tienen valor 1, pues las que tienen valor o suman exactamente 0.

* **EJEMPLOS:**

![imagen6](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen6.png)

**EJERCICIOS.**

![iamgen7](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen7.png)

![imagen8](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen8.png)
### Operaciones con números binarios.

* **Suma de números binarios.**

Las posibles combinaciones al sumar dos bits son:
* 0+0=0
* 0+1=1
* 1+0=1
* 1+1=10
 * **EJEMPLO:**

![imagen9](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen9.png)

Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1+1=10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este 1 se lama "Arrastre"). A continuación se suma el acareo a la siguiente columna: 1+0+0=1, y seguimos hasta terminar todas las columnas (exactamente como en decimal).

**EJERCICIOS.**

![imagen10](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen10.png)

![imagen11](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen11.png)

* **Resta de numeros binarios**

El algoritmo de la resta en binario es elmismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es mas sencilla. Los términos que intervienen en la resta se llaman minuendi, sustraendo y diferencia.

Las restas básicas son: 0-0, 1-0 y 1-1.
* 0-0=0
* 1-0=1
* 1-1=0
* 0-1= _**no cabe o se pide préstamo al próximo.**_
La resta 0-1 se resuelve, igual que en el sistema decimal, tomando una unidad prestada de la posición siguiente: 10-1=1 y me llevo 1, lo que equivale a decir en decimal, 2-1=1. Esa unidad prestada debe devolverse, sumandola, a la posición siguiente.
* **EJEMPLO:**

![h](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen112.png)

EJERCICIOS.

![fgag](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen13.png)

* **Producto de números binarios.**
El algoritmo del p´roducto en binario es igual que en números decimales;aunque se lleva a cabo con más sencillez, ya que el 0 multiplicado por cualquier número da 0, y el 1 es el elemento neutro del producto.

* **EJEMPLO:*

Multipliquemos 1 0 1 1 0 por 1 0 0 1

![imagen14](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen14.png)

**EJERCICIOS.**

1. Multipliquemos 1 1 0 1 por 0 0 1

![fge](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen15.png)

2. Multipliquemos 1 0 1 0 1 1 por 1 0 0 0 1

![ghhw](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen16.png)

* **División de números binarios.**
La división en binario es igual a la decimal, la única diferencia es que a la hora de hacer las rectas, dentro de la división, estas deben ser realizados en binario.
* 0/0=0
* 0/1=0
* 1/0=0
* 1/1=1

* **EJEMPLO:**
Vamos a dividir 1 0 0 0 1 0 0 1 0 (247) entre 1 1 0 1 (13).

![fgaggh](https://raw.githubusercontent.com/crystianc30/deberfc-2019/master/imagen17.png)

**BIBLIOGRAFIA:**

_https://educar.doncomos.com/convertir-binario-decimal_

_https://www.yoopit.com/convertir-de-decimal-a-binario_

_http://centros.edu.xunta.es/iesmanuelchamosolamas/electricidade/fotos/numeracion.htm_
















