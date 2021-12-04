# ¿Qué es un subsistema en MEE?.

## Definición de sistema.

Un sistema (del latín systēma, y este del griego σύστημα sýstēma 'reunión, conjunto, agregado') es "un objeto complejo cuyas partes o componentes se relacionan con al menos alguno de los demás componentes";1​ ya sea conceptual o material.2​ Todos los sistemas tienen composición, estructura y entorno, pero solo los sistemas materiales tienen mecanismos (o procesos), y solo algunos sistemas materiales tienen figura (forma). (Wikipedia, 2021).

## Definición de subsistema.

Al igual que un sistema, un subsistema es un conjunto de elemento interrelacionados que, en sí mismo, es un sistema, pero a la vez es parte de un sistema superior.

## Los subsistemas de MEE

Son todos los sistemas que en su conjunto incorporan toda funcionalidad necesaria para poder usar MEE para crear videojuegos en 2D. En MEE todos los subsistemas se integrán como [plugins](https://github.com/raratchet/MEE/wiki/Plugins), es decir programas independientes compilados como librerías dinámicas, lo que permite que sean modificados y reemplazados con mayor facilidad.

Los subsistemas que contempla e incorpora MEE son muy variados. Podemos encontrar los siguientes:

* Rendering
* Físicas
* Input
* Audio -> Todavía no está listo.
* Networking ->Todavía no está listo.

Los subsitemas antes listados se les considera [módulos](https://github.com/raratchet/MEE/wiki/M%C3%B3dulos), esto quiere decir que incorporan funcionalidad que se considera básica en un motor de videojuegos 2D. Además exiten los [addons](https://github.com/raratchet/MEE/wiki/AddOns) subsitemas que extienden la funcionalidad del motor aun más allá, por ejemplo:

* Scripting
* Analytics
* Editores visuales
* Etc.

# Subsitemas predeterminados.

Como se explica en [este](https://github.com/raratchet/MEE/wiki/%C2%BFQu%C3%A9-es-MEE%3F) artículo, MEE requiere de Módulos y de lógica de un juego para poder ser un programa completo. Es por lo anterior que junto al motor MEE se incluyen módulos básicos. Estos módulos incorporan funcionalidad básica en cada un de sus ámbitos para poder utilizar MEE. Sus implementaciones y funcionalidades son muy limitadas, pues se espera que el usuario desarrolle sus propias versiones con todo lo que requiere, sin embargo dichos módulos deberían ser suficiente para comenzar a crear juegos sencillos.

# Subsitemas soportados.

A la fecha de edición de este artículo sólo los siguientes subsistemas están soportados en el motor.
* Rendering
* Físicas
* Input

Esto es por falta de tiempo y de experincia, pero el soporte y la flexibilidad debería crecer según pase el tiempo.

Vease la sección planes a futuro para conocer un poco más de lo que se incorporará al motor.

# Planes a futuro.

En el corto plazo se planea extender la funcionalidad soportada para los módulos ya implementados. Además se planea la incorporación del subsistema de Audio.

En el mediano plazo se planea la incorporación del subsistema de Networking.

En el largo plazo se planea una plataforma para poder compartir los diferentes módulos creados por la comunidad.