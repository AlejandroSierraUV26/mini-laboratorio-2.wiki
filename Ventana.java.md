Se importaron las siguientes librerias para poder hacer la gráfica (se eligió hacerla a mano), las importamos una a una para mayor recursividad.
![Librerias](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/9ed14d31-6154-4bdc-8412-f4a14f8e7c11)

Este sería el main en el cual se inicializa la ventana y también para que sea visible: 
![Main](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/76c9d13d-0136-424d-88b6-89c3745fc0f0)

Aquí se inicializan todos los componentes a usar
![Niidea](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/00bc8762-d22b-42aa-b1d6-07f2a397c66c)

Se le hace un constructor a la ventana, se define su tamaño (500x500), también se le define el titulo y se le dice que no es redimensionable
![Constructor ventana](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/839e9e96-61d3-4821-861d-f33717dce496)

**Apartir de aqui se documentará "private void iniciarComponentes()"**

Creación del panel principal:
Se crea un nuevo objeto JPanel llamado "panelPrincipal" y se agrega al contenedor principal de la interfaz gráfica.
![Creacion](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/a1072c22-3439-4846-aec2-7f26f59e6a76)

Configuración de la imagen de fondo: Se carga una imagen llamada "Rincon_Dulce.jpg" ubicada en el directorio "/imagen" y se crea un JLabel llamado "logoRinconDulce" para mostrar la imagen.
![logo](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/eb39298b-448e-4f68-ada4-bf91f2c1296a)

Configuración de diseño del panel principal:Se establece el diseño del panel principal como una cuadrícula de 2 filas y 1 columna mediante GridLayout. El JLabel "logoRinconDulce" se agrega al panel principal. Además, se establece el color de fondo del panel principal como "#FFF3F9".
![Panelprincipal](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/6ba9b67e-5dbf-493d-af05-9468f9b183a4)

Creación de otros paneles y configuración de su diseño:Se crean dos paneles adicionales, "panelPrincipal2" y "panelPrincipal3". "panelPrincipal2" se configura con un diseño de BorderLayout, mientras que "panelPrincipal3" se configura con un diseño de cuadrícula de 5 filas y 1 columna.
![otro panel](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/5acfd52b-bf12-4583-89d8-67bb7b1dea4d)

Configuración de botones en el panel principal:Se itera a través de un arreglo de botones llamado "botonesPanelPrincipal" y se configuran sus propiedades. Cada botón se agrega al "panelPrincipal3" y se le asigna un ActionListener. Además, se establece la fuente, texto y borde de los botones, y se utiliza el color "#FFF3F9" para el borde.
![Botones](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/30ea87ae-9db5-45f2-ac6b-419ebdb2a7bd)

**se crean tres paneles adicionales llamados "panelEspacioDerecha", "panelEspacioIzquierda" y "panelEspacioAbajo".**

Configuración del tamaño preferido de los paneles:Se establece el tamaño preferido de "panelEspacioDerecha" y "panelEspacioIzquierda" con una anchura de 160 píxeles y altura de 0 píxeles (lo que significa que se ajustará automáticamente). Para "panelEspacioAbajo", se establece un ancho de 0 píxeles y una altura de 20 píxeles.
![paneles](https://github.com/AlejandroSierraUV26/mini-laboratorio-2/assets/105499615/1072a647-c486-48f7-9add-037375106f4b)


