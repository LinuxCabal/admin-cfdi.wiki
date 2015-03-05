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
   selecciona **develop** como la rama destino en el repositorio
   en LinuxCabal,
   incluye una breve descripción del para qué o porqué de tu
   solicitud.
