Your app's code will be located at `foxtrot-directory/desarrollo/aplicaciones/app-name` (*desarrollo* meaning *development*, and *aplicaciones*, *applications* or *apps*).

 > ***Note:*** All the paths will be relative to your app's folder from now on.  
 > 
 > We will use the `ejemplo` (*sample*) app. So, for example, if you just installed XAMPP, the app's path should be `c:\xampp\htdocs\foxtrot-framework-master\desarrollo\aplicaciones\ejemplo`.

Your client-side code will be inside the `/cliente` (*client*) folder.

![](img/directorios.jpg)

For now, all you need to know is that `/cliente/aplicacion.js` (*app*.js) contains the main controller for your app (most of the code inside is sample code, you don't need to write anything in your controller to make the app run), and that inside `/controladores` (*controllers*) you will find one `js` file for each one of your views, containing their controllers.

In each controller, you'll find a `this.listo` function. This functions run when the view is fully loaded. *Note:* There are several other functions that get called after events, if they exist, eliminating the need to explicitly listening for them (just implement the function with the given name).

## Calling a function after an event

1. Place a button ![](img/iconos/boton.png).

2. Double-click the button to write some text inside. *Note:* You can drop other components inside, like images and text, instead.

3. Set the properties `Tipo` (*Type*) to `Botón` (*Button*) to switch from a regular link to a button, and `Estilo` (*Style*) to `Primario` (*Primary*). These are for aesthetic purposes only.

4. Set the property `Click` to `buttonClicked`, leaving the dropdown blank.

    ![](img/propiedades.jpg)

5. Save ![](img/gestor/guardar.png).

6. Open your view's controller at `/cliente/controladores/inicio.js`. All that's left to do, is write the function `buttonClicked`. Don't forget to save afterwards. For example:

        this.buttonClicked=function() {
            //lets use a Foxtrot's utility to display a message, just like alert()
            ui.alerta("You clicked the button!");
        };

    ![](img/codigo.jpg)

    *Note:* The function will receive some arguments to identify the component and get more info about the event. This is specially useful when using loops, data tables and the like, because we can identify *to which element of the data list* the clicked component belonged.

7. Go back to the app manager, launch the view ![](img/gestor/ejecutar.png) and click the button!

## Accessing components from code

1. Select the component and set the property `Nombre` (*Name*).

    ![](img/propiedades-3.jpg)

2. From the JS controller, you can use `componentes.name_of_the_component` to access its instance. There are many common properties and methods (functions), as well as specific ones for each component. See: [JSDOC](https://github.com/gquagliano/foxtrot-framework/wiki/jsdoc-indice) (in spanish).  

    For instance, if you have a text field named `myField`, you could set its value programmatically with: `componentes.myField.valor("the value");`.

## Next

[UI and backend code integration overview](UI-and-backend-code-integration-overview)

**See also:** [Creating a data table](Working-with-a-database-overview#fetching-and-displaying-data)