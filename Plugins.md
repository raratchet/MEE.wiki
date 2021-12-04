Los plugins son programas externos al motor, compilados como librería dinámica, que contienen su propia lógica. 
> Los plugins pueden tener sus propias dependencias ajenas al motor o al juego. Si elaboras un plugin con dependencias, deberás enlazarlas e incorporarlas.

Existen dos tipos distintos de plugin.
- Módulos: Incorporan funcionalidad básica (subsistemas) para que el motor pueda realizar sus tareas adecuadamente. Tienen requisitos más estrictos, pues deben incorporar una funcionalidad mínima.
- Addons: Extienden la funcionalidad del motor. A diferencia de los módulos no tienen requisitos mínimos en su comportamiento.

Los plugins tienen 6 funciones que sirven para ejecutar código en distintos puntos de la ejecucción del motor (puedes consultar el diagrama de flujo del engine para saber en que punto se encuentra cada una). Dichas funciones son:

- OnInit
- OnLoad
- OnUpdate
- OnPostUdate
- OnDraw
- OnShutdown

De estas funciones OnInit es obligatoria en su implementación. No contener la función dará como resultado un error en la carga del módulo.

OnInit entrega como parámetro un int, que representa el plugin_id que se le fue dado al módulo en su etapa de carga. Este plugin_id puede ser utilizado para realizar diferentes acciones dentro del motor, es recomendable que tu plugin almacene este id cuando le es asignado.

Todos los plugin deben contener un archivo info.yaml. En este archivo se especifican datos como el nombre, la versión y descripción del plugin, asi como su tipo. En este archivo se pueden especificar dependencias a alguna versión específica del motor, así como dependencias a otros plugins, para que el motor pueda corroborar esta información. Si un plugin no está acompañado de su archvo info.yaml el motor lo ignorará durante la fase de carga.