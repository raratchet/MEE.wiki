El flujo de MEE contiene varias fases, y según lo que se esté realizando proporciona funciones para realizar acciones en cada punto del pipeline.
En este artículo se habla del flujo del motor, funciones del pipeline y acceso a sistemas del motor.

## Flujo general del motor.
El flujo general del motor consta de 4 fases:
- Inicialización: Durante esta etapa se incializan todos los subsitemas del motor. Esto quiere decir que es durante esta etapa que sucede el enlazamiento dinámico de las funciones en los módulos. 
- Carga: Durante esta etapa se cargan los recursos adicionales que necesiten los subsistemas del motor. En esta etapa existe la garantía de que todos los subsistemas se inicializaron con éxito.
- Main Loop: Tiene que ver más con el ciclo principal del juego y ocurre tantas veces por segundo como esté establecido en el TimeManager. Se divide en dos elementos: __-Update__ donde cada iteración se actualizan la escena activa con todos sus Updatable Component __-Draw__ donde se dibuja la escena activa con todos Drawable Elements.  
- Destrucción: Es la fase donde destruyen y desconectan todos los módulos y se limpia la memoria en caso de ser  necesario. Se llama cuando el Main Loop termina.

![](http://meedocs.raratchet.me/Diagramas/MEG_FLUJO.PNG)

## Flujo para MEG.

Modular Engine Game en su base comparte el mismo flujo pues utiliza al MEE para correr un juego. MEG simplifica el uso de MEE a través de la inclusión de una clase fachada llamada Game. Dicha clase proporciona los métodos necesarios para interactuar con MEE sin tener que preocuparse de elementos como apuntadores. Dicho lo anterior el pipeline de MEE queda oculto para MEG y solo  puede  añadir elementos a través de los Behaviours que posea en cada escena.



## Flujo para Plugins.

Plugins engloba a los Módulos y los Addon. Puedes leer más sobre estos [aquí](https://github.com/raratchet/MEE/wiki/Plugins)

Los plugins son programas externos que enlazan dinámica al motor.

Su flujo comienza en la etapa de inicialización. Durante esta étapa se enlazan y se llama a su función OnInit.

Los plugins tienen 6 funciones que sirven para ejecutar código en distintos puntos de la ejecucción del motor (puedes consultar el diagrama de flujo del engine para saber en que punto se encuentra cada una). Dichas funciones son:

- OnInit
- OnLoad
- OnUpdate
- OnPostUdate
- OnDraw
- OnShutdown

Según sea el caso [Módulo](https://github.com/raratchet/MEE/wiki/M%C3%B3dulos) o [Addon](https://github.com/raratchet/MEE/wiki/AddOns) un plugin puede tener distintos requerimientos. Es recomendable ir a sus artículos para conocer sus diferencias.

## Rompiendo el flujo (Custom functions)

La naturaleza de C++ permite romper el flujo del motor con threads o callbacks que no estén administradas por MEE si uno lo desea, pero esto **NO ES RECOMENDABLE**.

En caso de [Plugins](https://github.com/raratchet/MEE/wiki/Plugins) MEE proporciona [Custom Functions](https://github.com/raratchet/MEE/wiki/Custom-Functions-y-Custom-Paramaters), que son una serie de estructuras que envuelven cualquier tipo de función para que estas pasen a estar administradas por el motor MEE. Te recomiendo leer su artículo para conocer un poco más. 