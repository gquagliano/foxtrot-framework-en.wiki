You can launch the editor from the app manager by creating a new view (![](img/gestor/vista.png)) or by clicking on a view (or on its ![](img/gestor/editar.png) icon).

> ### *Warning!*
> The app manager and the editor are designed for personal use **on a local and private server** (just like a desktop app). Uploading the `/gestor` folder to a shared server will have severe security implications.

> **Important:** You *must* disable ad blockers and any other browser plug-ins or extensions that may alter the page's code.

![](img/editor.jpg)

To place a new component, just grab it from the toolbox and drop it on the view. You can place it on the body or inside any other component that allows children.

Click on a component to select it. After selecting a component, you will see the property list on the toolbox on the right. The properties let you configure the component's name, its behavior, many styles, data access and events.

*Many properties depend on the viewport size* (the dropdown on the top right). This means that **properties can have different values depending on the screen size**. Most styles (color, background, etc.) work this way as well as many other configurations such as the size of the *Column* ![](img/iconos/columna.png) component.

The values are inherited from the smaller size up. Note that `Global` and `Extra pequeño` (*Extra-small*) *actually share the same property values*. For instance, if you set a column to be `12` units wide *on either* `Global` *or* `Extra pequeño`, then move to `Medio` (*Medium*) and set it to `6`, the results will be:

- `12` on `Extra pequeño`
- `12` on `Pequeño` (*Small*)
- `6` on `Medio`
- `6` on `Grande` (*Large*)
- `6` on `Extra grande` (*Extra-large*)
- And `Global`, which is not an actual screen size but more like *the default*, will display the same value as `Extra pequeño` (`12`), but its effective style will be the one corresponding to the current screen size (most likely `6` if you're using a large screen device and the window is maximized).

You can *double click* components that contain text (a text block, a button or a switch field) to edit the text. Press `ESC` to finish.

![](img/texto.jpg)

## Components

- ![](img/iconos/boton.png) Link or button
- ![](img/iconos/espaciador.png) Spacer
- ![](img/iconos/icono.png) SVG icon (not available yet)
- ![](img/iconos/imagen.png) Image
- ![](img/iconos/texto.png) Text block (titles, paragraph or label)
- ![](img/iconos/agenda.png) Daily schedule (***new*** since 6/7)
- ![](img/iconos/archivo.png) File upload field
- ![](img/iconos/buscador.png) Search field
- ![](img/iconos/campo.png) Text field (single line, multi-line, password, numeric or WYSIWYG)
- ![](img/iconos/desplegable.png) Dropdown (*select*) field
- ![](img/iconos/fecha.png) Date field
- ![](img/iconos/hora.png) Time field (not available yet)
- ![](img/iconos/alternar.png) Option field (*checkbox*, *radio* or *toggle switch*)
- ![](img/iconos/arbol.png) Treeview (nested list)
- ![](img/iconos/columna.png) Column (to be placed *inside rows*)
- ![](img/iconos/contenedor.png) Container (a regular `div`, called `Bloque`, *block*; a `div.container` or a `div.container-fluid`)
- ![](img/iconos/deslizable.png) Slider (not available yet)
- ![](img/iconos/dialogo.png) Pop-up dialog (hidden floating container, can be opened programmatically with its `abrir()` function)
- ![](img/iconos/fila.png) Row (12-columns flex grid). Only *columns* should be placed inside.
- ![](img/iconos/form.png) Formulario (this is just a container, not actually required to use fields)
- ![](img/iconos/navegacion.png) Pagination (not available yet)
- ![](img/iconos/pestana.png) A tab (to be placed *inside a tab strip*)
- ![](img/iconos/pestanas.png) Tab strip (container). Only *tabs* should be placed inside.
- ![](img/iconos/bucle.png) Loop (repeats its contents for each element of a list)
- ![](img/iconos/codigo.png) Custom code (not available yet)
- ![](img/iconos/condicional.png) Conditional (displays or hides itself based on some condition)
- ![](img/iconos/etiqueta.png) Label or *variable* (renders its contents based on a data source)
- ![](img/iconos/importar.png) Import embeddable view (the import is done at run-time, and it can even listen to URL changes, so it can be used to build *SPA*s)
- ![](img/iconos/contenedor-menu.png) Menu container
- ![](img/iconos/item-menu.png) Menu item (to be placed *inside a menu container or inside a dropdown menu)
- ![](img/iconos/menu.png) Dropdown menu (can be placed *inside a menu item* to do a sub-menu, or on the view's body to make a contextual menu)
- ![](img/iconos/columna.png) Table column (to be placed *inside a table row*)
- ![](img/iconos/fila.png) Table row (to be placed *inside a table*)
- ![](img/iconos/tabla.png) Table (it *must* contain rows and columns; it can be a static table, or it can repeat its rows for each element of a list)

## Notes and tips

- You can hold a component over another for a second to reveal extra placement options. The blue zones let you place the component before or after another one, while the yellow areas let you place the component before or after *its parent*.

    ![](img/zonas.jpg)

- You can right-click a component to select any of its ancestors. Or you can hold `CTRL` and click a component to select its parent (you can do this multiple times).

    ![](img/menu.jpg)

- After you selected a component, you can use the handles not only to move it, but also to drop other components inside of it (it can be useful when the component doesn't have any free space where to drop new children).

    ![](img/asa.jpg)

- You can set the view's metadata and other properties of the view's body by clicking on the background.

- The undo/redo options aren't enabled yet.
 
## Future (planned) features

- Implement disabled components.
- Undo and redo options.
- Preview (run without saving).
- Format toolbar when editing text.
- Limit the type of children allowed by each component (right now, you can drop any component inside of any other component, so be careful).

## Next

[Frontend code overview](Frontend-code-overview)