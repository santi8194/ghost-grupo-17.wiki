# Resultados por escenario

## P01 al P10
Estos escenarios están centrados en las operaciones CRUD de post y de páginas. Tanto en Kraken como en Cypress, todos estos escenarios presentan un fallo común en un paso específico: la creación de un/a post/página. Este problema se debe a que, en la versión 3.41.1 de Ghost, se busca el campo de entrada del título utilizando el valor que tiene en su placeholder, el cual es _Post Title_ para post _Page Title_ para páginas, tal como se puede observar en las imagenes:

![image](https://github.com/santi8194/ghost-grupo-17/assets/17149432/b22c8f5d-5c7a-483b-a5ab-f5577f48d38b)
![image](https://github.com/santi8194/ghost-grupo-17/assets/17149432/19230962-efb6-4c39-bc98-00ad26f18f62)

Sin embargo, en la versión 4.44.0 de Ghost, en este campo de entrada el valor del placeholder es de _Post title_ para post _Page title_ para páginas, es decir, con _title_ en minúscula, como se muestra en las imagenes:

![page title 3 41](https://github.com/santi8194/ghost-grupo-17/assets/17149432/e30a74ea-2ddb-4346-906b-242b737e65f0)
![post title 3 41](https://github.com/santi8194/ghost-grupo-17/assets/17149432/1d1e9bf0-50e8-4802-996d-aab94c30e93f)


Por lo tanto, las dos APIs de automatización se encontraban en un estado de espera perpetua, ya que estaban buscando un campo de texto con un valor de placeholder que no existía.


## P11 al P15
### Cypress 
Los escenarios de creación, actualización y eliminación de TAGS se ejecutaron sin error.

### Kraken

* Los escenarios de creación, actualización y eliminación de TAGS se ejecutaron con errores puesto que se ha utilizado la búsqueda del botón "Save" por el “class” y estos han cambiado con respecto a la nueva versión.

![Error](https://github.com/santi8194/ghost-grupo-17/assets/123476242/9602f54a-7278-466a-9735-c428a8033cf2)

* Los escenarios de cambio de contraseña y deshabilitar usuario, han fallado puesto que la funcionalidad ha cambiado completamente. El escenario intenta buscar la opción de menu "Staff" y esta no existe

![Autenticación](https://github.com/santi8194/ghost-grupo-17/assets/123476242/80427416-ca95-4f8d-b249-c6382603c260)


## P16 al P20
Las pruebas de los escenarios P16 a P20 fallaron por 2 razones principalmente, tanto en Cypress como en Kraken. La primera es porque en la versión 4.44.0 ya no existe una pestaña llamada *Staff* para administrar los participantes en  la elaboración de la página web, ahora esta sección se llama *Members* (Las APIs de automatización no encuentran la sección) y cumplen con las mismas funcionalidades.

![Ejemplo falla 1](https://github.com/santi8194/ghost-grupo-17/assets/124003683/1cd359b9-f290-479b-a810-3397d2c235f1)

La segunda razón por la que fallaron las pruebas (en especial de P18 a P20) es porque la gestión de las URL del sitio que se está creando ya no se manejan desde la sección *Design*, ahora esta sección es para configurar aspectos estéticos de la página. La gestión de URLs se realiza desde una sección llamada *Navigator* que se encuentra dentro de *Settings* (Las APIs de automatización entran a la sección equivocada).

![Ejemplo falla 2](https://github.com/santi8194/ghost-grupo-17/assets/124003683/ffaea708-35d2-4e52-9d66-5010a3932487)

# Análisis

* Un cambio tan pequeño como sustituir una letra mayúscula por una minúscula puede afectar todo un escenario de pruebas, e incluso varios. Por lo tanto, las pruebas que dependen de la interfaz de usuario son muy suceptibles a los cambios.

* El fallo en la mayoría de escenarios nos demuestra que si hubo varios cambios en la interfaz de usuario, pero también hubo cambios a nivel funcional, ya que en la v3.41.1, Ghost se encarga de crear un usuario por defecto, mientras que en la v4.44.0 este usuario no es creado. 

* Aunque no fueron muchos, también se presentaron cambios en la distribución de funcionalidades, en la interfaz, por ejemplo en la v3.41.1 la modificación de los links de navegación del sitio se hacen en la pestaña _Design_, pero en la v4.44.0 esto mismo se hace en la sección _Navigator_ de la sección _Settings_.
