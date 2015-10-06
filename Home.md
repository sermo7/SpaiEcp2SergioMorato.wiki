## DESCRIPCIÓN

***
En la actualidad, cliente ha pedido mejorar el **[proyecto ECP2](https://github.com/miw-upm/SPAI/wiki/Ecp2)**, el cual se recuerda que consta de cuatro clases:

*  **Point**: la maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
*  **User**: la cual almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
*  **DecimalCollection**: la cual maneja una colección de valores decimales de tipo double
*  **Fraction**: la cual maneja fracciones matemáticas

Debido a **petición de cliente**, se requiere mejorar dichas clases. 

***
## PROCEDIMIENTO

Para lograr el objetivo de cliente, partiendo de **DEVELOP** se generarán las ramas "feature" cuya nomenclatura será "**Feature#XX**", siendo _XX_ la mejora correspondiente. En ellas, se incluirá el **método** a mejorar en la clase así como su **test** correspondiente.
Una vez **creada y superados los tests**, dicha rama _Feature#XX_ generada se fusionará con la rama _develop_, la cual **NO SE DEBE MODIFICAR**. 

_Nota_: Es recomendable que cada vez que se realice un _commit_ se añada una descripción que describa por qué se ha hecho el mismo, con el objetivo de comprender mejor los pasos realizados en el proyecto.

***

## MEJORAS
A continuación se muestran las clases a modificar:

* **Point**: Cliente quiere poder modificar las coordenadas y además tener la posibilidad de añadir una tercera coordenada. Es por ello necesario la generación de dos nuevos métodos, que corresponderán a _**Feature#01**_ y _**Feature#02**_. Más información [aquí](https://github.com/sermo7/SpaiEcp2SergioMorato/wiki/Mejoras-de-clase-Point-(Feature%2301-y-Feature%2302)).


* **User**: Cliente necesita tener la posibilidad de mostrar el nombre en mayúsculas y también la posibilidad de poder mostrar el nombre de manera completa, incluyendo los apellidos. Es por ello necesario la generación de dos nuevos métodos, que corresponderán a _**Feature#03**_ y _**Feature#04**_. Más información [aquí](https://github.com/sermo7/SpaiEcp2SergioMorato/wiki/Mejoras-de-clase-User-(Feature%2303-y-Feature%2304)).


* **DecimalColection**: Cliente necesita tener la posibilidad de conocer el menor de la colección de números y también de saber la media de dicha colección. Es por tanto necesaria la creación de dos nuevos métodos, que corresponderán a _**Feature#05**_ y _**Feature#06**_. Más información [aquí](https://github.com/sermo7/SpaiEcp2SergioMorato/wiki/Mejoras-de-DecimalColection-(Feature%2305-y-Feature%2306)).

* **Fraction**: Cliente necesita conocer dentro de esta clase si una fracción es propia y sumar o multiplicar dos fracciones. Es por tanto necesaria la creación de tres métodos, que corresponderán a _**Feature#07**_, _**Feature#08**_ y _**Feature#09**_. Más información [aquí](https://github.com/sermo7/SpaiEcp2SergioMorato/wiki/Mejoras-de-la-clase-Fraction-(Feature%2307,-Feature%2308-y-Feature%2309)).


***
##TICKETS
Los tickets asignados los podéis encontrar [aquí](https://github.com/sermo7/SpaiEcp2SergioMorato/issues).
***
##RECORDATORIO
La rama _develop_ **NO** debe ser modificada. Para cada mejora se generará la _Feature#XX_ correspondiente. 
No olvidéis pasar los tests una vez creados los métodos, y cuando todo esté OK, ¡¡fusionar la rama _Feature#XX_ generada con _develop_!!


***
##CONTACTO
Para cualquier duda sobre el proyecto, me abrís un ticket. Venga vamos a conseguir satisfacer a cliente chicos :)