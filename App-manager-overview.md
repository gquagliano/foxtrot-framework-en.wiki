When you open http://localhost/foxtrot-framework-master/gestor (`gestor` meaning *manager*), you will see a toolbar on the top an the list of views (*Vistas*) below.

> ### *Warning!*
> The app manager and the editor are designed for personal use **on a local and private server** (just like a desktop app). Uploading the `/gestor` folder to a shared server will have severe security implications.

## Toolbar items

- **Aplicación** (*Application* or *App*) Use the dropdown menu to select the current app.

- ![](img/gestor/aplicacion.png) Create a new app.

  `Nombre` (*Name*): App name.

  `Dominio` (*Domain*): Since Foxtrot can host multiple apps, you can (optionally) set the domain name for this app *if* you have multiple domains configured on your local server. You can leave this blank and then use the *Application* dropdown to select the app you want to work with.

  `Tema` (*Theme*): Theme for the app's UI. `sistema` (*system*) is Foxtrot's default style, `en-blanco` (*blank*) is the default Bootstrap style.

- ![](img/gestor/vista.png) Create a new view and its frontend controller.  

  `Nombre` (*Name*): Name of the view. To place views in sub-directories, just set the path as their name, ex. `my/view`.

  `Modo` (*Mode*): Select between `Independiente` (*standalone*) and `Embebible` (*embeddable*). Embeddable views can be placed inside other views using the *Import view* ![](img/iconos/importar.png) component.

  `Client` (*Client*): Select how will this view be run, `Web` (desktop or mobile, but through a web browser), `Cordova` (hybrid mobile) or `Escritorio` (*Desktop*, with Electron).

  *Note:* Creating Electron-specific views from the app manager *is not yet supported*, but Foxtrot can already work with Electron using regular *Web* views.

- ![](img/gestor/controlador.png) Create a new backend controller.

  `Nombre` (*Name*): Name of the controller. To place controllers in sub-directories, just set the path as their name, ex. `my/controller`.

  `Público` (*Public*): Mark this to make the controller public. Only public controllers can have methods to be called from the UI.

- ![](img/gestor/modelo.png) Create a new data model.

  `Nombre` (*Name*): Name of the model, usually in plural (ex. `clients`).

  `Entidad` (*Entity*): Name of each element to be stored (singular, ex. `client`).

  `Tabla` (*Table*): Fill only if your want the actual database table to have a different name.

  `Crear solo la entidad` (*Create only the entity*): Check if you want to create only the entity class (without a concrete class for the model).

  To place models in sub-directories, just add the path to the model name (ex. `people/clients`); the entity name should not contain `/`. *Except* if you chose to create the only the entity; in such case, add the path *to the entity name* instead (ex. model name `clients` and entity name `people/client`).

- ![](img/gestor/sincronizar.png) Sync models. Creates the tables on the database, and later *updates the tables* after changes in your code.

- ![](img/gestor/asistentes.png) Assistants or *wizards*.

- ![](img/gestor/embebible.png) Build the hybrid app. Prepares the files to be copied from the `/embible` folder to the Cordova app (its `www` directory). It can also configure, build and launch the Cordova app if the local server allows it (may require extra configuration).

    > **Note:** Given the nature of the manager as a script run by the Apache service, it cannot launch processes with GUI, like Electron apps or emulators. But it can leave everything ready to launch, so the only thing left to do manually is run, for instance, `cordova run electron`.

    > *Note:* When targeting Electron, Foxtrot provides a straightforward method to access the Electron window, which is inaccesible by default on Cordova: `ui.obtenerElectron()`.

- ![](img/gestor/produccion.png) Build the web app. Prepares the files to be uploaded from the `/produccion` folder to the server.

## View list

Each view has the following options:

- ![](img/gestor/ejecutar.png) Launch the view (not available for embeddable views). If it's a Cordova view, it will emulate Cordova in the browser.

- ![](img/gestor/editar.png) Launch the editor.

- ![](img/gestor/renombrar.png) Rename.

- ![](img/gestor/copiar.png) Duplicate.

- ![](img/gestor/eliminar.png) Remove. **Warning:** This action cannot be undone, nor the deleted files go to the recycle bin.

To launch the current app, you just have to open http://localhost/foxtrot-framework-master/desarrollo in your browser, or you can click the *play* button to launch a specific view.

Note that Cordova views will *only* run from the *Launch view* option (the *play* button).

## Future (planned) features

- Backend controller and model lists and management options (rename, remove, etc.).
- Improvements and fixes to the assistants.

## Next

[Editor overview](Editor-overview)