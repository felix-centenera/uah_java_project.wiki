#Logica de Compra y lista de Tareas.
##Cosas que quedan por hacer:
*Lógica de Compra de Productos
*Una vez creada la Serialización, usar las funciones encargados de subir y bajar los objetos del programa en todo el código (Según hemos hablado).
*Documentar todo el código y Hacer el JAVA DOC.

###Problema de Lógica de compra:

Tenemos la clase SalesData que se encarga de almacenar los objetos (venta) que recopilan la información de cada compra realizada por el Usuario.
Tenemos la clase Venta que se encarga de almacenar todos los datos respecto a la compra, en Strings, sus atributos son los siguientes:
	-ID: La compra lleva asociada un ID que se genera automáticamente en el constructor con la clase.
	-Fecha de confirmación de venta (LocalDatetime): se encarga de almacenar la fecha en el momento que salió (Me tendrás que generar la fecha, sin formato en el método que tienes que picar).
	-Usuario(String): almacena el nombre del Usuario.
	-Total: Almacena cuánto vale el pedido en total, es de tipo double y me lo tendrás que pasar para realizar el objeto.
	-Número de tarjeta de Usuario: almacena la Tarjeta de Crédito que se utilizó para generar la cuenta (me tendrás que hacer un getTargetadeCredito a Usuario y acceder al número de la tarjeta.
	-ProductList (Mas complicado): almacena nombre y numero de elementos que vas a comprar, respetando el siguiente formato "MacBookAirM1, 3/appleMacbookProM1, 213”, donde “MacBookAirM1” es el nombre seguido de una coma , (Espacio) , numero y barra Lateral(muy importante, en el código se usa para separar el String .split() tanto de la barra(“/”) ,como de la coma (“,”).

Por último, en SalesDataService tenemos métodos encargados de interactuar con la compra y el inventario de compra, como son las funciones IsLocalDateTImeinBBDD o getallSales …,además de las funciones de Serialización correspondientes a la clase SalesData.





¿Qué hay que hacer en el método asociado a realizar la Compra?
El método debe de encargarse de que una vez pulsado en el botón (método ActionPerformedEvent) se aplique la lógica a haber comprado algo, es decir el método deberá realizar las siguientes acciones en toda la aplicación:
En primer lugar deberá recopilar los datos de los productos , hacer la Lista String que corresponde al Atributo de Venta ProductList(respetando el formato), deberá hacer un jet a al Usuario logueado para saber el nombre y almacenarlo en un String, Calcular el total de la cesta y almacenarlo, pasar una fecha LocaldateTime(de ese mismo momento(LocalDateTime ahora = LocalDateTime.now()) sin formatear y en una String la Tarjeta de Credito.Una vez recogidos estos datos crear el objeto venta y almacenarlo en SalesData(inventario de ventas) , y llamar a la función para Serializarlo, y guardarlo en memoria no volátil.
Después debemos realizar las acciones de reducir el Stock del Producto en el Inventario(supongo que siempre tenemos Stock al menos para hacer la compra , por que ya se comprueba antes si disponemos de Stock suficiente para realizarla), una vez reducido los objetos modificados deberán ser guardados(Serialización), con su correspondiente método, generar la Factura llamándola con el método estático generateSaleDocument(String id) , que se encargara de generar el txt con la factura pintada y al que únicamente le tendremos que pasar el ID de la compra creada con anterioridad(aunque parezca redundante tener que pedirle que acceda de nuevo a hashMap teniéndolo fuera me parece Interesante porque así hace la comprobación de que esta dentro de SalesData, de todas formas siempre puedes modificar el método es sencillo), una vez realizados estos pasos la acción comprar ya se encontraría terminada, solo quedaría arrojar(A mi gusto) un JOptionPane de tipo INFORMATION MESSAGE , diciendo como que la compra a sido realizada , o gracias por comprar etc.
 
Cosas a tener en cuenta:
	-Puede ser que haya que realizar comprobaciones del tipo, ¿Tenemos Stock suficiente en el ProductInventory?
	-Puede ser que se me haya escapado algo, pero la funcionalidad creo que sería esa mas o menos.
Cosas que me parecen perder el Tiempo: 
	-Si no hay Stock poner en 0 no eliminar el producto, los productos siempre tienen que estar registrados aunque no tengan Stock eliminarlos supone demasiadas modificaciones.

Por ultimo, quiero proponer en el Loguin usar un JoptionPane de Error en caso de que no se encuentren resultados del usuario añadido en este, por que la aplicación no avisa de que se haya metido mal el Usuario y la contraseña.
