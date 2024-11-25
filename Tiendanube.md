Kueski Pay es un método de pago donde tienes la opción de comprar ahora y pagar después en cómodas quincenas, sin la necesidad de tener una tarjeta de crédito. 🌱

Para ofrecer Kueski Pay en tu tienda en línea debes instalar su aplicación, en esta guía encontrarás la información necesaria para completar la instalación.
Los contenidos que se incluyen en esta guía son los siguientes:

- [Antes de iniciar](https://github.com/kueski-dev/Dev-Center/wiki/Tiendanube#antes-de-iniciar)
- [Instalar aplicación (método de pago)](https://github.com/kueski-dev/Dev-Center/wiki/Tiendanube#instalar-aplicaci%C3%B3n-de-kueski-pay)
  - [Configurar aplicación](https://github.com/kueski-dev/Dev-Center/wiki/Tiendanube#configurar-aplicaci%C3%B3n-de-kueski-pay)
- [Configurar widget](https://github.com/kueski-dev/Dev-Center/wiki/Tiendanube#configurar-widget-de-kueski-pay)

# Antes de iniciar
Los requisitos para instalar el método de pago _Kueski Pay_ en Tiendanube son los siguientes:

* Tener un plan Tiendanube `Básico` o superior, consulta planes y precios dando click en [este enlace](https://www.tiendanube.com/mx/planes-y-precios).
* `Pedir teléfono de contacto` en las Opciones del checkout:
  * Ingresar al administrador de tu Tiendanube. 
  * En el menú del lado izquierdo, seguir el siguiente flujo **Configuración** -> **Opciones del checkout**.
  * Seleccionar la casilla **Pedir teléfono de contacto**. 

       <img width="600" alt="Imagen 1. Casilla para pedir teléfono de contacto" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/69261820-282a-4891-ac32-6834df6cda55">

       > _Imagen 1. Casilla para pedir teléfono de contacto_

  * Dar click al botón **Guardar** ubicado en la parte superior o inferior. 

> [!CAUTION]
> **Es indispensable configurar las _Opciones del checkout_ de tu Tiendanube para que el método de pago _Kueski Pay_ se muestre en el checkout.**

> [!TIP]
> Tener a la mano la llave **API KEY** y **API SECRET** proporcionada por el equipo de Kueski, ya que serán solicitadas durante la sección [Configurar aplicación de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/Tiendanube#configurar-aplicación-de-kueski-pay).

# Instalar aplicación de Kueski Pay

Los siguientes pasos a seguir son necesarios para instalar la aplicación de _Kueski Pay_ en tu plataforma de Tiendanube y poder hacer uso de su método de pago.

1. Buscar la aplicación _Kueski Pay_ en la tienda de aplicaciones de Tiendanube, puedes hacerlo directamente dando click a [este enlace](https://www.tiendanube.com/mx/tienda-aplicaciones-nube/kueski-pay).  
2. Dar click al botón **Instalar aplicación**.

   <img width="600" alt="Imagen 2. Ejemplo paso 2" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/8f88693b-1da9-46e0-a053-6d2ae5567cda">

   > _Imagen 2. Ejemplo paso 2_

3. Dar click al botón **Aceptar y empezar a usar**. <br>

   <img width="300" alt="Imagen 3. Ejemplo paso 3" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/8260bf70-f0cb-4d39-9ef5-e588105f7f59">

   > _Imagen 3. Ejemplo paso 3_

Una vez aceptados los permisos se abrirá la pantalla de configuración de _Kueski Pay_. 

## Configurar aplicación de Kueski Pay
Cuando tengamos la aplicación **Kueski Pay** instalada el siguiente paso es configurar el método de pago.

1. Llena los campos con la siguiente información:
   * **API pública:** `{{API KEY}}`
   * **API secreta:** `{{API SECRET}}`

      <img width="300" alt="Imagen 4. Ejemplo paso 1" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/6e098214-706b-40dd-9159-f46385868d7a">

      > _Imagen 4. Ejemplo paso 1_

2. Dar click al botón **Ingresar**.

   <img width="300" alt="Imagen 5. Ejemplo paso 2" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/d072c37f-c156-48f5-8dc2-5df87f7f0d51">

   > _Imagen 5. Ejemplo paso 2._

> [!IMPORTANT]
> Se mostrará el mensaje de éxito **Pudimos crear el proveedor de pagos de manera satisfactoria** si la instalación fue realizada correctamente.

🎉 **La aplicación de _Kueski Pay_ ya está configurada y lista para usar en el comercio.**

# Configurar widget de Kueski Pay

Los siguientes pasos a seguir son para configurar el widget _Kueski Pay_ en la plataforma de Tiendanube. 

> [!NOTE]
> El widget _Kueski Pay_ será visible en automático al completar los pasos de la sección [Instalar aplicación de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/Tiendanube#instalar-aplicaci%C3%B3n-de-kueski-pay) en la página de producto y carrito de compras.

1. Ingresar al administrador de tu Tiendanube. 
2. En el menú del lado izquierdo, seguir el siguiente flujo **Ventas** -> **Lista de ventas**.
3. Dar click al botón **Aplicaciones**.
4. Dar click a la opción **Kueski Pay - Configura tu Widget**.

   <img width="1000" alt="Imagen 1. Ejemplo paso 2, 3 y 4" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/e63d35fc-920a-42db-9289-d3c06b815fce">

   > _Imagen 1. Ejemplo paso 2, 3 y 4_

5. Llenar los campos con la siguiente información:
   * **Modo oscuro**: `No`
     > En dado caso que el tema de tu tienda sea de color negro deberás de seleccionar `Si`.
   * **Tamaño de fuente**: `12`
     > Esta opción es para definir el tamaño del texto del widget _Kueski Pay_, puedes elegir entre `12`, `14` y `16`. El valor por default es `12`
   * **Alineacion de texto**: `Izquierda`
     > Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `Izquierda`, `Centro` y `Derecha`. El valor por default es `Izquierda`

      <img width="300" alt="Imagen 2. Ejemplo paso 5" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/b52b7105-5da3-477e-8c3f-c0bb7a69e30f">

      > _Imagen 2. Ejemplo paso 5_

6. Dar click al botón **Guardar**.

✅ **El widget _Kueski Pay_ ya es visible con la configuración seleccionada.**
