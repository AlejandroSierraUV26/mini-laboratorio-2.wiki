Se importaron las siguientes librerias para poder hacer la gráfica (se eligió hacerla a mano), las importamos una a una para mayor recursividad.
![Librerias](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9ed14d31-6154-4bdc-8412-f4a14f8e7c11)

Este sería el main en el cual se inicializa la ventana y también para que sea visible: 
![Main](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/76c9d13d-0136-424d-88b6-89c3745fc0f0)

Aquí se inicializan todos los componentes a usar
![Niidea](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/00bc8762-d22b-42aa-b1d6-07f2a397c66c)

Se le hace un constructor a la ventana, se define su tamaño (500x500), también se le define el titulo y se le dice que no es redimensionable
![Constructor ventana](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/839e9e96-61d3-4821-861d-f33717dce496)

**Apartir de aqui se documentará "private void iniciarComponentes()"**

![principal](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/f70c79c4-86a7-48a6-aa2e-69a2849f6435)
En este código, se están configurando y agregando componentes al panel principal de la interfaz gráfica. A continuación, se explica cada parte:

Creación del panel principal: Se crea un nuevo objeto JPanel llamado "panelPrincipal" y se agrega al contenedor principal de la interfaz gráfica.
![a](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/8d110a03-5079-46b8-a19e-6f909518ef29)

Configuración de la imagen de fondo: Se carga una imagen llamada "Rincon_Dulce.jpg" ubicada en el directorio "/imagen" y se crea un JLabel llamado "lo
goRinconDulce" para mostrar la imagen.
![e](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a615277c-550a-44ef-a120-59b338c7d4c6)

Configuración de diseño del panel principal: Se establece el diseño del panel principal como una cuadrícula de 2 filas y 1 columna mediante GridLayout. El JLabel "logoRinconDulce" se agrega al panel principal. Además, se establece el color de fondo del panel principal como "#FFF3F9".
![o](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a2daeea2-7451-413a-b4c8-4a510e98db2d)

Creación de otros paneles y configuración de su diseño: Se crean dos paneles adicionales, "panelPrincipal2" y "panelPrincipal3". "panelPrincipal2" se configura con un diseño de BorderLayout, mientras que "panelPrincipal3" se configura con un diseño de cuadrícula de 5 filas y 1 columna.
![u](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/02b9e23c-c1a8-4312-b61b-c39a935397c1)

Configuración de botones en el panel principal: Se itera a través de un arreglo de botones llamado "botonesPanelPrincipal" y se configuran sus propiedades. Cada botón se agrega al "panelPrincipal3" y se le asigna un ActionListener. Además, se establece la fuente, texto y borde de los botones, y se utiliza el color "#FFF3F9" para el borde.
![Botones](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/30ea87ae-9db5-45f2-ac6b-419ebdb2a7bd)

**se crean tres paneles adicionales llamados "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo".**

Configuración del tamaño preferido de los paneles: Se establece el tamaño preferido de "panelEspacioDerecha" y "panelEspacioIzquierda" con una anchura de 160 píxeles y altura de 0 píxeles (lo que significa que se ajustará automáticamente). Para "panelEspacioAbajo", se establece un ancho de 0 píxeles y una altura de 20 píxeles.
![ah](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/b2fdfe95-449f-44c4-a6a6-9c20bdb4374d)

Configuración del color de fondo de los paneles: Se establece el color de fondo de "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo" como "#FFF3F9".
![eh](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/1dfb7c93-011a-4b21-a88a-37e227124e68)

Agregación de los paneles al panel principal: Se agregan los paneles "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo" al "panelPrincipal2" utilizando distintas regiones del BorderLayout. Luego, se agrega "panelPrincipal3" en la región central de "panelPrincipal2". Finalmente, se agrega "panelPrincipal2" al "panelPrincipal".
![oh](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/6a772023-eb3a-4bd4-b7e8-634c9652e7f9)

Creación y configuración del panel de inserción, panel de etiquetas y de las áreas de texto: Se crea un nuevo objeto JPanel llamado "panelInsertar" con un BorderLayout. Se crea un nuevo objeto JPanel llamado "panelInsertarEtiquetas" con un GridLayout de 4 filas y 2 columnas. Además, se establece el color de fondo del panel como "#FFF3F9". Se crean tres objetos JTextArea llamados "areaTextoNombre", "areaTextoPrecio" y "areaTextoCantidad". Además, se establece la fuente de texto para cada una con "Arial" y tamaño 25 en negrita.
![insert](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/517738ac-bfeb-4310-8fd7-8a47db4b2fca)

Creación y configuración de las barras de desplazamiento y la configuración de JComboBox: Se crean tres objetos JScrollPane para cada JTextArea, permitiendo la barra de desplazamiento horizontal pero no la vertical. Luego se establecen los bordes de cada JScrollPane con un borde personalizado. Se crea un nuevo objeto JComboBox llamado "categorias" con las opciones proporcionadas en un arreglo llamado "opciones". Se establece el borde y la fuente del JComboBox, y se agrega un ActionListener para manejar los eventos de selección.
![scrolp](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5f1f7747-3053-4e57-ba85-65f5462f9741)

-----------------------------------------------------------------------------------------------------------------------------------------------

se realiza un bucle para crear etiquetas y agregarlas al panel "panelInsertarEtiquetas" en función del valor de la variable "i". Se configuran propiedades como el texto, la fuente y la alineación horizontal de las etiquetas.
![Bucle1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5369abe3-31c7-46d1-953f-b28c9799ed4a)

-----------------------------------------------------------------------------------------------------------------------------------------------

![etiqueta](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/50c367ff-e145-4b11-addf-09b757cdcf14)
En este fragmento de código se crean y configuran componentes adicionales para la interfaz gráfica. A continuación se describe cada parte:

Creación y configuración de un botón: Se crea un nuevo objeto JButton llamado "botonEnviarInsertar" con el texto "Enviar". Además, se agrega un ActionListener para manejar los eventos de acción del botón.
![AA](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/7368f5a0-e359-4b42-ae10-f7110c679881)

Se agregan los componentes al panel "panelInsertar": Se agrega el panel "panelInsertarEtiquetas" en la región central del panel "panelInsertar" utilizando el BorderLayout. Luego, se agrega el botón "botonEnviarInsertar" en la región sur del panel "panelInsertar".
![AE](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/81e7283d-e057-40f1-a773-84040160c6bb)

Creación y configuración de paneles adicionales: Se crean tres nuevos objetos JPanel llamados "panelActualizar", "panelActualizarDatos" y "panelActualizarOpciones" con distintos diseños de GridLayout. Luego, se establece el color de fondo de cada panel como "#FFF3F9".
![AI](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9fdcfcec-117e-44f6-80b5-4fd9cae1c49e)

Creación y configuración de una etiqueta: Se crea un nuevo objeto JLabel llamado "etiquetaActualizar" con el texto "Ingrese el codigo". Además, se establece la fuente de la etiqueta como "Arial" y tamaño 40 en negrita, y se configura la alineación horizontal al centro.
![AO](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5a224d5a-cd51-4596-97f5-b321e693910f)

-----------------------------------------------------------------------------------------------------------------------------------------------

![Jmm](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/06279100-05f1-44ad-a080-b0718446df00)
En este fragmento de código se crean y configuran componentes adicionales para la interfaz gráfica. A continuación se describe cada parte:

Creación y configuración de un área de texto: Se crea un nuevo objeto JTextArea llamado "areaTextoActualizar". Se establece un borde personalizado utilizando el método "createLineBorder" de la clase BorderFactory. Además, se establece la fuente de texto como "Arial" y tamaño 50 en negrita. Se agrega un KeyListener para controlar la longitud máxima de texto permitida (6 caracteres).
![Areatextoactualizar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/ae17e6df-ef84-4d7d-afc7-a67cd31f8773)

Creación y configuración de un botón: Se crea un nuevo objeto JButton llamado "botonEnviarActualizar" con el texto "Enviar". Se agrega un ActionListener para manejar los eventos de acción del botón. Se establece un borde personalizado utilizando el método "createLineBorder" de la clase BorderFactory. Además, se establece la fuente del botón como "Arial" y tamaño 30 en negrita.
![Botonenviaractualizar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9eeed5d0-0c86-487d-a3b4-86cd5505a05b)

Agregación de componentes al panel "panelActualizar": Se agrega la etiqueta "etiquetaActualizar", el área de texto "areaTextoActualizar" y el botón "botonEnviarActualizar" al panel "panelActualizar".

![panelActualizar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/c2920d7c-1b5b-4e65-b342-dcdf1dda8d8f)

Creación y configuración de una etiqueta: Se crea un nuevo objeto JLabel llamado "etiquetaActualizarDatos" con el texto "CODIGO". Además, se establece la fuente de la etiqueta como "Arial" y tamaño 40 en negrita, y se configura la alineación horizontal al centro.
![etiquetaActualizarDatos](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/af2f36aa-483d-4913-b140-6599b249e48d)

-----------------------------------------------------------------------------------------------------------------------------------------------

![chebox](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/04c69074-202a-4220-ba3e-9d7e3e4b20be)

En este fragmento de código se crean y configuran varios objetos JCheckBox para la interfaz gráfica. A continuación se describe cada parte:

Creación y configuración de los objetos JCheckBox: Se crean tres objetos JCheckBox llamados "checkBox1", "checkBox2" y "checkBox3" con los textos "Nombre", "Precio" y "Cantidad" respectivamente.

![Creacionchebox](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/b30fe57f-b97e-4131-a5c9-5455e6b9d905)

Configuración del fondo y la fuente de los JCheckBox: Se establece el color de fondo de los JCheckBox como "#FFF3F9". También se configura la fuente de texto de los JCheckBox como "Arial" y tamaño 20 en negrita.
![Configuraciónchebox](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/2ca39b90-f2ca-42e6-80c3-8306ebf32e81)

**Configuración de los listeners de los JCheckBox:**

-Para checBox1: Se agrega un ItemListener al checkBox1. Cuando cambia su estado (seleccionado o deseleccionado), se verifica el estado del evento y se muestra u oculta el componente scroll4 en consecuencia.
![Checkbox1-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/19ec004d-5d29-44e9-bdd9-b55ec9fda44a)

-Para checBox2: Se agrega un ItemListener al checkBox2. Cuando cambia su estado, se muestra u oculta el componente scroll5 según el estado del evento.
![Checkbox2-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a9b91dfa-df00-4077-a052-de23f2ce788e)

-Para checBox3: Se agrega un ItemListener al checkBox3. Cuando cambia su estado, se muestra u oculta el componente scroll6 según el estado del evento.
![Checkbox3](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/4b33944a-9b21-4a9a-8383-3c346b83056f)

-----------------------------------------------------------------------------------------------------------------------------------------------

![Update](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/b9e211d6-d721-4e9b-87af-e3a875d1d4e1)
En este fragmento de código se crean y configuran varios componentes relacionados con la opción de actualizar opciones. A continuación se describe cada parte:

Creación y configuración de las etiquetas de relleno: Se crean dos objetos JLabel llamados "etiquetaRelleno1" y "etiquetaRelleno2". Estas etiquetas se utilizan para agregar relleno visual en la interfaz y se configuran con un fondo de color "#FFF3F9".
![EtiquetaRelleno](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a8a0b5be-592f-4f1c-8ba1-db9e0c3a386d)

Creación y configuración de las áreas de texto para actualizar opciones: Se crean tres objetos JTextArea llamados "areaTextoActualizarNombre", "areaTextoActualizarPrecio" y "areaTextoActualizarCantidad" para ingresar los valores actualizados de nombre, precio y cantidad respectivamente. Se configura la fuente de texto de las áreas de texto como "Arial" y tamaño 25 en negrita.
![CreacionAreaTexto](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/22f40db0-c3eb-4b79-ba8b-6d32839ea50e)

Creación y configuración de los componentes JScrollPane: Se crean tres objetos JScrollPane para habilitar la barra de desplazamiento horizontal en las áreas de texto. Cada objeto JScrollPane se asocia con el área de texto correspondiente. Además, se establece un borde alrededor de cada JScrollPane con un color de borde "#FFF3F9" y tamaño de borde 15.
![Scrollx](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/80c1aff2-5da1-4dfd-8e0b-0dc552072681)

Configuración del botón para enviar las opciones actualizadas: Se crea un objeto JButton llamado "botonEnviarActualizarOpciones" con el texto "Enviar". Se agrega un ActionListener al botón para manejar los eventos de clic. Además, se establece la fuente de texto y el borde del botón.
![BotonenviarActualizaropciones](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/49e36e25-e49b-4530-8995-ea29ab3311c2)

Configuración de la visibilidad de los componentes scroll4, scroll5 y scroll6: Se establece la visibilidad de los componentes scroll4, scroll5 y scroll6 como "false", lo que significa que estarán ocultos inicialmente.

![Scrollxvisibles](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/84021347-9070-440c-9b9d-d8f0c0ac06a6)

-----------------------------------------------------------------------------------------------------------------------------------------------

![delete](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/8af876ca-0266-4b43-872a-5c1c1617c315)
En este fragmento de código se continúa con la creación y configuración de componentes relacionados con la opción de eliminar. A continuación se describe cada parte:

Configuración del panel para las opciones de actualización: Se agregan los componentes checkbox (checkBox1, checkBox2, checkBox3), scroll (scroll4, scroll5, scroll6) y el botón (botonEnviarActualizarOpciones) al panelActualizarOpciones.
![ActualizarOptions](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/ef7aca02-573f-4f57-8a48-29941e3fd3f5)

Configuración del panel para los datos de actualización: Se agregan la etiqueta etiquetaActualizarDatos y el panel panelActualizarOpciones al panelActualizarDatos.
![ActualizarDatos](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/22d0d371-7eb3-430c-9625-a95c6a37c436)

Configuración del panel para la opción de eliminar: Se crea un nuevo panel llamado panelEliminar con un layout BorderLayout y se establece el color de fondo como "#FFF3F9".

![panelEliminar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/05e627f0-b6e5-4855-9de7-d9e3bfcc106c)

Configuración de la etiqueta y área de texto para el código a eliminar: Se crea la etiqueta etiquetaEliminar con el texto "Ingrese el código" y se configura su fuente y alineación. Se crea también un área de texto llamada areaTextoEliminar con un borde personalizado y una fuente de texto. Se agrega un KeyListener a areaTextoEliminar para limitar la longitud del texto a 6 caracteres.
![delete4](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a75fdc11-7847-41e2-877d-34987d97d4bc)

Configuración del botón para eliminar: Se crea un botón llamado botonEliminar con el texto "Eliminar". Se agrega un ActionListener al botón y se configura su borde y fuente de texto.
![botonEliminar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/28dec48a-384e-46aa-a125-779a724676a6)

Agregar componentes al panel de eliminación: Se agregan la etiqueta etiquetaEliminar en la parte norte (NORTH), el área de texto areaTextoEliminar en el centro (CENTER) y el botón botonEliminar en la parte sur (SOUTH) del panelEliminar.
![panelEliminar1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5c0edf34-a5dd-461f-af7b-4dd5b3f6f04f)

-----------------------------------------------------------------------------------------------------------------------------------------------

![search1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/1a0f21c5-fced-432b-8ba3-e8a7a26afd42)
![search2](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/3f076141-55de-4143-876d-c46c8750b17c)
En este fragmento de código se crean y configuran los componentes relacionados con la opción de búsqueda. A continuación se describe cada parte:

Configuración de los paneles: Se crean los paneles panelBuscar, panelBuscarSuperior y panelBuscarInferior con los layouts GridLayout correspondientes. Se establece el color de fondo del panelBuscarSuperior como "#FFF3F9".
![panelBuscar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/c5682b15-bbac-4ecc-9c34-fb1717444969)

Configuración de la etiqueta y área de texto para el código de búsqueda: Se crea la etiqueta etiquetaBuscar con el texto "Ingrese el código" y se configura su fuente y alineación. Se crea también un área de texto llamada areaTextoBuscar con un borde personalizado y una fuente de texto. Se agrega un KeyListener a areaTextoBuscar para limitar la longitud del texto a 6 caracteres.
![buscar1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/931bb9cf-1ce8-4433-ae01-6d3b481b773a)

Configuración del botón de búsqueda: Se crea un botón llamado botonBuscar con el texto "Buscar". Se agrega un ActionListener al botón y se configura su borde y fuente de texto.
![botonBuscar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/056e76ff-2446-4e6a-b0d8-2384d9995e6d)

Configuración de las etiquetas y botón de regreso: Se crean las etiquetas etiquetaBuscarNombre, etiquetaBuscarCategoria, etiquetaBuscarCantidad y etiquetaBuscarPrecio con la configuración de fuente y alineación. Se crea también un botón llamado botonRegresar con el texto "Regresar" y se agrega un ActionListener al botón.
![etiquetas](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/4a3f8638-c69a-4ab6-9f15-b361e306532c)

Agregar componentes a los paneles: Se agregan los componentes correspondientes a los paneles panelBuscarSuperior y panelBuscarInferior. Luego, se agregan los paneles al panel principal panelBuscar.

![superior](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/2b2f4bbd-1c87-4fe9-baac-eb9943e53789)
![inferior](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/76f9a841-6953-41b7-9c53-36b1eb11523c)

-----------------------------------------------------------------------------------------------------------------------------------------------

![Panellistar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/e2a5e6f4-6f52-41d2-9f76-0a93ca34486d)
En este fragmento de código se crean y configuran los componentes relacionados con la opción de listar. A continuación se describe cada parte:

Configuración del panel:

![Panellistar1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/c3812bb9-1987-43c4-a10a-804d4d701eb9)

Configuración del área de texto y el scroll: Se crea un área de texto llamada areaTextoListar y se configura como no editable y con un color de fondo personalizado. Se establece también la fuente de texto. Luego, se crea un JScrollPane llamado scroll7 que contiene el área de texto. El scroll se configura para mostrar la barra vertical siempre y la barra horizontal nunca.
![scroll7](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/1bd9ee43-0531-4c23-8da1-96d4b81bb08a)

Configuración del botón de regreso: Se crea un botón llamado botonRegresarListar con el texto "Regresar". Se agrega un ActionListener al botón.
![botonregresar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/913926b5-ea73-4634-9192-c4a7a96607c0)

Agregar componentes al panel: Se agrega el scroll al panel en la posición central y se agrega el botón de regreso en la posición sur.
![panelListar3](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/4748a6b5-b622-4b4d-80c0-9efb0ce20426)
