Kueski Pay is a payment method where you have the option to buy now and pay later in convenient biweekly installments, without the need to have a credit card.

To offer Kueski Pay in your store, you need to install its module, and this guide will show you how.

> [!IMPORTANT]
> Please note that to use Kueski Pay as a payment method, you must be registered as Kueski Pay Merchant. If you haven't done so yet, click on this [link](https://www.kueskipay.com/para-comercios/como-funciona#registra-a-tu-comercio).

# Before You Start
The requirements to install the _Kueski Pay_ payment method in PrestaShop are as follows:

* Download the _Kueski Pay_ module from the PrestaShop Marketplace. You can do this derectly by clicking on this [link](https://addons.prestashop.com/es/pago-tarjeta-carteras-digitales/51986-kueski-pay-compra-a-plazos-y-sin-tarjeta.html)

> [!TIP]
> Keep your **API KEY** and **API SECRET** provided by the Kueski team handy, as they will be requested during the [Configure Kueski Pay module section](https://github.com/kueski-dev/Dev-Center/wiki/Prestashop-(En)#configurar-módulo-de-kueski-pay).

# Install the Kueski Pay Module
The following steps are necessary to install the _Kueski Pay_ module on your PrestaShop platform and start using its payment method:

1. Log in to your PrestaShop dashboard.

2. In the left-hand menu, follow this path **Modules** -> **Module Manager**. 

3. Click the **Upload a Module** button. <br>
_A modal will open to select the file._
   
![install-module-prestashops](https://github.com/user-attachments/assets/293a63b3-bba4-44cb-a648-f6d4fca54109)

  

   <img width="800" alt="Imagen 1. Ejemplo paso 3" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/6a093638-a5c1-47eb-8969-0f3621457d0c">

   > _Imagen 1. Ejemplo paso 3_

4. Seleccionar el archivo del módulo de _Kueski Pay_<br>
_La instalación iniciará automáticamente._

> [!IMPORTANT]
> El archivo que se sube tiene que ser en formato **.zip** <br>
> Si el archivo se descomprimió al descargarse, es necesario comprimirlo de nuevo antes de subirlo a PrestaShop.

:white_check_mark: **El módulo de _Kueski Pay_ está instalado.**

# Configurar módulo de Kueski Pay

Cuando tengamos el módulo instalado el siguiente paso es configurar _Kueski Pay_.

1. Dar click al botón **Configurar**.

   <img width="400" alt="Imagen 2. Ejemplo paso 1" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/890ad5dd-0aee-47f7-ae15-c181a5f14256">

   > _Imagen 2. Ejemplo paso 1_

2. Mandar el URL de conciliación del campo **Notificaciones** al personal de Kueski que proporcionó esta guía de instalación.

     <img width="400" alt="Imagen 3. Ejemplo paso 2" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/6522d306-aaf0-46c7-ba8b-e4da09603d43">

     > _Imagen 3. Ejemplo paso 2_

> [!CAUTION]
> Es necesario que Kueski tenga tu URL de conciliación, ya que es necesario para el correcto funcionamiento del método de pago.


3. Llenar los campos con la siguiente información:
   * **API KEY**: `{{API KEY}}`
   * **API SECRET**: `{{API SECRET}}`
   * **Activar Sandbox**: `No`
   * **Estado de una Orden Aceptada**: `Pago aceptado`
   * **Estado de una Orden con Error o Pago Inválido**: `Error en pago`
   * **Activar Log**: `Sí`
     > Este toggle es necesario que este activo. Permite ver los logs en caso de haber un error.

     <img width="800" alt="Imagen 4. Ejemplo paso 3" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/50baac2f-ba6a-421b-a031-a74f0a590b63">

     > _Imagen 4. Ejemplo paso 3_

4. Dar click al botón **Guardar cambios** ubicado en la parte inferior.

:tada: **El módulo de _Kueski Pay_ ya está configurado y listo para usar en el comercio.**

# Configurar widget de Kueski Pay

Los siguientes pasos a seguir son para configurar el widget _Kueski Pay_ en la plataforma de PrestaShop. 

> [!NOTE]
> El widget _Kueski Pay_ será visible en automático al completar los pasos de la sección [Configurar módulo de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/PrestaShop#configurar-m%C3%B3dulo-de-kueski-pay) en la página de producto, carrito de compras y checkout.

1. Ingresar a la configuración del módulo de _Kueski Pay_ en PrestaShop:
   * _Ingresar a tu panel de PrestaShop._
   * _En el menú del lado izquierdo, seguir el siguiente flujo **Módulos** -> **Administrador de módulos** -> **Payment**._ 
   * _Dar click al botón **Configurar** en la sección **Kueski Pay**._

2. Llenar los campos con la siguiente información:
   * **Color del widget**: `Negro`
   * **Color del widget en el carrito**: `Negro`
   * **Color del widget en el checkout**: `Negro`
     > En dado caso que el tema de tu tienda sea de color negro deberás de seleccionar `Blanco` en los tres campos anteriores.
   * **Tamaño de fuente del widget**: `12px`
     > Esta opción es para definir el tamaño del texto del widget _Kueski Pay_, puedes elegir entre `12px`, `14px` y `16px`. El valor por default es `12px`
   * **Alineación del texto**: `Izquierda`
     > Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Izquierda` y `Derecha`. El valor por default es `Izquierda`

     <img width="1000" alt="Imagen 1. Ejemplo paso 2" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/27a9765d-846b-426a-a2c3-bfe3e24fc966">

     > _Imagen 1. Ejemplo paso 2_

3. Dar click al botón **Guardar cambios** ubicado en la parte inferior.

✅ **El widget _Kueski Pay_ ya es visible con la configuración seleccionada.**


