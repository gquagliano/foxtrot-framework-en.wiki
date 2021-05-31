**Foxtrot can do much more than what we saw in the overviews!** We will produce more content soon. For the time being, you can find more info and the full JS / PHP docs at the [spanish Wiki](https://github.com/gquagliano/foxtrot-framework/wiki). As reference, so you know what else Foxtrot can do, this is a list of (most of) the features:

**App manager:**

- Prepare the project to be uploaded to the server using the app manager. All you'll have to do afterwards is upload all the files from the `/produccion` (*production*) folder. The files can be uploaded through regular FTP, no command-line configuration will be required at all.

- Create views to use in native hybrid apps built with Cordova. And even build the app from the app manager automatically.

- Configure, build and launch the Cordova app automatically. If you can't/don't want to set up your local server to be able to interact with Cordova, all you have to do is copy everything from `/embeber` (*embed*) to your app's `www` directory.

- Have your frontend (web app), backend and you Cordova app files in one single project.

- Automatically create CRUD (Create-Read-Update-Delete) views using the app manager assistants. Other assistants can be easily developed (and may be added in the future).

**Editor:**

- Create single page apps (SPA) using the *Importar* (*import*) component and the ability to change the URL (*pop state*).

- Use components for flow control: Loops, conditionals (*if*), variables (labels), data tables (loop through a data set), tree views (traverses a nested data set).

- Use JS expressions in most property values to run functions or access variables (including objects' properties or arrays' elements). This can be used to build values, or transform or filter values without adding code to your controller. For example: `Name: {item.name.toUpperCase()}` or `{util.fecha(item.date)}` (`util.fecha()` being a Foxtrot utility to turn any date or epoch value to string).

**Frontend:**

- The frontend is completely detached from the backend. You can host it on your server (like a regular website or web app), or have it somewhere else (on a different server, or a native app).

- Customize the client-server communication. Or use a third-party APIs instead of Foxtrot's backend.

- Access components, change and transform them (instead of traversing the DOM yourself). [No jQuery](http://youmightnotneedjquery.com/) (or other alike)!

- Read the user session (from the server).

- Access many UI functions and utilities to build dialogs, listen to additional events, format data, interact with components and modules, and much more.

- Use third party libraries with simplified interfaces (modules) like Firebase, reCaptcha or TinyMCE (the last one is actually implemented automatically when you set the text field component to be `Tipo` (*type*) = `HTML`).

- Writing custom components and new modules is easy as well.

- You can use the app controller (`/cliente/aplicacion.js`) to place global or common functions and variables, and access them from any view or view controller.

**Backend:**

- Communicate between public controllers, private controllers (every controller has the property `$this->privado`, `privado` meaning *private* to access its private version), modules, and the backend part of some components (like the file upload field, which has a backend method to safely and easily retreive the uploaded files).

- Manage the user's session, setting private data as well as public data you can access from the frontend.

- Do advanced database operations using the ORM, such as establishing relations between models, store passwords (you do not have to worry about encryption nor validating them when doing a query), write advanced conditions for your queries, create search fields, etc.

- Write custom routers, or use multiple built-in routers in the same app.

- Use third party libraries with simplified interfaces (modules) like Firebase, PHPMailer, PHPSpreadsheet, reCaptcha or mPDF.

- Writing custom components and new modules is easy as well.

- Access to specific parts of your app from the command line on your server. This can be useful, for example, to run a cron job.

- You can use the app controllers (`/servidor/aplicacion.php` and `/servidor/aplicacion.pub.php`) to place global or common methods and properties, and access them from any view, view controller or backend controller.

**And much, much more.**

## What's next

Time to explore Foxtrot! We will produce more content soon.

**Questions and comments are welcome** in the main repo *only* (see below) or via email at contacto@foxtrot.ar

- **[Discussions](https://github.com/gquagliano/foxtrot-framework/discussions)**
- **[Issues](https://github.com/gquagliano/foxtrot-framework/issues)**

