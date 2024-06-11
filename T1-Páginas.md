Kueski Pay es un método de pago donde tienes la opción de comprar ahora y pagar después en cómodas quincenas, sin la necesidad de tener una tarjeta de crédito.

Para ofrecer Kueski Pay en tu comercio debes instalar su aplicación, en esta guía te diremos como.

> [!IMPORTANT]
> Recuerda que para poder utilizar Kueski Pay como medio de pago, es necesario que estés afiliado como comercio de Kueski Pay. Si aún no lo has hecho, da click en [este enlace](https://www.kueskipay.com/para-comercios/como-funciona#registra-a-tu-comercio).

# Antes de iniciar
Los requisitos para instalar el método de pago _Kueski Pay_ en T1 Páginas son los siguientes:

* Contratar un `Plan Básico` o superior, consulta planes y precios dando click en [este enlace](https://t1paginas.com/planesDePago.html).

> [!TIP]
> Tener a la mano la llave **API KEY** y **API SECRET** proporcionada por el equipo de Kueski, ya que serán solicitadas durante la sección [Configurar método de pago de Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/T1-Páginas#configurar-método-de-pago-de-kueski-pay).

# Configurar método de pago de Kueski Pay
Los siguientes pasos a seguir son necesarios para configurar _Kueski Pay_ en tu plataforma de T1 Páginas y poder hacer uso de su método de pago.

1. Ingresar a tu panel de administración de T1 Páginas.

2. En el menú del lado izquierdo, seguir el siguiente flujo **Configuración** -> **Tienda en línea** -> **Métodos de pago**. 

3. Dar click al botón **Editar** en la sección **KueskiPay**.

   <img width="1000" alt="Imagen 1. Ejemplo paso 2 y 3" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/059c091d-55ae-4444-bd0d-4fc4500769ae">

   > _Imagen 1. Ejemplo paso 2 y 3_

4. Llenar los campos con la siguiente información:
   * **API Key publica**: `{{API KEY}}`
   * **API Key privada**: `{{API SECRET}}`

5. Dar click al botón **Mostrar código personal**.

   <img width="627" alt="Imagen 2. Ejemplo paso 4 y 5" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/3d534cbe-9240-4054-83cd-d64ab47c3a38">

   > _Imagen 2. Ejemplo paso 4 y 5_

6. Mandar el URL de conciliación generado al dar click al botón **Mostrar código de pago** al personal de Kueski que proporcionó esta guía de instalación.

   <img width="626" alt="Imagen 3. Ejemplo paso 6" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/c81c977a-e15d-4e02-8fc2-7b4804b1df91">

   > _Imagen 3. Ejemplo paso 6_


> [!CAUTION]
> Es necesario que Kueski tenga tu URL de conciliación, ya que es necesario para el correcto funcionamiento del método de pago.

7. Dar click al botón **Guardar**.

:tada: **El método de pago de _Kueski Pay_ ya está configurado y listo para usar en el comercio.**

