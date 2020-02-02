# París Metro

## Introducción

En el siguiente documento se puede ver el resultado y las decisiones tomadas al realizar el Taller 1: Progressive Web Apps (PWA), al inicio se presenta el resultado generado por Google Lighthouse, luego se explica las herramientas que se implementaron y por último el resumen del reporte generado por Google Lighthouse después de realizar todas las modificaciones.

## Primer Reporte de la Aplicación 

A continuación, se presenta el reporte generado por Google Lighthouse:

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/1.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/2.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/3.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/4.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/5.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/6.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/7.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/8.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/9.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/10.png)

https://github.com/dtmaciasca/atm-aspectos/blob/master/Report_Viewer_PWA_Version1.pdf

## Herramientas que se implementaron.

* **Glitch**: Es una herramienta para crear aplicaciones web, donde se puede desarrollar sin necesidad de instalar nada en el ordenador. Se importo el repositorio de github en Glitch y se trabajo desde allí. Se utilizo Glitch porque es una herramienta muy fácil de usar, esta compila y despliega el código a medida que uno le va realizando cambios. También, deja el aplicativo desplegado para poderlo compartir, ya sea solo el aplicativo o el código fuente. (Punto F6)

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/11.png)

Link del aplicativo: https://glitch.com/~dtmaciasca-pwa

* **Workbox**: Es una librería para trabajar de una manera más simple con el precache, el cache en tiempo e ejecución, entre otros. Con Workbox se registro el Service Worker, se uso para guardar el precache de la página, donde almacena todos los archivos estáticos para poder generar la App Shell del aplicativo. También se utilizo para guardar en el cache storage la respuesta del servicio Rest que utiliza el aplicativo, entonces cada vez que se consuma el servicio rest (https://api-ratp.pierre-grimaud.fr/v3/schedules/), este guarda la dirección del servicio que se esta consultado y los datos que retorna. Se utilizo workbox, porque este ayuda a simplificar la creación y el uso del service worker. (Puntos F3 y F4).

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/22.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/21.png)

* **IndexedDB**: Se utilizo para almacenar los datos de forma persisten en el navegador. Se uso para guardar las preferencias del usuario en cache, cada vez que el usuario agregue una nueva estación esta va y guarda los datos en cache, para que cuando se actualice el aplicativo se sigan viendo los seleccionados, ya sea que este online o offline. Este guarda la información con una clave, para que cuando se requiera acceder específicamente a ellos sea por ella, la clave no se puede repetir por lo que se definió como clave la key del rest. Esto se realizo en el archivo app.js (Puntos F1 y F2).

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/20.png)

* Se agrego la configuración necesaria para integrar nativamente la aplicación con iPhone y Android. (Punto F5).

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/23.png)

## Reporte final

Se realizo el reporte de Google Lighthouse con la versión final del aplicativo:

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/12.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/13.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/14.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/15.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/16.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/17.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/18.png)
![](https://github.com/dtmaciasca/atm-aspectos/blob/master/19.png)

https://github.com/dtmaciasca/atm-aspectos/blob/master/Report_Viewer_PWA_VersionFinal.pdf
