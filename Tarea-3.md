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