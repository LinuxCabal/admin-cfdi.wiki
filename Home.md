Bienvenido(a) al wiki de admin-cfdi

# Cómo colaborar en este proyecto

1. Haz un fork del repositorio a tu cuenta en github
1. Clona a tu PC o laptop el repositorio de tu cuenta

     git clone git@github.com:tucuenta/admin-cfdi.git

1. Crea una rama a partir de la rama develop:

     git checkout -b tema develop

1. Trabaja en resolver algún bug o crear una nueva funcionalidad,
   procura que el diff de cada commit pueda ser entendido por los
   demás.  Si hay más de algún cambio, haz un commit para cada uno.
1. Prueba tus cambios
1. Cuando estén listos, empuja tu rama hacia tu repositorio:

     git push origina tema

1. Desde github, haz clic en el botón **Create Pull Request**,
   incluye una breve descripción del para qué o porqué de tu
   solicitud.

# Enlaces

https://pad.riseup.net/p/pythoncabal

https://www.youtube.com/watch?v=C3n0zMTtbEQ

http://linuxmanr4.com/2015/01/20/descargar-los-xml-del-sat-de-una-manera-mas-sencilla/

http://blog.facturalibre.net/stories/admin-cfdi2.html

Ideas para la aplicación:

1. Apegarse a PEP8 en la generación de código nuevo (\url{http://recursospython.com/pep8es.pdf)}
1. No refactorizar hasta que haya pruebas
1. Migración del readme a RST
1. Definir estructura de la documentación
1. Hacer que las funcionalidades puedan invocarse desde línea de comandos para poder hacer scripting
1. Agregar la validacion XML<->PDF
1. Evitar que se guarden los datos de CIEC  y conexión al correo en texto plano