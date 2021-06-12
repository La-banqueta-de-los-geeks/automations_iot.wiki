Welcome to the automations_iot wiki!

Hi! El proyecto automatitions iot nacio del interes de la administración de dispositivos de manera remota atraves de internet (IOT things). El proyecto consiste en crear un sitio administrador que se encargue de guardar los siguientes recursos:
* Users
* Organizations
* Devices
* DevicePorts
* PortValues
* Tokens

Diagrama de entidad - relación

El core del proyecto esta hecho en ruby on rails. Para empezar a ocupar el proyecto se debe registrar un usuario owner que tendra una organización para empezar a crear el grupo de trabajo.

Cada organización tendra una N cantidad de devices que son los dispositivos como rapsberry, estos se almacenan en la tabla llamada "devices". Cada una tiene N cantidad de puertos que se almacenan en la tabla "device ports" donde cada que se ejecute un update se enviada la data a un channel de redis. 

La idea es que cada puerto tenga un listado de opciones, cada que se elija una opción enviar el payload al endpoint que corresponda para que rails envie la data al channel de redis. Estas opciones se guardar en la tabla de "port values".

Cuando se cree una organización, devices, user se asociara de manera interna un token al registro. Dependiendo del namespaces que se desee acceder se espera el token que según corresponda. Para detalles tecnicos se cuenta con la documentación de swagger en el proyecto de 'IOT administration'
