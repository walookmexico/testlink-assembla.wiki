# Integración de Assembla en Testlink

## Configuración de Assembla como gestor de defectos en Testlink

La configuración de la integración de Assembla como gestor de defectos en Testlink se realiza  siguiendo los siguientes pasos:

1-En la página principal teniendo un proyecto existente seleccionado dar clic sobre la opción **Gestión del Gestor de Defectos**.
![](http://69.46.5.164/imagenes_publicas/t01.png)
2-Dar clic en el botón **Crear** para agregar un gestor de defectos.
![](http://69.46.5.164/imagenes_publicas/t02.png)
3-Se  mostrará un formulario para agregar el gestor, ingresar un nombre y seleccionar el tipo “assembla (interface:rest)”.
![](http://69.46.5.164/imagenes_publicas/t04.png)
4-En el campo de configuración es necesario  ingresar las llaves de usuario **api_key, api_key_secret** (las cuales se obtienen consultando los datos de la cuenta de usuario en Assembla) y **nombre del proyecto** con una estructura específica, para esto realizamos lo siguiente:

4.1.Dar clic en el enlace **Mostrar ejemplo de configuración** (se mostrara el contenido del campo Ejemplo de configuración)
![](http://69.46.5.164/imagenes_publicas/t05.png)
4.2.Copiar el contenido del ejemplo de configuración y  pegar en el campo Configuración.

4.3.Dentro de las etiquetas **< api_key>< /api_key>** y **< api_key_secret>< /api_key_secret>** ingresar las llaves correspondientes.

4.4.Dentro de las etiquetas **< Space_id>< /Space_id>** ingresar el nombre del proyecto en Assembla y dar clic en Guardar.
![](http://69.46.5.164/imagenes_publicas/t06.png)

5-En la página principal dar clic en la opción **Gestión de Proyectos de Pruebas** para configurar el proyecto.
![](http://69.46.5.164/imagenes_publicas/t07.png)

6-Seleccionar un proyecto de prueba dando clic sobre el nombre.
![](http://69.46.5.164/imagenes_publicas/t08.png)

7-Se mostrará un formulario con los datos del proyecto, en la sección  **Integración del Gestor de Defectos** activar la opción  (checkbox ) Activo,  seleccionar el gestor de defectos creado en los pasos anteriores (integrado con Assembla) y dar clic sobre el botón “Guardar” para finalizar la configuración.
![](http://69.46.5.164/imagenes_publicas/t09.png)

## Registrar una ejecución de prueba reportando un defecto en Assembla

Para registrar una ejecución de prueba  reportando un defecto en Assembla se debe realizar los siguientes pasos:

1-En la página principal dar clic sobre la opción **Ejecutar casos de prueba**.
![](http://69.46.5.164/imagenes_publicas/t10.png)

2-Seleccionar un caso de prueba y registrar la ejecución (ingresar resultados de los pasos de la prueba). Posterior a los pasos de la prueba se mostrará un formulario para los resultados de la prueba en el cual se debe seleccionar el resultado de prueba  y la duración de la ejecución de prueba. 
![](http://69.46.5.164/imagenes_publicas/t11.png)

3-Activar  la opción **Crear Defecto** (Se mostrará un formulario para ingresar los datos del ticket a generar en Assembla) y para generar el ticket del defecto en Assembla realizar lo siguiente:

* En el campo **“Issue Summary”** ingresar el nombre del ticket a crear.
* En el campo **“Asignado a”** se puede seleccionar el usuario (de Assembla) a quien se le va a asignar el ticket. 
* En el campo **“Estimación”** se puede ingresar el tiempo estimado para el ticket en unidades de hora.
* En el campo **“Hito”** se puede seleccionar algún hito del proyecto.
* En el campo **“Reportado por”** se puede seleccionar el usuario (de Assembla) de quien reporta el ticket.
* En la opción **“Archivo”** se puede adjuntar un archivo.
* En el campo **“Issue Description”** se puede ingresar la descripción del defecto.
![](http://69.46.5.164/imagenes_publicas/t12.png)

* Dar clic en el botón **“Guardar ejecución”** para guardar la ejecución de prueba y automáticamente se habrá creado el ticket con los datos ingresados del error en Assembla.

## Generar un ticket en Assembla   desde una ejecución de caso de prueba finalizada

Para generar un ticket en Assembla teniendo una ejecución de caso de prueba finalizada se debe realizar lo siguiente:

1-Seleccionar un caso de prueba y en la columna **Gestión de DEFECTOS** dar clic en el icono para crear defecto (como se muestra en la siguiente imagen) de la ejecución finalizada.
![](http://69.46.5.164/imagenes_publicas/t13.png)

2-Se mostrará en una nueva ventana un formulario para crear un nuevo ticket en Assembla, ingresar los datos del defecto (como se describe en el apartado anterior) y dar clic en el botón **Guardar**.
![](http://69.46.5.164/imagenes_publicas/t14.png)

## Enlazar un ticket existente en Assembla   con una ejecución de caso de prueba finalizada

Para enlazar un ticket existente en Assembla con una ejecución de caso de prueba finalizada debemos realizar lo siguiente:

1-Seleccionar un caso de prueba y en la columna **Gestión de DEFECTOS** dar clic en el icono para enlazar defecto existente (como se muestra en la siguiente imagen) de la ejecución finalizada.
![](http://69.46.5.164/imagenes_publicas/t15.png)

2-Se mostrará en una nueva ventana un formulario para enlazar el ticket de Assembla, ingresar el número del ticket, opcionalmente un comentario y dar clic en el botón **Guardar**.
![](http://69.46.5.164/imagenes_publicas/t16.png)
