**Apartir de aquí se documentará -public void actionPerformed(ActionEvent e)-**

![contenido](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/f0ab5b9c-220c-4e96-95a6-1f159808a882)

En este fragmento de código se realizó lo siguiente:

Se obtiene el contenido de los campos de texto y la categoría seleccionada: Se obtienen los textos ingresados en los campos de texto areaTextoNombre, areaTextoPrecio, areaTextoCantidad y areaTextoActualizar. El método trim() se utiliza para eliminar los espacios en blanco al inicio y al final de los textos. También se obtiene el elemento seleccionado en el JComboBox categorias y se convierte a una cadena de texto.
![contenido-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9d51813f-2d87-4b61-baec-81328bb88f5d)

-----------------------------------------------------------------------------------------------------------------------------------------------

![Else-if 1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/ce9aefdc-f441-4893-8236-76ade469588f)

*Si el origen del evento es el botón botonesPanelPrincipal[0], se ejecuta el siguiente bloque:*

Se oculta el panel principal (panelPrincipal).

Se muestra el panel de inserción (panelInsertar).

Se agrega el panel de inserción al contenedor.

*Si el origen del evento es el botón botonEnviarInsertar, se ejecuta el siguiente bloque:*

Se verifica si los campos de texto contenido, contenido2 y contenido3 están vacíos.

Si alguno de los campos está vacío, se muestra un mensaje de advertencia.

De lo contrario, se genera un código aleatorio y se crea un nuevo objeto Dulce con los datos proporcionados.

El objeto Dulce se agrega a la lista lista_dulces.

Se muestra un mensaje con el código del producto generado.

Se borran los contenidos de los campos de texto.

Se oculta el panel de inserción y se muestra el panel principal.

Se agrega el panel principal al contenedor.

-----------------------------------------------------------------------------------------------------------------------------------------------

![Else-if 2](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/ebe32e17-0c6f-45d6-a205-d8c79bdd0bd5)

*Si el origen del evento es el botón botonesPanelPrincipal[1], se ejecuta el siguiente bloque:*

Se oculta el panel principal (panelPrincipal).

Se muestra el panel de actualización (panelActualizar).

Se agrega el panel de actualización al contenedor.

*Si el origen del evento es el botón botonEnviarActualizar, se ejecuta el siguiente bloque:*

Se verifica si el campo de texto contenido4 está vacío o si su longitud es menor a 6 caracteres.

Si se cumple alguna de las condiciones, se muestra un mensaje de advertencia.

De lo contrario, se establece el texto del campo etiquetaActualizarDatos con el contenido de contenido4.

Se oculta el panel de actualización y se muestra el panel de actualización de datos (panelActualizarDatos).

Se agrega el panel de actualización de datos al contenedor.

-----------------------------------------------------------------------------------------------------------------------------------------------

![Else-if 3](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/ef4c1c3d-af38-4bf5-aa6c-9b7a5e09e10c)

*Si el origen del evento es el botón botonEnviarActualizarOpciones, se ejecuta el siguiente bloque:*

Se obtienen los contenidos de los campos de texto areaTextoActualizarNombre, areaTextoActualizarPrecio y areaTextoActualizarCantidad y se les aplica el método trim() para eliminar espacios en blanco.

Se verifica si los tres campos están vacíos.

Si los tres campos están vacíos, se muestra un mensaje de advertencia.

De lo contrario, se recorre la lista de dulces y se busca el dulce con el código almacenado en contenido4.

Si se encuentra el dulce, se verifica qué casillas de verificación están seleccionadas y se actualizan los campos correspondientes del dulce.

Se muestra un mensaje indicando que el producto ha sido actualizado.

Se deseleccionan las casillas de verificación y se limpian los campos de texto.

Se oculta el panel de actualización de datos y se muestra el panel principal.

Se agrega el panel principal al contenedor.

-----------------------------------------------------------------------------------------------------------------------------------------------

![Else-if 4](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/be1fb155-e52b-455d-bbb3-c738d6bf71ea)

*Si el origen del evento es el botón botonesPanelPrincipal[2], se ejecuta el siguiente bloque:*

Se oculta el panel principal y se muestra el panel de eliminación.

Se agrega el panel de eliminación al contenedor.

*Si el origen del evento es el botón botonEliminar, se ejecuta el siguiente bloque:*

Se obtiene el contenido del campo de texto areaTextoEliminar y se le aplica el método trim() para eliminar espacios en blanco.

Se verifica si el campo está vacío o si su longitud es menor que 6.

Si se cumple alguna de las condiciones anteriores, se muestra un mensaje de advertencia.

De lo contrario, se recorre la lista de dulces y se busca el dulce con el código almacenado en contenido8.

Si se encuentra el dulce, se elimina de la lista.

Se muestra un mensaje indicando que el producto ha sido eliminado.

Se limpia el campo de texto.

Se oculta el panel de eliminación y se muestra el panel principal.

Se agrega el panel principal al contenedor.

*Si el origen del evento es el botón botonesPanelPrincipal[3], se ejecuta el siguiente bloque:*

Se oculta el panel principal y se muestra el panel de búsqueda.

Se agrega el panel de búsqueda al contenedor.

-----------------------------------------------------------------------------------------------------------------------------------------------

![Else-if 5](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/0f6bc5b1-8c06-4b06-8876-4d7659c769b3)

*Si el origen del evento es el botón botonBuscar, se ejecuta el siguiente bloque:*

Se obtiene el contenido del campo de texto areaTextoBuscar y se le aplica el método trim() para eliminar espacios en blanco.

Se verifica si el campo está vacío o si su longitud es menor que 6.

Si se cumple alguna de las condiciones anteriores, se muestra un mensaje de advertencia.

De lo contrario, se recorre la lista de dulces y se busca el dulce con el código almacenado en contenido9.

Si se encuentra el dulce, se actualizan las etiquetas con los datos del dulce.

*Si el origen del evento es el botón botonRegresar, se ejecuta el siguiente bloque:*

Se limpian los campos de texto y etiquetas relacionados con la búsqueda.

Se oculta el panel de búsqueda y se muestra el panel principal.

Se agrega el panel principal al contenedor.

*Si el origen del evento es el botón botonesPanelPrincipal[4], se ejecuta el siguiente bloque:*

Se recorre la lista de dulces y se muestra cada uno de ellos en el área de texto areaTextoListar.

Se oculta el panel principal y se muestra el panel de listado.

Se agrega el panel de listado al contenedor.

*Si el origen del evento es el botón botonRegresarListar, se ejecuta el siguiente bloque:*

Se limpia el área de texto areaTextoListar.

Se oculta el panel de listado y se muestra el panel principal.

Se agrega el panel principal al contenedor.

**FIN DEL CODIGO**