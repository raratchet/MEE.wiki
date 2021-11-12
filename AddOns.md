En progreso...
:(

> Antes de empezar: La creación de módulos es un tema más avanzado por lo que es importante que tengas un buen nivel en programación con C++. 

# AddOns
En esta página se explica qué es y cómo funcionan y se elabora un 
addon para MEE.

> **Aviso:** Los addons están pensados para gente que ya tiene un nivel
intermedio o superior en programación y en C++, por lo que no es recomendado
para principiantes.

## Entendiendo que es un módulo.

Un módulo es un tipo de ~~plugin~~ para MEE que añade funcionalidad al motor. No están limitados por lo que el motor puede realizar, al ser un programa independiente puede incorporar lógica muy compleja sin interferir con el motor 

> **Algunos ejemplos son:** 
>- Incorporación de un sistema de scripting.



## Comunicación motor <-> módulo

MEE propociona varios *header files*, uno para cada subsitema, que existen a manera de interfaz entre un módulo 
y el motor. En estos archivos se encuentran contenidos las firmas para todas las funciones
que el motor considera para dicho subsistema.
> **Nota:** No todas las funciones en los *header files* se consideran
 indispensables para el motor. Esto último se encuentra indicado en cada función.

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

>**Aviso:** Sin la presencia del archivo info.yaml el módulo no podrá ser cargado,
y el motor lo ignorará.

