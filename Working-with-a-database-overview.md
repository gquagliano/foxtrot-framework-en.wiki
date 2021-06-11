Foxtrot features a custom ORM (Object Relational Mapping) which in a nutshell is a mechanism to manage data using objects, without worrying about the underlying database engine.

With Foxtrot ORM you can:

- Create the models (repositories, like *contacts*) and entities (objects, like *contact* or *person*) using PHP classes.
- Configure the entities fields (for example, *name*, *phone*, *address*, etc.) using properties and comments in natural language, no SQL required, including indexes, relationships and more.
- Create relations between models (like *person* -> *city* or *person* -> *addresses*).
- Using relational models, manage the foreing tables automatically. For example, you can create the person with the list of addresses assigned to it, and such addresses would be created, updated or even removed in the *addresses* table automatically.
- Build queries, and create, update or delete elements using PHP code, no SQL required.
- Work with passwords and search fields (other advanced topics like geospatial fields will be added soon). For example, set an user password as plain-text and it will take care of encryption for you. Search an user by username and plain-text password, and it will validate the passwords automatically, returning only the matching user (or none).
- If you still need to write SQL for complex queries, or because you feel more comfortable writing SQL or you need to work with a non-Foxtrot database, you can do so as well.

## Creating a model

1. Go to the app manager and click *New model* ![](img/gestor/modelo.png).

2. Set `Nombre` (*[Model] Name*) to `names` (plural form) and `Entidad` (*Entity*) to `name` (singular form), to continue with our previous example.

3. The files `/servidor/modelo/names.php` and `/servidor/modelo/name.php` should've been created.

    *Note:* You can organize models in sub-directories by setting the path as their names (for example `people/clients`).

    *Note:* Creating a concrete model class is not actually required. You could have just the entity class (ex. `client`) and Foxtrot would create the model automatically. To do this, just check `Crear solo la entidad` (*Create only the entity*) in the New model dialog. If you chose to do so, and you want to place your class in a sub-directory, *set the path in the entity name instead* (ex. model name `clients` and entity name `people/client`).

    *Note:* The other files inside `/servidor/modelo` are just samples from the sample app. You can check out all the main options of the ORM using these files and `/controladores/api/pruebas.pub.php`. Read `README.md` (in spanish) for more info.

    Open `/servidor/modelo/name.php`.

4. Add some `public` properties to the class. Each one will be a field of the table.

        public $name;

5. Right above each property, add a comment with their settings. You can find all the available settings at https://github.com/gquagliano/foxtrot-framework/wiki/Modelo-de-datos-y-ORM (in spanish).

        /**
         * @tipo cadena(100)
         * @indice
         */
        public $name;

    `@tipo` means *type*  
    `cadena(100)` means *string* (up to 100 bytes)  
    `indice` means *index*, to create an index on this column

    ![](img/codigo-4.jpg)

    *Note:* You don't have to set the `id` field. Other automatic fields are `e` (logical deletion; `e`=`1` means it's been deleted), `fecha_alta` (*date created*), `fecha_actualizacion` (*date updated*) and `fecha_baja` (*date deleted*), all three of them in [Epoch time](https://en.wikipedia.org/wiki/Unix_time).

7. Open `/config.php` and set the database's password. If you just installed XAMPP, go to http://localhost/phpmyadmin/. Most likely, the username is `root` without password and there's a `test` database already.

    ![](img/codigo-5.jpg)

6. Go to the app manager, click *Sync model* ![](img/gestor/sincronizar.png) and then `Aceptar` (*OK*).

    ![](img/phpmyadmin.jpg)

    *Note:* The others tables that it just created are just samples from the sample app.

## Updating the database

After modifying your models or entities, run *Sync model* ![](img/gestor/sincronizar.png) again to update your database structure automatically.

## Accessing the model and inserting data

1. Continuing with [our app](Frontend-code-overview), go to the `saveName` function in `/servidor/controladores/index.pub.php`. Lets ask Foxtrot for an instance of our model `names` and then save the data we got from the UI.

        \foxtrot::fabricarModelo('names')  //create model 'names'
            ->establecerValores($data)     //set values from $data (it will take only the valid properties and treat them as insecure automatically)
            ->guardar();                   //save

    *Note:* You can control which fields can the user set from the UI. [Read more](https://github.com/gquagliano/foxtrot-framework/wiki/Modelo-de-datos-y-ORM) (in spanish).

2. Add a JS function `ok` to display a message and clear the field's value.

        //PHP        
        $this->cliente->ok();

        //JS
        this.ok=function() {
            ui.alerta("Name saved!");
            //clear the field value
            //note: there are also methods to clear the whole UI, or all the fields inside a form
            componentes.name.valor("");
        };

    ![](img/codigo-6.jpg)

3. Reload the view, enter a name, click the button and go back to the database manager (again for XAMPP, http://localhost/phpmyadmin, database `test`, table `names`) to see the data you just inserted!

## Fetching and displaying data

1. In the file `/servidor/controladores/inicio.pub.php`, add a function `getNames`. Retrieve the list of names by just calling `obtenerListado()` (*get list*) on the model.

        public function getNames() {
            //just return the list, no need to call an UI function explicitly
            return \foxtrot::fabricarModelo('names')
                ->obtenerListado();
        }

2. In the view controller (`cliente/controladores/inicio.js`), we can call `getNames` using `this.servidor.getNames()`, with a function to receive the `return`ed value as the argument. Add this inside `listo` to fetch the list of names as soon as the view loads.

        this.listo=function() {
            this.servidor.getNames(function(list) {
                //TODO
            });
        };

    *Note:* You can pass parameters to the server method by just setting them after the function (for instance, `this.servidor.getNames(function...,arg1,arg2,...);`.

3. Go to the editor and build a table. First, add a *Table* component.

    ![](img/tabla.jpg)

    i. Set the properties `Nombre` (*Name*) to `table` and `Ocultar contenido` (*Hide contents*) to `Si` (*Yes*). The last property is what lets us turn a static table (just displaying whatever you put inside) into a dynamic table (repeating the contents for each item after we set a data source).

    ![](img/propiedades-5.jpg)

    ii. Add a *Table row* component *inside the table*. Each element of the list will be *a copy* of this row.

    ![](img/tabla-2.jpg)

    iii. Add at least one *Table column* component *inside the row*.

    ![](img/tabla-3.jpg)

    You can set the column header with the property `Encabezado` (*Header*).

    iiii. Add a *Label* ![](img/iconos/etiqueta.png) component (note it's not the same as a regular text component) inside the column and set its property `Propiedad` (meaning *Property*) to `name`. This means that it will display the value of `name` *of each element* of the list.

    ![](img/propiedades-6.jpg)

    *Note:* There are more advanced ways to display values using expressions (enclosed between `{` and `}`) to concatenate values, call functions and so on, but this is the simplest way. [Read more](https://github.com/gquagliano/foxtrot-framework/wiki/Expresiones) (in spanish).

4. Go back to the `listo` function (JS). All that's left to do is assign the `list` to the table. Just like before, we will access the table with `componentes.table` and use the `establecerDatos` (*set data*) function to set its data source.

        this.listo=function() {
            this.servidor.getNames(function(list) {
                componentes.table.establecerDatos(list);
            });
        };

    *Tip:* You could move `this.servidor.getNames` to a new function so you can call it again inside `ok`, to refresh the table after inserting a new item!

    ![](img/codigo-7.jpg)

5. Reload the view and see the table populate automatically!

Ok, maybe this looks like a ton of steps. But most of it was just drag and drop and setting some properties. The actual code was 6 lines long!

Of course, a table *is not required* to display the data. You could retrieve the data from the backend controller and display it using any other component(s).

## Next

[Advanced topics overview](Advanced-topics-overview)