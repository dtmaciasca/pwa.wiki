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

* **Glitch**: Es una herramienta para crear aplicaciones web, donde se puede desarrollar sin necesidad de instalar nada en el ordenador. Se importo el repositorio de github en Glitch y se trabajo desde allí. Se utilizo Glitch porque es una herramienta muy fácil de usar, esta compila y despliega el código a medida que uno le va realizando cambios. También, deja deja el aplicativo expuesto para poderlo compartir, ya sea solo el aplicativo o el código fuente. 

![](https://github.com/dtmaciasca/atm-aspectos/blob/master/11.png)

Link del aplicativo: https://glitch.com/~dtmaciasca-pwa

* **Workbox**: Es una librería para trabajar de una manera más simple con el precache, el cache en tiempo e ejecución, entre otros. Con Workbox se registro el Service Worker y se guarda en cache la App Shell del aplicativo. El aplicativo consume un servicio Rest para consultar los horarios del metro, entonces con workbox se guarda en el cache storage cada vez que se consulte el servicio rest, este guarda la dirección que se esta consultado y los datos que retorna. Se utilizo workbox, porque este ayuda a simplificar la creación y el uso del service worker.

* **IndexedDB**: Se utiliza para almacenar los datos de forma persisten en el navegador. Se utilizo para guardar las preferencias del usuario en cache, cada vez que el usuario agregue una nueva estación esta va y guarda los datos cache, para que cuando se actualice el aplicativo se sigan viendo los 


