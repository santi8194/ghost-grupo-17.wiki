# Resultados por escenario

## P1 al P5
Al correr los escenarios P1 la P5 en la nueva versión de Ghost 4.44.0, todos fallaron tanto en Cypress como en Kraken en un mismo paso.

## P11 al P15
•	Cypress: los escenarios de creación, actualización y eliminación de TAGS se ejecutaron sin error
<p>
•	Kraken: los escenarios de creación, actualización y eliminación de TAGS se ejecutaron con errores puesto que no se contaba con nombre en el botón salvar y se ha utilizado los estilos para el JavaScript y este ha cambiado con respecto a la nueva versión

el esencario intenta buscar el boton "save" por "class" y esta ha cambiado
![P13 4 Información tag v4 44 0](https://github.com/santi8194/ghost-grupo-17/assets/123476242/8e0a8b84-9da0-429b-b82d-e1a6bfd3f37a)



•	Los escenarios de cambio de contraseña y deshabilitar usuario, han fallado puesto que la funcionalidad ha cambiado completamente.

el esencario intenta buscar la opción de menu "Staff" y esta no existe
![P14 1 Login v4 44 0](https://github.com/santi8194/ghost-grupo-17/assets/123476242/d53ba5e8-43bf-46ed-9d2e-569e98393099)
