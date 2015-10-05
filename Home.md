## DESCRIPCIÓN

***
En la actualidad, cliente ha pedido mejorar el **[proyecto ECP2](https://github.com/miw-upm/SPAI/wiki/Ecp2)**, el cual se recuerda que consta de cuatro clases:

*  **Point**: la maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
*  **User**: la cual almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
*  **DecimalCollection**: la cual maneja una colección de valores decimales de tipo double
*  **Fraction**: la cual maneja fracciones matemáticas

Debido a **petición de cliente**, se requiere mejorar dichas clases. Para ello se generarán, partiendo de **DEVELOP** las ramas "feature" que correspondan, cuya nomenclatura será "**Feature#XX**", siendo _XX_ la mejora correspondiente. En ellas, se incluirá el **método** a mejorar en la clase así como su **test** correspondiente.
Una vez **creada y superados los tests**, dicha rama _Feature#XX_ se fusionará con la rama _develop_.
 A continuación se muestran las clases a modificar:

* **Point**: Cliente quiere poder modificar las coordenadas y además tener la posibilidad de añadir una tercera coordenada. Es por ello necesario la generación de dos nuevos métodos:
   1. Un método llamado _`modifyPoint(int x, int y)`_ en el cual sea posible **modificar** las coordenadas actuales. Por ejemplo, si el punto actual es _(2,3)_ y se pasan los valores _(3,2)_, el punto pasa a ser _(3,2)_. Dicho método corresponde a _**Feature#01**_ junto a su correspondiente test.
   2. Un método llamado _`thirdPoint(int x, int y, int z)`_ en el cual sea posible **introducir tres coordenadas**. Dicho método corresponde a _**Feature#02**_ junto a su correspondiente test.

* **User**: Cliente necesita tener la posibilidad de mostrar el nombre en mayúsculas y también la posibilidad de poder mostrar el nombre de manera completa, incluyendo los apellidos. Es por ello necesario la generación de estos dos nuevos métodos:
   1. _`upperName()`_ el cual devuelva el nombre del usuario en **mayúsculas**. Es decir, si el nombre del usuario es _Sergio_, que devuelva _SERGIO_. Dicho método corresponde a _**Feature#03**_ junto a su correspondiente test.
   2. _`completeName()`_ el cual devuelva el **nombre completo** del usuario. Es decir, si el usuario tiene como nombre _Sergio_ y como nombre de familia _Morato_, que devuelva _Sergio Morato_. Dicho método corresponde a _**Feature#04**_ junto a su correspondiente test.

* **DecimalColection**: Cliente necesita tener la posibilidad de conocer el menor de la colección de números y también de saber la media de dicha colección. Es por tanto necesaria la creación de los métodos:
   1. _`less()`_ el cual **devuelva el menor número** de una colección. Dicho método corresponde a _**Feature#05**_ junto a su correspondiente test.
   2. _`media()`_ el cual **devuelva la media** de una colección. Dicho método corresponde a _**Feature#06**_ junto a su correspondiente test.

* **Fraction**: Cliente necesita conocer dentro de esta clase si una fracción es propia y sumar o multiplicar dos fracciones. Para ello esnecesario añadir los siguientes métodos a la clase:
   1. _`isProper(Fraction fraction)`_ el cual **devuelva si la fracción es propia o no** en forma de booleano. Las fracciones propias son aquellas cuyo numerador es menor que el denominador, y las fracciones impropias el resto. Dicho método corresponde a _**Feature#07**_ junto a su correspondiente test.
   2. _`sum(Fraction fraction)`_ el cual **devuelva la suma de la fracción actual más la pasada por parámetro**. Dicho método corresponde a _**Feature#08**_ junto a su correspondiente test.
   3. _`mult(Fraction fraction)`_ el cual **devuelva el valor que resulte al multiplicar la fracción actual más la pasada por parámetro**. Dicho método corresponde a _**Feature#09**_ junto a su correspondiente test.

***
##TICKETS
Los tickets asignados los podéis encontrar [aquí](https://github.com/sermo7/SpaiEcp2SergioMorato/issues)
***
##RECORDATORIO
No olvidéis pasar los tests una vez creados los métodos, y cuando todo esté OK, fusionar la rama _Feature#XX_ generada con _develop_!!
***
##CONTACTO
Para cualquier duda sobre el proyecto, me abrís un ticket. Venga vamos a conseguir satisfacer a cliente chicos :)
