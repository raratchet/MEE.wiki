## Instalando el proyecto
Esta guía es para poder instalar el proyecto y poder compilar el engine.
## Pre-requisitos
> Nota: Actualmente el proyecto solo está soportador en windows.

Es importante tener instalando un compilador de C++ para poder compilar el proyecto.

> Este proyecto esta probado en VisualStudio 2019, sin embargo el premake tiene soporte para otros IDEs.

## Premake
Este proyecto utiliza premake5 para generar os distintos proyectos que incluye.
> Premake ya se encuentra dentro del repositorio por lo que no es necesario que lo descargues. 

Si ya tienes experiencia con premake5 puedes comenzar a trabajar clonando el repositorio y generando el proyecto.

Si no tienes experincia con premake5 te recomiendo que visites [esta](https://premake.github.io/docs/Using-Premake) página para conocer un poco
más. En dicha página podrás encontrar cómo generar proyectos y los IDEs soportados por premake5.
 
## Clonar el repositorio
Para clonar un repositorio es necesario tener una herramienta de git. 
- Da click [aquí](https://git-scm.com/downloads) para ir a descargar git.

Existen herramientas visuales que te evitan tener que abrir la terminal. Como:
- [GitHub Desktop](https://desktop.github.com/)

Sin embargo para fines prácticos de está guía sólo nos centraremos en la versión de termianl.

Si ya tienes instalo git, puedes crear un carpeta donde quieras que se almacené el proyecto, y abrir una instancia de la terminal que apunte a dicha carpeta.
Si no sabes como hacer esto te recomiendo buscar un tutorial básico sobre la terminal.
> Una forma de hacer esto en windows es abrir la carpeta deaseada y escribir cmd en la barra de dirección de la carpeta y dar enter.

Un vez tienes lista la terminal puedes copiar el siguiente comando en tu terminal.
```
git clone https://github.com/raratchet/MEE.git
```
Al correr dicho comando debería descargar todo el proyeto, y estás listo para el siguiente paso.

## Generar el proyecto
Para generar el proyecto debes abrir una terminal el la carpeta del proyecto (donde se encuentra el archivo premake5.exe).
Y correr el comando para generar el proyecto. Por ejemplo si tienes VisualStudio 2019 el comando es:
```
premake5.exe vs2019
```
Estos comandos los pruedes revisar en la página de [premake](https://premake.github.io/docs/Using-Premake).

Una vez termine tienes tu proyecto listo para usarse y compilarse.

> Aviso: Debido a un error dentro del archivo premake5 no las dependencias no se copian automáticamente a la carpeta de salida
por lo que es necesario que una vez compiles todos los proyectos corras los scripts -copy_dependencies.bat -copy_module_infoyaml.bat -copy_assets_to_directory.bat
No hacerlo te causará errores al correr el proyecto.

> Nota: Si estas usando visual studio es importante que cambies el proyecto de el directorio de trabajo del proyecto EngineTest a $(OutDir), de lo no hacerlo el proyecto no podrá encontrar la carpeta de plugins.
>> Para cambiarlo puedes dar click derecho sobre el proyecto y entrar a propiedades después en propiedades de configuración -> Avanzado -> Directorio de trabajo.

> Si no te corré el proyecto desde visual studio revisa que el proyecto de inicio sea EngineTest.

## Misión cumplida
Listo tienes MEE listo para ser usado.