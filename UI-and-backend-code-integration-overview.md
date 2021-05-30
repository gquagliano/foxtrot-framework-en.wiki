There are several ways in which your UI or your JavaScript code can interact with the backend:

- Call a PHP method directly from the UI
- Submit a form to a PHP method
- Call a PHP method from your JS code
- Call a JS function from PHP
- Variations of the former, like calling a PHP method in the app controller, submitting the form manually from JS with extra parameters, etc., as well as making regular AJAX requests to other non-Foxtrot APIs.

### Call a backend method from the UI

1. Select the button we created [on the previous page](Frontend-code-overview) and change *the dropdown* of the property *Click* to *servidor:* (*server:*). Don't forget to save ![](img/gestor/guardar.png).

2. Go to the app manager and click *New controller* ![](img/gestor/controlador.png).

3. If you set the name the same as the name of a view, Foxtrot will link them automatically. So enter `inicio` and leave *Público* (*Public*) checked.

4. Open your new controller, located at `servidor/controladores/inicio.pub.php` and add the `buttonClicked` method.

    *Note:* All the `public` methods inside a `.pub.php` file can be called from the UI. Use non-public controllers to place private and *public-at-the-server-but-hidden-from-the-ui* methods.

    *Note:* The other files inside `servidor/controladores` are just samples from the sample app. See `README.md` (in spanish) for more info.

Right now, there's not much we can do here, so lets move to the next part.

### Call a JS function from the backend

1. Use `$this->cliente` to call a JS function. *Note:* The return value of the function will also be automatically sent to the UI if you called the method manually.

        public function buttonClicked() {
            $this->cliente->sayHi();
        }

2. Open your `index.js` controller and add the `sayHi` function.

        this.sayHi=function() {
            ui.alerta("Hi!");
        };

    *Note:* You can remove the old `buttonClicked` JS function.

    ![](img/codigo-2.jpg)

3. Reload the view and click the button!

    *Note:* It may happen too fast on localhost. What's happening is that the UI is calling `buttonClicked` on the server, and then the server is calling `sayHi` on the client, which in turn displays the message.

### Submit fields values

1. Go to the editor and place a text field ![](img/iconos/campo.png).

    *Note:* You can place it above the button by holding the field over the button for one second, then dropping the field on the blue area.

    ![](img/zonas-2.jpg)

2. Set a placeholder with the property *Texto de relleno* (*Placeholder*) and add a margin under the field by adding `mb-3` to the *Clase CSS* (*CSS class*) property. Any Bootstrap 4 plus many Foxtrot's helper classes are available.

3. Change the property *Nombre* (*Name*) of the field to `name` (as in a person's name).

    ![](img/propiedades-4.jpg)

4. Select the button and change *the dropdown* of the *Click* property to *enviar:* (*submit:*) and the value of the property to `saveName`.

    ![](img/propiedades-5.jpg)

5. Go to the backend controller at `servidor/controladores/inicio.pub.php` and create the `saveName` method with one parameter `$data`. The parameter will contain the values of *all the named* components.

        public function saveName($data) {
            //lets use our old sayHi function to greet the user
            $this->cliente->sayHi($data->name);
        }

6. Modify the `sayHi` JS function to receive the argument we just passed.

        this.sayHi=function(name) {
            ui.alerta("Hi "+name+"!");
        };

    ![](img/codigo-3.jpg)

7. Reload the view, write your name and click the button!

    *Note:* It may happen too fast on localhost. What's happening is that the UI is sending the data to `saveName` on the server, and then the server is calling `sayHi('your name')` on the client, which in turn displays the message.

On the next page, we'll see how we can actually save the name.

**Next:** [Working with a database overview](Working-with-a-database-overview)