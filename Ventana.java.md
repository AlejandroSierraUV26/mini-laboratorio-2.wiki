Se importaron las siguientes librerias para poder hacer la gráfica (se eligió hacerla a mano), las importamos una a una para mayor recursividad.
![Librerias](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9ed14d31-6154-4bdc-8412-f4a14f8e7c11)

Este sería el main en el cual se inicializa la ventana y también para que sea visible: 
![Main](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/76c9d13d-0136-424d-88b6-89c3745fc0f0)

Aquí se inicializan todos los componentes a usar
![Niidea](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/00bc8762-d22b-42aa-b1d6-07f2a397c66c)

Se le hace un constructor a la ventana, se define su tamaño (500x500), también se le define el titulo y se le dice que no es redimensionable
![Constructor ventana](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/839e9e96-61d3-4821-861d-f33717dce496)

**Apartir de aqui se documentará "private void iniciarComponentes()"**

![principal](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5ef12613-d323-426e-a806-2865756deddd)
En este código, se están configurando y agregando componentes al panel principal de la interfaz gráfica. A continuación, se explica cada parte:

Creación del panel principal: Se crea un nuevo objeto JPanel llamado "panelPrincipal" y se agrega al contenedor principal de la interfaz gráfica.
![Creacion](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a1072c22-3439-4846-aec2-7f26f59e6a76)

Configuración de la imagen de fondo: Se carga una imagen llamada "Rincon_Dulce.jpg" ubicada en el directorio "/imagen" y se crea un JLabel llamado "logoRinconDulce" para mostrar la imagen.
![logo](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/eb39298b-448e-4f68-ada4-bf91f2c1296a)

Configuración de diseño del panel principal: Se establece el diseño del panel principal como una cuadrícula de 2 filas y 1 columna mediante GridLayout. El JLabel "logoRinconDulce" se agrega al panel principal. Además, se establece el color de fondo del panel principal como "#FFF3F9".
![Panelprincipal](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/6ba9b67e-5dbf-493d-af05-9468f9b183a4)

Creación de otros paneles y configuración de su diseño: Se crean dos paneles adicionales, "panelPrincipal2" y "panelPrincipal3". "panelPrincipal2" se configura con un diseño de BorderLayout, mientras que "panelPrincipal3" se configura con un diseño de cuadrícula de 5 filas y 1 columna.
![otro panel](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5acfd52b-bf12-4583-89d8-67bb7b1dea4d)

Configuración de botones en el panel principal: Se itera a través de un arreglo de botones llamado "botonesPanelPrincipal" y se configuran sus propiedades. Cada botón se agrega al "panelPrincipal3" y se le asigna un ActionListener. Además, se establece la fuente, texto y borde de los botones, y se utiliza el color "#FFF3F9" para el borde.
![Botones](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/30ea87ae-9db5-45f2-ac6b-419ebdb2a7bd)

**se crean tres paneles adicionales llamados "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo".**

Configuración del tamaño preferido de los paneles: Se establece el tamaño preferido de "panelEspacioDerecha" y "panelEspacioIzquierda" con una anchura de 160 píxeles y altura de 0 píxeles (lo que significa que se ajustará automáticamente). Para "panelEspacioAbajo", se establece un ancho de 0 píxeles y una altura de 20 píxeles.
![paneles](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/1072a647-c486-48f7-9add-037375106f4b)

Configuración del color de fondo de los paneles: Se establece el color de fondo de "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo" como "#FFF3F9".
![Colores](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/f444d017-4ecb-4ef6-82dc-3b0ac055315e)

Agregación de los paneles al panel principal: Se agregan los paneles "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo" al "panelPrincipal2" utilizando distintas regiones del BorderLayout. Luego, se agrega "panelPrincipal3" en la región central de "panelPrincipal2". Finalmente, se agrega "panelPrincipal2" al "panelPrincipal".
![Agregación](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/44ed87ac-6cbd-4d00-94f5-e596445faea4)

Creación y configuración del panel de inserción, panel de etiquetas y de las áreas de texto: Se crea un nuevo objeto JPanel llamado "panelInsertar" con un BorderLayout. Se crea un nuevo objeto JPanel llamado "panelInsertarEtiquetas" con un GridLayout de 4 filas y 2 columnas. Además, se establece el color de fondo del panel como "#FFF3F9". Se crean tres objetos JTextArea llamados "areaTextoNombre", "areaTextoPrecio" y "areaTextoCantidad". Además, se establece la fuente de texto para cada una con "Arial" y tamaño 25 en negrita.
![ohdios](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5838b0ee-ec9d-4805-9f5a-dcd6ed4dfb68)

Creación y configuración de las barras de desplazamiento y la configuración de JComboBox: Se crean tres objetos JScrollPane para cada JTextArea, permitiendo la barra de desplazamiento horizontal pero no la vertical. Luego se establecen los bordes de cada JScrollPane con un borde personalizado. Se crea un nuevo objeto JComboBox llamado "categorias" con las opciones proporcionadas en un arreglo llamado "opciones". Se establece el borde y la fuente del JComboBox, y se agrega un ActionListener para manejar los eventos de selección.
![Barras y JCombo](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/45c6c95d-a906-45b5-b046-746b6d1f1e78)

-----------------------------------------------------------------------------------------------------------------------------------------------

se realiza un bucle para crear etiquetas y agregarlas al panel "panelInsertarEtiquetas" en función del valor de la variable "i". Se configuran propiedades como el texto, la fuente y la alineación horizontal de las etiquetas.
![Bucle1](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5369abe3-31c7-46d1-953f-b28c9799ed4a)

-----------------------------------------------------------------------------------------------------------------------------------------------
![JUMMM](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/d4b926f8-f3bb-48fe-91e0-8d600c3540e4)
En este fragmento de código se crean y configuran componentes adicionales para la interfaz gráfica. A continuación se describe cada parte:

Creación y configuración de un botón: Se crea un nuevo objeto JButton llamado "botonEnviarInsertar" con el texto "Enviar". Además, se agrega un ActionListener para manejar los eventos de acción del botón.
![Enviar](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/3cd755e7-7834-4522-834e-a9a5cbe11f61)

Se agregan los componentes al panel "panelInsertar": Se agrega el panel "panelInsertarEtiquetas" en la región central del panel "panelInsertar" utilizando el BorderLayout. Luego, se agrega el botón "botonEnviarInsertar" en la región sur del panel "panelInsertar".
![agregación2](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/4861cfd2-8715-4c88-95d4-3471ba0d0b01)

Creación y configuración de paneles adicionales: Se crean tres nuevos objetos JPanel llamados "panelActualizar", "panelActualizarDatos" y "panelActualizarOpciones" con distintos diseños de GridLayout. Luego, se establece el color de fondo de cada panel como "#FFF3F9".
![agregación3](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/d5204ceb-bf48-4c39-8ed5-e7e1c2dd6021)

Creación y configuración de una etiqueta: Se crea un nuevo objeto JLabel llamado "etiquetaActualizar" con el texto "Ingrese el codigo". Además, se establece la fuente de la etiqueta como "Arial" y tamaño 40 en negrita, y se configura la alineación horizontal al centro.
![etiqueta](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/8d50e6ee-ed18-423f-8ae3-45283fe905f1)

-----------------------------------------------------------------------------------------------------------------------------------------------

![Jmm](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/06279100-05f1-44ad-a080-b0718446df00)
En este fragmento de código se crean y configuran componentes adicionales para la interfaz gráfica. A continuación se describe cada parte:

Creación y configuración de un área de texto: Se crea un nuevo objeto JTextArea llamado "areaTextoActualizar". Se establece un borde personalizado utilizando el método "createLineBorder" de la clase BorderFactory. Además, se establece la fuente de texto como "Arial" y tamaño 50 en negrita. Se agrega un KeyListener para controlar la longitud máxima de texto permitida (6 caracteres).
![area](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/c20be940-7c68-4a0b-8527-61d3178edbfc)

Creación y configuración de un botón: Se crea un nuevo objeto JButton llamado "botonEnviarActualizar" con el texto "Enviar". Se agrega un ActionListener para manejar los eventos de acción del botón. Se establece un borde personalizado utilizando el método "createLineBorder" de la clase BorderFactory. Además, se establece la fuente del botón como "Arial" y tamaño 30 en negrita.
![boton](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a3c7e38c-7931-4e6d-8789-999cff2cfc33)

Agregación de componentes al panel "panelActualizar": Se agrega la etiqueta "etiquetaActualizar", el área de texto "areaTextoActualizar" y el botón "botonEnviarActualizar" al panel "panelActualizar".
![add](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9144f2c2-12ea-4eb0-9241-bab89582ecaa)

Creación y configuración de una etiqueta: Se crea un nuevo objeto JLabel llamado "etiquetaActualizarDatos" con el texto "CODIGO". Además, se establece la fuente de la etiqueta como "Arial" y tamaño 40 en negrita, y se configura la alineación horizontal al centro.
![u](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/860cfb36-e3a1-43c0-b5de-8e3ffa2dda81)


