# ¿Qué es una custom function?

> Las custom functions no han sido habilitadas por lo que no esta información puede estar desactualizada.

Las custom functions es una herramienta que proporciona MEE para facilitar la incorporación de multiples funciones en plugins. Tienen como objetivo ser llamadas a funciones en un plugin que se encuentra enlazado dinámicamente, para evitar que el usuario de la función tenga una dependencia dura al plugin que contiene la función. Su implemetación es parecida a lo que hacen lenguajes de scripting como lua, pues se utilizan como variables almacenadas dentro de una tabla.

# ¿Qué es un custom parameters?

Los custom paramenters son una herramienta que proporciona MEE para facilitar el paso de parametros en funciones enlazadas dinámicamente. Permiten pasar cualquier tipo y número de parámetros en forma de lista. Los paramtro se acceden por nombre y deben ser casteados. Contiene métodos para castear los parametros al tipo deaseado, y realizan una verificación para corrobar que el tipo al que se casteo el dato es correcto. Son utilizados en mútiples funciones dentro de las interfaces de módulos de MEE, para ser flexible con la cantidad de datos que proporciona a cada función. No todos los módulos requieren tanta información para llevar a cabo su tarea, y pasar los parámetros de esta forma genera código más limpio y menos propenso a errores.

> Nota: Si utilizas custom parameters debes ser claro en tu documentación los datos que estas pasando, pues aunque la función objetivo no los utilice se empaquetan para su uso.