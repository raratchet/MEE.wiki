# ¿Qué es un Log?

En informática, se usa el término registro, log o historial de log para referirse a la grabación secuencial en un archivo o en una base de datos de todos los acontecimientos (eventos o acciones) que afectan a un proceso particular (aplicación, actividad de una red informática, etc.). De esta forma constituye una evidencia del comportamiento del sistema.

Los Logs, que nos explican el comportamiento de nuestros sistemas o programas, suelen escribirse en ficheros. Aunque más adelante pueden ser examinados, estos archivos por sí solos no nos permitirán detectar si se ha producido un error.

# MEE y su sistema de Logging.

MEE no tiene como requisito que un Juego o Plugin incorporé un sistema de logging, pero si el usuario lo considera pertinente lo puede hacer. MEE pone a disposición de los usuarios el sistema de logging que incorporá. Su funcionalidad es limitada para entornos externos a los del motor, pero se facilita su uso a través de fachadas. Si se desea usar el sistema de logging completo es necesario incorporar la dependencia adecuada.

# Usando el sistema de logging de MEE

El sistema de logging que incorpora MEE es [easyloggingcpp](https://github.com/amrayn/easyloggingpp), es una librería sumamente flexible, pero su uso no se explica en este artículo.

Si lo que deseas es usar el sistema de logging de manera sencilla lo puedes hacer a través de la fachada que incorpora MEE [MEE_LOGGING](http://meedocs.raratchet.me/_m_e_e___logging_8h_source.html).

> Nota: Toma encuenta que las funciones fachada solo pueden ser usadas por funciones en el contexto es decir, llamadas desde un Juego, o en el caso de un Plugin de funciones que estén enlazadas con el motor.