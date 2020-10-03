## Paso a paso

En este repositorio están unas líneas de código que obtienen un archivo json desde WordPress y procesan para mostrarlo en una Aplicación móvil.
Para iniciar desde cero, puedes encontrar aquí el paso a paso: https://dev.1futurista.com/flutter/crear-aplicacion-flutter-con-rest-api-de-wordpress-54-minutos/

## Compatibilidad
Durante la actualización de Flutter 1.17 a 1.22, al parecer hubo incompatibilidad con ListView.separated y ListView.builder (o eso creo), por lo que el código se optó por usar spread en una lista, dentro de una columna. [ver referencia](https://stackoverflow.com/questions/54709124/how-to-spread-a-list-in-dart).

Para reutilizar este código descargalo a tu computadora y al abrirlo ejecuta "**flutter pub get**" en la carpeta raiz, para cargar las dependencias, plugins o extenciones. Si hay problemas, corrigelos antes de intentar hacer pruebas. O puedes simplemente copiar el código que necesites para tu proyecto.


Habrán actualizaciones eventualmente.