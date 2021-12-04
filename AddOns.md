> Antes de empezar: La creación de módulos es un tema más avanzado por lo que es importante que tengas un buen nivel en programación con C++. 

# AddOns
En esta página se explica qué es y cómo funcionan y se elabora un 
addon para MEE.

> **Aviso:** Los addons están pensados para gente que ya tiene un nivel
intermedio o superior en programación y en C++, por lo que no es recomendado
para principiantes.

## Entendiendo que es un Addon.

Un Addon es un tipo de ~~plugin~~ para MEE que añade extiende la funcionalidad básica del motor. No están limitados por lo que el motor puede realizar, al ser un programa independiente puede incorporar lógica muy compleja sin interferir con el motor. Pueden utilizar los métodos de enlazamiento dinámico proporcionados por MEE para evitar que los juegos que los incorporen tengan dependecias fuertes. 

> **Algunos ejemplos son:** 
>- Incorporación de un sistema de scripting.
>- Sistemas de multijuagor
>- Etc.



## Comunicación motor <-> Addon

MEE propociona varios *header files*, que proporcionan herramientas para enlazar y utilizar funciones del motor. Un Addon a diferencia de un Módulo no tiene requerimientos mínimos por lo que su implementación es mucho más flexible.

## Entendiendo las etapas.

Los addons tienen 6 funciones que sirven para ejecutar código en distintos puntos de la ejecucción del motor (puedes consultar el diagrama de flujo del engine para saber en que punto se encuentra cada una). Dichas funciones son:

OnInit
OnLoad
OnUpdate
OnPostUdate
OnDraw
OnShutdown
De estas funciones OnInit es obligatoria en su implementación. No contener la función dará como resultado un error en la carga del módulo.

OnInit entrega como parámetro un int, que representa el plugin_id que se le fue dado al addon en su etapa de carga.

>**Aviso:** Sin la presencia del archivo info.yaml el Addon no podrá ser cargado,
y el motor lo ignorará.

