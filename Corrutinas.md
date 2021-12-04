> Debido a multiples problemas las corrutinas todavía no se encuentran implementadas en la versión actual del engine. Puedes revisar la rama de [corrutinas](https://github.com/raratchet/MEE/tree/Corutines) para conocer del progreso.

# ¿Qué son las corrutinas?

En un programa, una corrutina es una unidad de tratamiento semejante a una subrutina, con la diferencia de que, mientras que la salida de una subrutina pone fin a esta, la salida de una corrutina puede ser el resultado de una suspensión de su tratamiento hasta que se le indique retomar su ejecución (multitarea cooperativa). La suspensión de la corrutina y su reanudación pueden ir acompañadas de una transmisión de datos. (Wikipedia, 2021).

En palabras más simples y tal y como funcionan en MEE. Son funciones que permiten suspender su ejecucción y esperar a que se les retome, ya sea que se les vuelva a llamar, se cumpla una condición, o pase una ~x~ cantidad de tiempo.

Pueden ser llamadas desde cualquier Behaviour que esté en una escena activa de un [MEG](https://github.com/raratchet/MEE/wiki/Modular-Engine-Game), o desde una función de un plugin que esté enlazada al motor.

# Uso