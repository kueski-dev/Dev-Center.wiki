Kueski Pay es un método de pago donde tienes la opción de comprar ahora y pagar después en cómodas quincenas, sin la necesidad de tener una tarjeta de crédito.

Para ofrecer Kueski Pay en tu comercio debes instalar su plugin, en esta guía te diremos como.

> [!IMPORTANT]
> Recuerda que para poder utilizar Kueski Pay como medio de pago, es necesario que estés afiliado como comercio de Kueski Pay. Si aún no lo has hecho, da click en [este enlace](https://www.kueskipay.com/para-comercios/como-funciona#registra-a-tu-comercio).

# Antes de iniciar

> [!CAUTION]
> Esta guía se encuentra deprecada y no debe ser utilizada como referencia. Para realizar la actualización del plugin correctamente, consulte la guía actualizada dando click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).

Los requisitos para instalar el método de pago _Kueski Pay_ en WooCommerce son los siguientes:

* Descargar el plugin de _Kueski Pay_ dando click en [este enlace](https://github.com/kueski-dev/Dev-Center/files/14921254/woocommerce-kueski.v1.3.1.zip)

> [!TIP]
> Tener a la mano la llave **API KEY** y **API SECRET** proporcionada por el equipo de Kueski, ya que serán solicitadas durante la sección [Configurar plugin de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce#configurar-plugin-de-kueski-pay).

# Instalar plugin de Kueski Pay

> [!CAUTION]
> Esta guía se encuentra deprecada y no debe ser utilizada como referencia. Para realizar la actualización del plugin correctamente, consulte la guía actualizada dando click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).

Los siguientes pasos a seguir son necesarios para instalar el plugin de _Kueski Pay_ en tu plataforma de WooCommerce y poder hacer uso de su método de pago. 

1. Ingresar a tu panel de WordPress.
2. En el menú del lado izquierdo, seguir el siguiente flujo **Plugins** -> **Agregar nuevo plugin**. <br>
3. Dar click al botón **Subir plugin**.

   <img width="600" alt="Imagen 1. Ejemplo paso 2 y 3" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/bb8cd9a8-d326-40d1-a146-405b15b5bd12">

   > _Imagen 1. Ejemplo paso 2 y 3_

4. Dar click al botón **Seleccionar archivo.** <br>
_Se abrirá un modal para seleccionar el archivo._

   <img width="600" alt="Imagen 2. Ejemplo paso 4" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/a3d60d77-069c-409a-8ff5-1bdf3af4ee73">

   > _Imagen 2. Ejemplo paso 4_

5. Seleccionar el archivo **kueski-WC8_v1.3.1.zip**

> [!IMPORTANT]
> El archivo que se sube tiene que ser en formato **.zip** <br>
> Si el archivo se descomprimió al descargarse, es necesario comprimirlo de nuevo antes de subirlo a WordPress.

6. Dar click al botón **Instalar ahora**.

   <img width="600" alt="Imagen 3. Ejemplo paso 6" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/1da3e4d0-0610-4008-9efe-de68736e29a4">

   > _Imagen 3. Ejemplo paso 6_

7. Dar click al botón **Activar plugin**.

   <img width="600" alt="Imagen 4. Ejemplo paso 7" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/0e6606b4-0a41-415c-9400-04b32c16bc58">

   > _Imagen 4. Ejemplo paso 7_

> [!IMPORTANT]
> En caso de tener instalado otra versión del plugin de _Kueski Pay_, es importante reemplazar el anterior con el que se acaba de subir. Dar click al botón **REEMPLAZAR EL ACTUAL CON EL SUBIDO**. Procedemos a seguir con los siguientes pasos de la guía. 

:white_check_mark: **El plugin de _Kueski Pay_ está instalado.**

# Configurar plugin de Kueski Pay

> [!CAUTION]
> Esta guía se encuentra deprecada y no debe ser utilizada como referencia. Para realizar la actualización del plugin correctamente, consulte la guía actualizada dando click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).

Cuando tengamos el plugin instalado el siguiente paso es configurar _Kueski Pay_.

1. Dar click a **Configuración** en la sección **KueskiPay Gateway.**

   <img width="600" alt="Imagen 5. Ejemplo paso 1" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/d1b17544-4d2b-4f41-8d96-8c1d1dda36e8">

   > _Imagen 5. Ejemplo paso 1_

2. Mandar el _URL de conciliación_ del campo **Manual de Configuración** al personal de Kueski que proporcionó esta guía de instalación.

   <img width="900" alt="Imagen 6. Ejemplo paso 2" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/ef5bfecc-a37a-453e-8231-bd49be33681e">

   > _Imagen 6. Ejemplo paso 2_

> [!CAUTION]
> Es necesario que Kueski tenga tu _URL de conciliación_, ya que es necesario para el correcto funcionamiento del método de pago.

3. Llenar los campos con la siguiente información:
   * **Activate**: :white_check_mark:
   * **Kueski API Key:** `{{API KEY}}`
   * **Kueski Secret Key:** `{{API SECRET}}`
   * **Leave orders with payment Accepted in Completed:** :black_square_button:
      > Esta casilla se recomienda dejarla vacía, ya que cambiará el estatus de la orden a _Completado_ en cuanto se procese el pago, aun si el envío no se ha hecho. 
   * **Debug Mode:** :white_check_mark:
      > Esta casilla es necesario que este seleccionada. Permite ver los logs en caso de haber un error.

      <img width="900" alt="Imagen 7. Ejemplo paso 3" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/daa75109-0eb0-42b7-a55d-6e949eddaaac">

      > _Imagen 7. Ejemplo paso 3_

4. Dar click al botón **Guardar los cambios** ubicado en la parte inferior.

:tada: **El plugin de _Kueski Pay_ ya está configurado y listo para usar en el comercio.**

# Configurar widget de Kueski Pay

> [!CAUTION]
> Esta guía se encuentra deprecada y no debe ser utilizada como referencia. Para realizar la actualización del plugin correctamente, consulte la guía actualizada dando click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).

Los siguientes pasos a seguir son para configurar el widget _Kueski Pay_ en la plataforma de WooCommerce. 

> [!NOTE]
> El widget _Kueski Pay_ será visible en automático al completar los pasos de la sección [Configurar plugin de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce#configurar-plugin-de-kueski-pay) en la página de producto, carrito de compras y checkout.

1. Ingresar a la configuración del plugin de _Kueski Pay_ en WooCommerce:
   * _Ingresar a tu panel de WordPress._
   * _En el menú del lado izquierdo, seguir el siguiente flujo **Plugins** -> **Plugins instalados**._ 
   * _Dar click a **Configuración** en la sección **KueskiPay Gateway**._

2. Llenar los campos con la siguiente información:
   * **Color del widget producto**: `Negro`
   * **Color del widget carrito**: `Negro`
   * **Color del widget checkout**: `Negro`
     > En dado caso que el tema de tu tienda sea de color negro deberás de seleccionar `Blanco` en los tres campos anteriores.
   * **Tamaño de la fuente**: `12`
     > Esta opción es para definir el tamaño del texto del widget _Kueski Pay_, puedes elegir entre `12`, `14` y `16`. El valor por default es `12`
   * **Tamaño de la fuente**: `Izquierda`
     > Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Izquierda` y `Derecha`. El valor por default es `Izquierda`

     <img width="600" alt="Imagen 1. Ejemplo paso 2" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/42ab58c0-cd79-49b3-bfc6-bc2592671159">

     > _Imagen 1. Ejemplo paso 2_

5. Dar click al botón **Guardar los cambios** ubicado en la parte inferior.

✅ **El widget _Kueski Pay_ ya es visible con la configuración seleccionada.**
