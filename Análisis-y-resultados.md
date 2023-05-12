# Resultados por escenario

## P1 al P10
Estos escenarios están centrados en las operaciones CRUD de post y de páginas. Tanto en Kraken como en Cypress, todos estos escenarios presentan un fallo común en un paso específico: la creación de un/a post/página. Este problema se debe a que, en la versión 3.41.1 de Ghost, se busca el campo de entrada del título utilizando el valor que tiene en su placeholder, el cual es _Post Title_ para post _Page Title_ para páginas, tal como se puede observar en las imagenes:

![image](https://github.com/santi8194/ghost-grupo-17/assets/17149432/14a028aa-6123-433a-9e31-45521a23c8f4) <br/> 
![image](https://github.com/santi8194/ghost-grupo-17/assets/17149432/057cd7c9-9a30-43f4-826a-9cd01aca3274)

Sin embargo, en la versión 4.44.0 de Ghost, en este campo de entrada el valor del placeholder es de _Post title_ para post _Page title_ para páginas, es decir, con _title_ en minúscula, como se muestra en las imagenes:

![image](https://github.com/santi8194/ghost-grupo-17/assets/17149432/b09f6f2d-2e66-4aa2-af0f-c3ed35b56a23)
![image](https://github.com/santi8194/ghost-grupo-17/assets/17149432/71f629ac-f510-4caa-bee6-d04c3ff52755)

Por lo tanto, las dos APIs de automatización se encontraban en un estado de espera perpetua, ya que estaban buscando un campo de texto con un valor de placeholder que no existía.


## P11 al P15
•	Cypress: los escenarios de creación, actualización y eliminación de TAGS se ejecutaron sin error.
<p>
•	Kraken:  los escenarios de creación, actualización y eliminación de TAGS se ejecutaron con errores puesto que se ha utilizado la búsqueda del botón "save" por el “class” y estos han cambiado con respecto a la nueva versión.

el escenario intenta buscar el boton "save" por "class" y esta ha cambiado
![P13 4 Información tag v4 44 0](https://github.com/santi8194/ghost-grupo-17/assets/123476242/8e0a8b84-9da0-429b-b82d-e1a6bfd3f37a)



•	Los escenarios de cambio de contraseña y deshabilitar usuario, han fallado puesto que la funcionalidad ha cambiado completamente.

el escenario intenta buscar la opción de menu "Staff" y esta no existe
![P14 1 Login v4 44 0](https://github.com/santi8194/ghost-grupo-17/assets/123476242/d53ba5e8-43bf-46ed-9d2e-569e98393099)

## P16 al P20
Las pruebas de los escenarios P16 a P20 fallaron por 2 razones principalmente, tanto en Cypress como en Kraken. La primera es porque en la versión 4.44.0 ya no existe una pestaña llamada *Staff* para administrar los participantes en  la elaboración de la página web, ahora esta sección se llama *Members* (Las APIs de automatización no encuentran la sección) y cumplen con las mismas funcionalidades.

![Ejemplo falla 1](https://github.com/santi8194/ghost-grupo-17/assets/124003683/1cd359b9-f290-479b-a810-3397d2c235f1)

La segunda razón por la que fallaron las pruebas (en especial de P18 a P20) es porque la gestión de las URL del sitio que se está creando ya no se manejan desde la sección *Design*, ahora esta sección es para configurar aspectos estéticos de la página. La gestión de URLs se realiza desde una sección llamada *Navigator* que se encuentra dentro de *Settings* (Las APIs de automatización entran a la sección equivocada).

![Ejemplo falla 2](https://github.com/santi8194/ghost-grupo-17/assets/124003683/ffaea708-35d2-4e52-9d66-5010a3932487)
