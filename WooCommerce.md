Kueski Pay es un método de pago donde tienes la opción de comprar ahora y pagar después en cómodas quincenas, sin la necesidad de tener una tarjeta de crédito. :seedling:

Para ofrecer Kueski Pay en tu tienda en línea debes instalar su plugin, en esta guía encontrarás la información necesaria para completar la instalación. <br>
Los contenidos que se incluyen en esta guía son los siguientes:

- [Antes de iniciar](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versi%C3%B3n)#antes-de-iniciar)
- [Instalar plugin (método de pago)](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versi%C3%B3n)#instalar-plugin-de-kueski-pay)
  - [Configurar plugin](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versi%C3%B3n)#configurar-plugin-de-kueski-pay)
  - [Configurar widget](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versi%C3%B3n)#configurar-widget-de-kueski-pay)
- [Actualizar plugin](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versi%C3%B3n)#actualizar-plugin-de-kueski-pay)


# Antes de iniciar
Los requisitos para instalar el método de pago _Kueski Pay_ en WooCommerce son los siguientes:

* Versión WooCommerce: `>= 7.6`
* Versión WordPress: `>= 6.2 `
* Versión PHP: `>= 7.4 `

> [!TIP]
> Tener a la mano la llave **API KEY** proporcionada por el equipo de Kueski, ya que serán solicitadas durante la sección [Configurar plugin de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce#configurar-plugin-de-kueski-pay).

# Instalar plugin de Kueski Pay

> [!CAUTION]
> **Si al momento de seguir esta guía de instalación su plugin de _Kueski Pay_ es igual o menor a la versión `2.3.1`, es obligatorio notificar al personal de Kueski que proporcionó esta guía indicando que se ha actualizado a la nueva versión. <br> 
Ya que de haber una configuración diferente en nuestro sistema, causará errores en el funcionamiento de Kueski Pay.**

Los siguientes pasos a seguir son necesarios para instalar el plugin de _Kueski Pay_ en tu plataforma de WooCommerce y poder hacer uso de su método de pago. 

1. Ingresar a tu panel de WordPress.
2. En el menú del lado izquierdo, dar click a **Plugins**.
3. Dar click al botón **Agregar nuevo plugin**.

   <img width="750" alt="Imagen 1. Ejemplo paso 2 y 3" src="https://github.com/user-attachments/assets/0a7366a7-9ef1-4bed-bcce-5feb81cb420f">

   > _Imagen 1. Ejemplo paso 2 y 3_

4. Escribir la palabra `kueski` en la barra de búsqueda.
5. Dar click al botón **Instalar ahora**, en el plugin **KueskiPay Gateway**.

   <img width="750" alt="Imagen 2. Ejemplo paso 4 y 5" src="https://github.com/user-attachments/assets/7f089ff2-3004-492b-bb89-87a759540a40">

   > _Imagen 2. Ejemplo paso 4 y 5_

6. Dar click al botón **Activar**.

   <img width="400" alt="Imagen 3. Ejemplo paso 6" src="https://github.com/user-attachments/assets/bbf475a4-9a3b-47fe-992a-8dc563369bd4">

   > _Imagen 3. Ejemplo paso 6_

:white_check_mark: **El plugin de _Kueski Pay_ está instalado.**

## Configurar plugin de Kueski Pay

> [!IMPORTANT]
> **Para continuar con las siguientes instrucciones, es necesario que el plugin de _Kueski Pay_ sea igual o mayor a la versión `2.3.2`. Si aún no has hecho la actualización, da click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).**

Cuando tengamos el plugin **KueskiPay Gateway** instalado el siguiente paso es configurar el método de pago.

1. Dar click a la opción **Configuración** en el plugin **KueskiPay Gateway.**

   <img width="600" alt="Imagen 1. Ejemplo paso 1" src="https://github.com/user-attachments/assets/29941dc2-f910-4ccd-86b9-5f95a5c3770e">

   > _Imagen 1. Ejemplo paso 1_

2. Llenar los campos con la siguiente información:
   * **Activar**: :white_check_mark:
   * **Key API de Kueski:** `{{API KEY}}`
   * **Dejar los pedidos con el pago aceptado en completado:** :black_square_button:
      > Esta casilla se recomienda dejarla vacía, ya que cambiará el estatus de la orden a _Completado_ en cuanto se procese el pago, aun si el envío no se ha hecho. 
   * **Modo Sandbox:** :black_square_button:
      > Esta casilla se deberá de estar vacía.

      <img width="900" alt="Imagen 2. Ejemplo paso 2" src="https://github.com/user-attachments/assets/82ff4d71-823f-453f-a9ac-a9a9f5226cba">

      > _Imagen 2. Ejemplo paso 2_

> [!CAUTION]
> No activar el **Modo Sandbox** ya que causará errores en el funcionamiento de _Kueski Pay_.

4. Dar click al botón **Guardar los cambios** ubicado en la parte inferior.

:tada: **El plugin de _Kueski Pay_ ya está configurado y listo para usar en el comercio.**

## Configurar widget de Kueski Pay

> [!IMPORTANT]
> **Para continuar con las siguientes instrucciones, es necesario que el plugin de _Kueski Pay_ sea igual o mayor a la versión `2.3.2`. Si aún no has hecho la actualización, da click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).**

Los siguientes pasos a seguir son para configurar el widget _Kueski Pay_ en la plataforma de WooCommerce. 

> [!NOTE]
> El widget _Kueski Pay_ será visible en automático al completar los pasos de la sección [Configurar plugin de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#configurar-widget-de-kueski-pay) en la página de producto y carrito de compras.

1. Ingresar a la configuración del plugin de _Kueski Pay_ en WooCommerce:
   * _Ingresar a tu panel de WordPress._
   * _En el menú del lado izquierdo, dar click a **Plugins**._
   * _Dar click a la opción **Configuración** en el plugin **KueskiPay Gateway**._

2. Llenar los campos con la siguiente información:
   * **Color del widget producto**: `Negro`
     > En dado caso que el tema de tu tienda sea de color negro deberás de seleccionar `Blanco`.
   * **Alineación del widget de producto**: `Izquierda`
     > Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Izquierda`, `Derecha` y `Centro`. El valor por default es `Izquierda`
   * **Ubicación de widget de producto**: `Price`
     > (Comercios con tema clásico) Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Price`, `After description`, `Meta info` y `Bottom`. El valor por default es `Price`
   * **Bloque de widget de producto**: `Price`
     > (Comercios con tema por bloques) Esta opción permitirá definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Price`, `Title` y `Add to Cart`. El valor por default es `Price`
   * **Color del widget carrito**: `Negro`
     > En dado caso que el tema de tu tienda sea de color negro deberás de seleccionar `Blanco`.
   * **Alineación del widget de carrito**: `Derecha`
     > Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Izquierda`, `Derecha` y `Centro`. El valor por default es `Derecha`
   * **Bloque de widget carrito**: `Summary`
     > (Comercios con tema por bloques) Esta opción permitirá definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Summary`, `Taxes`, `Checkout`, `Subtotal` y `Bottom`. El valor por default es `Summary`
   * **Tamaño de la fuente**: `12`
     > Esta opción es para definir el tamaño del texto del widget _Kueski Pay_, puedes elegir entre `12`, `14` y `16`. El valor por default es `12`

     <img width="600" alt="Imagen 1. Ejemplo paso 2" src="https://github.com/user-attachments/assets/2451369a-06fd-4d94-8fee-bee274f02659">

     > _Imagen 1. Ejemplo paso 2_

5. Dar click al botón **Guardar los cambios** ubicado en la parte inferior.

✅ **El widget _Kueski Pay_ ya es visible con la configuración seleccionada.**

# Actualizar plugin de Kueski Pay

> [!IMPORTANT]
> **Para continuar con las siguientes instrucciones, es necesario que el plugin de _Kueski Pay_ sea igual o mayor a la versión `2.3.2`. Si aún no has hecho la actualización, da click en [este enlace](https://github.com/kueski-dev/Dev-Center/wiki/WooCommerce-(Nueva-versión)#instalar-plugin-de-kueski-pay).**

En caso de tener el plugin instalado y desactualizado, será necesario seguir los siguientes pasos:

1. Ingresar a tu panel de WordPress.
2. En el menú del lado izquierdo, dar click a **Plugins**.
3. Buscar el plugin **KueskiPay Gateway**. <br>
   _Dar click a la opción **actualizar ahora**._

     <img width="800" alt="Imagen 1. Ejemplo paso 2 y 3" src="https://github.com/user-attachments/assets/60c72524-df88-4881-a3c1-01e5312b51c1">

     > _Imagen 1. Ejemplo paso 2 y 3_

4. Se mostrará el mensaje **¡Actualizado!** si la instalación fue realizada correctamente.

     <img width="600" alt="Imagen 2. Ejemplo paso 4" src="https://github.com/user-attachments/assets/28751617-4968-40bd-857b-e7c1c59b4e90">

     > _Imagen 2. Ejemplo paso 4_

🎉 **El plugin de _Kueski Pay_ ya está actualizado**.














