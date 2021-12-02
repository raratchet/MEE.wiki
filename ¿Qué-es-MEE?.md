# ¿Qué es MEE?

MEE o Modular Educational Engine es un motor de videojuegos 2D elaborado de forma modular. Su diseño modular permite reemplazar los distintos elementos que lo componen de forma sencilla, sin la necesidad de recompilar el proyecto, o tener dependecias adicionales.

Cada uno de los subsistemas que componen al motor existen como programas independientes. Dichos programas se integran al motor como [módulos](https://github.com/raratchet/MEE/wiki/M%C3%B3dulos) utilizando las interfaces que MEE proporciona. MEE enlaza dinámicamente todas las partes para conformar un programa o juego completo.

Por si solo MEE no es un motor completo El funcionamiento de MEE como motor de videojuedos completo depende de la interación de tres elemetos fundamentales. Módulos - Motor - Juego. 
> Los Módulos incorporan la funcionalidad. Ej: Dibujar en pantalla o manejar el input. El Motor incorpora herramientas, convenciones y revisa el correcto funcionamiento de las partes. El Juego incorpora la lógica que hace a un juego.

En este caso MEE hace la función de Motor. Es el mediador de las partes y como se indica arriba incorpora herramientas, convenciones y revisa el correcto funcionamiento de las partes.

*Diagrama las tres partes de MEE *

# Conceptos que debes tener claros para entender MEE

## ¿Qué son las interfaces?

Obviamente por interfaces nos referimos en el contexto de programación.

* Segun wikipedia: En programación orientada a objetos, una interfaz (también llamada protocolo) es un medio común para que los objetos no relacionados se comuniquen entre sí. Estas son definiciones de métodos y valores sobre los cuales los objetos están de acuerdo para cooperar.

Las interfaces en MEE se utilizan para proporcionar un medio de comunicación para dos programas independientes. En el caso de los módulos se utilizan para que estos pueden acceder a las funciones del motor y enlazar sus funciones propias a las del motor. De esta manera el Motor puede realizar llamadas agnostícas y llamar a la función correcta en el módulo correcto.

*Diagrama Llamadas de función MEE - Módulo*

## ¿Qué es un módulo?
Puedes consultar qué es un módulo en este [artículo](https://github.com/raratchet/MEE/wiki/M%C3%B3dulos).

