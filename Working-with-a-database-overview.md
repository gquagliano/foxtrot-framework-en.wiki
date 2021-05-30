Foxtrot features a custom ORM (Object-Relational Mapping) which in a nutshell is a mechanism to manage data using objects, without worrying about the underlying database engine.

With Foxtrot ORM you can:

- Create the models (repositories, like *contacts*) and entities (objects, like *contact* or *person*) using PHP classes.
- Configure the entities fields (for example, *name*, *phone*, *address*, etc.) using properties and comments in natural language, no SQL required, including indexes, relationships and more.
- Create relations between models (like *person* -> *city* or *person* -> *addresses*). The foreign data can be managed automatically from the main entity (for example, you can create the person with the list of addresses assigned to it, and such addresses can be created in the foreign table automatically).
- Build queries, and create, update or delete elements using PHP code, no SQL required.
- Work with passwords and search fields (other advanced topics like geospatial fields will be added soon). For example, set an user password as plain-text and it will take care of encryption for you. Search an user by username and plain-text password, and it will validate the passwords automatically, returning only the matching user (or none).
- If you still need to write SQL for complex queries, you can as well.

### Creating a model

1. Go to the app manager and click *New model* ![](img/gestor/modelo.png).

2. Set *Nombre* (*[Model] Name*) to `names` (plural form) and *Entidad* (*Entity*) to `name` (singular form) to continue our previous example.

3. The files `names.php` and `name.php` should've been created inside the folder `servidor/modelo`.

    *Note:* Creating a model is not actually required. You could have just the entity class (`name`) and Foxtrot would create the model automatically. But this is something that cannot be done from the app manager yet.

    *Note:* The other files inside `servidor/modelo` are just samples from the sample app. You can check out all the main options of the ORM using these files and `controladores/api/pruebas.pub.php`. Read `README.md` (in spanish) for more info.

    Open `name.php`.

4. Add some `public` properties to the class. Each one will be a field of the table.

        public $name;

5. Right above each property, add a comment with their settings. You can find all the available settings at https://github.com/gquagliano/foxtrot-framework/wiki/Modelo-de-datos-y-ORM (in spanish).

        /**
         * @tipo cadena(100)
         * @indice
         */
        public $name;

    *tipo* means *type*  
    *cadena(100)* means *string* (up to 100 bytes)  
    *indice* means *index*, to create an index on this column

    ![](img/codigo-4.jpg)

7. Open `config.php` and set the database's password. If you just installed XAMPP, go to http://localhost/phpmyadmin/. Most likely, the username is `root` without password and there's a `test` database already.

    ![](img/codigo-5.jpg)

6. Go to the app manager and click *Sync model* ![](img/gestor/sincronizar.png) and then *Aceptar* (*OK*).

    ![](img/phpmyadmin.jpg)

    *Note:* The others tables that it just created are just samples from the sample app.

### Updating the database

After any change in your model or your entities, run *Sync model* ![](img/gestor/sincronizar.png) to update your database structure automatically.

### Accessing the model and inserting data

1. Go to the `saveName` function in `index.pub.php`. Lets ask Foxtrot for an instance of our model `names` and save the data we got from the UI.

        \foxtrot::fabricarModelo('names')  //create model 'names'
            ->establecerValores($data)     //set values from $data
            ->guardar();                   //save

2. Add a JS function `ok` to display a message and clear the field's value.

        //PHP        
        $this->cliente->ok();

        //JS
        this.ok=function() {
            ui.alerta("Name saved!");
            //clear the field value
            //note: there are also methods to clean the whole UI or all the fields inside a form
            componentes.name.valor("");
        };

    ![](img/codigo-6.jpg)

3. Reload the view, enter a name, click the button and go back to the database manager (again for XAMPP, http://localhost/phpmyadmin, database `test`, table `names`) to see the data you just inserted!

Next: [Advanced topics overview](Advanced-topics-overview)