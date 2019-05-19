                                                # KACHOPO´S

         Durante este ultimo cuatrimestre hemos estado haciendo este programa que consiste en un restaurante
      de comida rápida llamado **Kachopo´s**. En el programa es posible escoger diferentes tipos de menús de cachopos 
      haciendo los cambios personales que gusten así como poder ver la lista de productos seleccionados y con 
      posibilidad de aplicar descuentos al precio final.
       Con este trabajo nuestro objetivo principal era poder aplicar a la práctica todo lo aprendido en la asignatura, 
      poder ver la utilidad del uso de la informática a nuestro uso diario. Así mismo, mejorar con el uso de funciones 
      y punteros para poder hacer una simplificación del código que nos ayude no solo a comprender mejor el código si 
      no con la posibilidad de aplicarlos a otro códigos.

      **CONTENIDO DEL CÓDIGO:**
    En primer lugar hemos introducido las _librerías_: **<string.h>**, para poder usar funciones como strcpy o strcmp 
    para copiar o comparar cadenas, y **<stdlib.h>** para usar la función system para poder cambiar el color de la 
    consola.
    Además hemos definido _constantes_ `#define NUM_COD` que nos permite cambiar el numero de códigos de descuento en 
    todo el programa sin necesidad de ir cambiando esa variable una a una por todo el código.
    
    Siguiendo el orden, hemos declarado _estructuras_ , una para los códigos promocionales , Descuentos, y otra en la 
    que se incluyen todos los elementos del menú, Recibo.
    Tras esto, implementamos las funciones que vamos a usar:
     * INTRO: con esta función que muestra el nombre del restaurante nos evitamos tener que estar poniéndolo en cada 
              cambio de pantalla. `void intro()`. Es una función que no recibe ni devuelve nada.
     * INICIO: esta función saluda al cliente teniendo en cuenta si es la primera vez. `char inicio (int a)`.Recibe el 
              número de iteraciones que lleva el programa.
     * MENINICIO: esta función permite que vuelva a salir el menú al finalizar un pedido sin necesidad de volver a 
                  escribirlo, por eso tampoco recibe ni devuelve nada.`int meninicio ()`.
     * MENU: cuando el usuario escoge la opción 1, aparecerá esta función `void menu (Recibo *x)`. Tras esta función, 
             aparecerán las funciones PRINCIPAL, CARNE, GUARNICION,, EXTRA y BEBIDA. Todas ellas reciben la estructura 
             Recibo, pues guardan en la estructura los elementos seleccionados por el cliente.
     * LISTACOMPRA: 
     * CONTTOT:
     * CODIGOPROM:
     * HISTOTICKET:

