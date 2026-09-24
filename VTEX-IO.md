Kueski Pay es un método de pago donde tienes la opción de comprar ahora y pagar después en cómodas quincenas, sin la necesidad de tener una tarjeta de crédito.

Para ofrecer Kueski Pay en tu comercio debes configurar el método de pago, en esta guía te diremos como.

> [!IMPORTANT]
> Recuerda que para poder utilizar Kueski Pay como medio de pago, es necesario que estés afiliado como comercio de Kueski Pay. Si aún no lo has hecho, da click en [este enlace](https://www.kueskipay.com/para-comercios/como-funciona#registra-a-tu-comercio).

# Antes de iniciar
Los requisitos para instalar el método de pago _Kueski Pay_ en VTEX IO son los siguientes:

* Tener acceso a VTEX IO CLI.
* Tener una cuenta de Google con acceso a Google Tag Manager.

> [!TIP]
> Tener a la mano la llave **API KEY** proporcionada por el equipo de Kueski, ya que serán solicitada durante la sección [Configurar proveedor Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/VTEX-IO#configurar-proveedor-kueski-pay).

# Configurar método de pago de Kueski Pay
Los siguientes pasos a seguir son necesarios para configurar _Kueski Pay_ en tu plataforma de VTEX IO y poder hacer uso de su método de pago.

## Crear rol Kueski Pay
1. Ingresar a tu panel de administración de VTEX IO.
2. En el menú del lado derecho, seguir el siguiente flujo **ACCOUNT SETTINGS** -> **Configuración de la cuenta** -> **Roles de usuario**.

   <img width="700" alt="Imagen 1. Ejemplo paso 2" src="https://github.com/user-attachments/assets/34770bba-baf2-4321-8574-f377fcba9e45">

   > _Imagen 1. Ejemplo paso 2_
3. Dar click al botón **Nuevo rol**.
4. Llenar los campos  con la siguiente información:
   * **Seleccionar rol**: `Custom`
   * **Nombre del rol**: `Kueski Pay`

   <img width="250" alt="Imagen 2. Ejemplo paso 4" src="https://github.com/user-attachments/assets/596e5579-de4f-4eaa-88fd-60b38b0c6c75">

   > _Imagen 2. Ejemplo paso 4_
5. En la sección **Productos y recursos** activa las siguientes funcionalidades por producto:

   <img width="400" alt="Imagen 3. Ejemplo paso 5" src="https://github.com/kueski-dev/Dev-Center/assets/125920554/895094bb-d952-4fa1-9653-6ff91832ba20">

   > _Imagen 3. Ejemplo paso 5_

> [!WARNING]
> Marca solo las casillas mostradas en la **Imagen 3**, ya que de haber una configuración diferente, causará errores en el funcionamiento de Kueski Pay.
6. Dar click al botón **Guardar** ubicado en la parte inferior.

## Generar clave y token de aplicación
1. En el menú del lado derecho, sigue el siguiente flujo **ACCOUNT SETTINGS** -> **Configuración de la cuenta** -> **Claves de aplicación**.

   <img width="700" alt="Imagen 1. Ejemplo paso 1" src="https://github.com/user-attachments/assets/b2bd172d-28b6-4bcc-8e17-33967fa331da">

   > _Imagen 1. Ejemplo paso 1_
2. Dar click al botón **ADMINISTRAR MIS CLAVES**.
3. Dar click al botón **GENERAR NUEVA**.
4. Escribir la palabra `Kueski Pay` en el campo **Etiqueta**.
5. Dar click al botón **Agregar ROLES**. Seleccionar y agregar el rol **Kueski Pay**.
6. Dar click al botón **GENERAR**.

   <img width="600" alt="Imagen 2. Ejemplo pasos 4,5 y 6" src="https://github.com/user-attachments/assets/e27e457e-25d3-4c80-81e9-079220dfaa29">

   > _Imagen 2. Ejemplo pasos 4,5 y 6_

7. Guardar la **Clave de aplicación** y el **Token de aplicación** que se acaban de generar en un lugar seguro, ya que serán usados más adelante.

   <img width="600" alt="Imagen 3. Ejemplo paso 7" src="https://github.com/user-attachments/assets/e0b11168-d410-4f29-88fd-4a5089b4ebbc">

   > _Imagen 3. Ejemplo paso 7_

> [!WARNING]
> No se podrá acceder al **Token de aplicación** una vez cerrada la ventana.

## Configurar proveedor Kueski Pay
Los siguientes pasos a seguir son necesarios para configurar Kueski Pay en tu plataforma de VTEX IO y poder hacer uso de su método de pago.
Los siguientes pasos a seguir son necesarios para configurar Kueski Pay en tu plataforma de VTEX IO y poder hacer uso de su método de pago.
### Instalar conector Kueskiv2 de Kueski Pay
1. Iniciar sesión en VTEX IO CLI
2. Instalar la aplicación Kueski Pay Widget con el siguiente comando:
`vtex install kueskipaypartnermx.kueskiv2@3.2.75`

3. En el menú del lado izquierdo, sigue el siguiente flujo: **Configuración de la tienda** -> **PAGO** -> **Proveedores**.
4. Dar click al botón **Nuevo proveedor**.

   <img width="700" alt="Imagen 1. Ejemplo paso 1 y 2" src="https://github.com/user-attachments/assets/a706525b-4593-4b23-87a3-f6d5d79e7767">

   > _Imagen 1. Ejemplo paso 3 y 4_
5. Escribir la palabra `kueski` en la barra de búsqueda y seleccionar **KueskiPay**.

   
<img width="709" height="404" alt="image" src="https://github.com/user-attachments/assets/e388ba6e-cfe0-4cef-85b8-08b3ce9b6103" />


   > _Imagen 2. Ejemplo paso 5_
6. Llenar los campos con la siguiente información:
   * **Clave de aplicación**:
     * **Ambiente de Producción**: `prod_{{Clave de aplicación}}_{{API KEY Producción}}`
     Ejemplo: `prod_vtexappkey-kueskipaypartnermx-RGJLWD_1721a39a-37b4-4551-09-6478e0527g87`
     * **Ambiente de Sandbox**: `sandbox_{{Clave de aplicación}}_{{API KEY Sandbox}}`
     Ejemplo: `sandbox_vtexappkey-kueskipaypartnermx-RGJLWD_9be341br-49c1-4e32-8ga7-e2e8007f9048`
   * **Token de aplicación**: `Token de aplicación`
   * **Nombre**: `KueskiPay`
   * **Activar modo de pruebas**:
     * **Ambiente de Producción**: 🔲
     * **Ambiente de Sandbox**: ✅

7. Dar click al botón **Guardar**.

   <img width="600" alt="Imagen 3. Ejemplo paso 4 y 5" src="https://github.com/user-attachments/assets/98c22a3e-f2a4-4b8c-8571-d33a055aca88">

   > _Imagen 3. Ejemplo paso 4 y 5_
 
> [!WARNING]
> En caso de **Activar modo de pruebas** deberá de configurar la **Clave de aplicación** en el _Ambiente de Sandbox_. 

## Configurar pago personalizado Kueski Pay

1. En el menú del lado izquierdo, seguir el siguiente flujo: **Configuración de la tienda** -> **PAGO** -> **Configuración**.
2. Dar click a la pestaña **Pagos personalizados**.
3. En la sección **Pagarés**, dar click al primer cuadro **Configurar**.

   <img width="700" alt="Imagen 1. Ejemplo pasos 1,2 y 3" src="https://github.com/user-attachments/assets/cecc5f3d-6db2-4fc6-a21b-d1adcbc051d3">

   > _Imagen 1. Ejemplo pasos 1,2 y 3_

4. Llenar los campos con la siguiente información:
   * **Nombre:** `KUESKI`
   * **Descripción:** `Método de pago con Kueski Pay`
   * **Validez del pagaré:** `3`
   * **Autorización automática:** `No`
   * **Modificar margen:** `0`
   * **Activar split de pago:** `No`
   * **Facturación automática:** `15`
5. Dar click al botón **Guardar**. 

   <img width="300" alt="Imagen 2. Ejemplo paso 4" src="https://github.com/user-attachments/assets/3c27406f-c604-4fcd-8173-5f36ae4f3bf8">

   > _Imagen 2. Ejemplo paso 4_

> [!WARNING]
> El campo **Nombre** debe de ser **KUESKI**, si se pone otro nombre se generará un error. <br>
> En caso de necesitar algún cambio en otro campo de la configuración, es necesario confirmar personal de Kueski que proporcionó esta guía de instalación, ya que de haber una configuración diferente, causará errores en el funcionamiento de _Kueski Pay_.


## Configurar condición de pago Kueski Pay

1. En el menú del lado izquierdo, seguir el siguiente flujo: **Configuración de la tienda** -> **PAGO** -> **Configuración**.
2. Dar click a la pestaña **Condiciones de pago**.
3. Dar click en el botón **Agregar**.

   <img width="700" alt="Imagen 1. Ejemplo pasos 1, 2 y 3" src="https://github.com/user-attachments/assets/4ce6b8c1-0784-43e3-ba8a-916879c0d176">

   > _Imagen 1. Ejemplo pasos 1, 2 y 3_

4. En la sección **PAGO PERSONALIZADO**, dar click a la opción **KUESKI**. 

   <img width="200" alt="Imagen 1. Ejemplo paso 4" src="https://github.com/user-attachments/assets/32db7727-10ed-49fe-9b6f-df262e399c1c">

   > _Imagen 1. Ejemplo paso 4_

5. Llenar los campos con la siguiente información:
   * **Nombre de la condición:** `Kueski Pay`
   * **Status:** `Activo` 
   * **Procesar con proveedor:** `KueskiPay`

6. Dar click en el botón **Guardar**. 

   <img width="700" alt="Imagen 3. Ejemplo pasos 5 y 6" src="https://github.com/user-attachments/assets/a09424a4-9c90-41bd-a34b-99cc9a655121">

   > _Imagen 3. Ejemplo pasos 5 y 6_

> [!IMPORTANT]
> El método de pago de _Kueski Pay_ puede tardar hasta 10 minutos en mostrarse en el checkout.

7. Guarda el _ID_ de **Condiciones de Pago**, ya que será requerido más adelante.

   <img width="700" alt="Imagen 3. Ejemplo paso 7" src="https://github.com/user-attachments/assets/54775330-37bc-4ec0-ae63-1693af64a908">

   > _Imagen 3. Ejemplo paso 7_



## **Configuraciónde APP Kueski v2**
1. En el menú del lado izquierdo, seguir el siguiente flujo: **Apps** -> **Mis Apps** -> **Instaladas**
2. Dar click al botón **Configuración**, en la aplicación **Kueski Payment Provider**.

<img width="1026" height="668" alt="image" src="https://github.com/user-attachments/assets/7de18b21-aab9-4c3f-9ecb-8b616e42105b" />

   > *Imagen 1. Ejemplo pasos 1 y 2*
3. Llenar los campos con la siguiente información:
   * **Kueski Pay Public-API-KEY:** `{{API KEY}}`
   * **Kueski Pay Private-SECRET-KEY:** `{{SECRET KEY}}`
   * **Kueski Environment (production, staging, sandbox):** Staging
   
   > *Esta opción es para definir el ambiente correspondiente al valor `{{API KEY}}`, puedes elegir entre Productivo y Pruebas.*  
   > *Consulta con el equipo de Kueski si el API-KEY y SECRET-KEY proporcionados están en modo productivo.*
4. Dar click al botón **Guardar**.

🎉 **El método de pago de _Kueski Pay_ ya está configurado y listo para usar en el comercio.**

# Personalizar Kueski Pay en el checkout

1. Ingresar a tu cuenta de [Google Tag Manager](http://www.google.com/tagmanager/)
2. Seleccionar el contenedor.
3. En la sección **Espacio de trabajo**, dar click a la opción **Añadir nueva etiqueta**.

   <img width="600" alt="Imagen 1. Ejemplo paso 3" src="https://github.com/user-attachments/assets/c641aaa3-4da8-4eb5-853f-b5b1727ebff0">
  
   > _Imagen 1. Ejemplo paso 3_

4. Escribir la palabra `Kueski Pay` en el campo **Etiqueta sin título**.
5. Dar click a la sección **Configuración de la etiqueta**. <br>
_Se mostrará un menú del lado derecho, dar click a la opción **HTML personalizado**_.

   <img width="700" alt="Imagen 2. Ejemplo pasos 4 y 5" src="https://github.com/user-attachments/assets/98d223b5-77ce-46ea-909a-89659ffd3094">
  
   > _Imagen 2. Ejemplo pasos 4 y 5_

6. Pegar el siguiente código en el campo **HTML**.

   ```html
   <script type="text/javascript" id='kpay-advertising-script' src="https://cdn.kueskipay.com/widgets.js?authorization=API-KEY&sandbox=false&integration=vtex"></script>
   <script type="text/javascript">
     new KueskipayAdvertising({
       paymentConditionsId: 201,
     }).init();
   </script>
   ```

7. Reemplazar en el código los siguientes valores:

   * **authorization** `API-KEY`
   * **sandbox** `false` 
     > Define el ambiente correspondiente al valor `API-KEY`, puedes elegir entre `false` y `true`. <br>
Consulta con el equipo de Kueski si el `API-KEY` proporcionado está en modo sandbox.
   * **paymentConditionsId** `201` 
     > Corresponde al ID de _Condiciones de Pago_ asignado al método KUESKI. <br>
Consulta este valor en la sección [Configurar condición de pago Kueski Pay](https://github.com/kueski-dev/Dev-Center/wiki/VTEX-IO#configurar-pago-personalizado-kueski-pay), paso 7.

     <img width="600" alt="Imagen 3. Ejemplo pasos 6 y 7" src="https://github.com/user-attachments/assets/3e56f8ea-94a8-4a79-a532-0c70f6d4c313">
  
     > _Imagen 3. Ejemplo pasos 6 y 7_

8. Dar click a la sección **Activación**. <br>
_Se mostrará un menú del lado derecho, dar click al botón :heavy_plus_sign: ubicado en la esquina superior derecha._

    <img width="500" alt="Imagen 4. Ejemplo paso 8" src="https://github.com/user-attachments/assets/7795e070-b83a-4832-90f7-aa5924cf32f3">
  
    > _Imagen 4. Ejemplo paso 8_

9. Escribir la palabra `Activador Kueski Pay` en el campo **Activador sin título**.
10. Dar click a la sección **Configuración del activador**. <br>
_Se mostrará un menú del lado derecho, dar click a la opción **Evento personalizado**._

    <img width="700" alt="Imagen 5. Ejemplo pasos 9 y 19" src="https://github.com/user-attachments/assets/5068310e-0545-4488-9424-acfdf71cf839">
  
    > _Imagen 5. Ejemplo pasos 9 y 10_

11. Llenar los campos con la siguiente información:

    * **Nombre del evento:** `.*` 
      * :ballot_box_with_check:`Utilizar una expresión regular que coincida con` 
    * **Este activador se activa en:** `Algunos eventos personalizados` 
    * **Ejecute este activador cuando tenga lugar un evento y se cumplan todas las condiciones:** 
      * `Event` 
      * `contiene` 
      * `payment` 

12. Dar click al botón **Guardar**.

    <img width="800" alt="Imagen 6. Ejemplo pasos 11 y 12" src="https://github.com/user-attachments/assets/39ccdd9b-5f0d-4d7a-99cf-f2248ebe0e93">
  
    > _Imagen 6. Ejemplo pasos 11 y 12_

13. Dar click al botón **Guardar** ubicado en la parte superior. 

14. Publicar los cambios efectuados. <br>
Dar click al botón **Enviar**

    <img width="600" alt="Imagen 7. Ejemplo paso 14" src="https://github.com/user-attachments/assets/7d6b35e6-1473-4071-b4da-d83bbcf24d6d">
  
    > _Imagen 7. Ejemplo paso 14_

🎉 **_Kueski Pay_ ya es visible en el checkout.**

# Instalar widget de Kueski Pay

Los siguientes pasos a seguir son necesarios para instalar el widget de _Kueski Pay_ en tu plataforma de VTEX IO, para que sea visible en la página de producto.

1. Iniciar sesión en **VTEX IO CLI**
2. Instalar la aplicación **Kueski Pay Widget** con el siguiente comando:
   ```
   vtex install kueskipaypartnermx.kueskipaywidget@2.0.1
   ```
3. En el menú del lado izquierdo, seguir el siguiente flujo **Apps** -> **Mis Apps** -> **Instaladas**
4. Dar click al botón **Configuración**, en la aplicación **Kueski Pay Widget**.

   <img width="600" alt="Imagen 1. Ejemplo paso 3 y 4" src="https://github.com/user-attachments/assets/81b54f65-d7b5-4669-a7bd-12cad51844d0" >
  
   > _Imagen 2. Ejemplo paso 3 y 4_

5. Llenar los campos con la siguiente información:

   * **Kueski Pay Public-API-KEY**: `{{API KEY}}`
   * **Environment**: `Productivo`
     > Esta opción es para definir el ambiente correspondiente al valor `{{API KEY}}`, puedes elegir entre `Productivo` y `Pruebas`. <br>
Consulta con el equipo de Kueski si el `API-KEY` proporcionado está en modo productivo.
   * **Text Align**: `left`
     > Esta opción es para definir la orientación del texto del widget _Kueski Pay_, puedes elegir entre `left`, `center` y `right`. El valor por default es `left`.

6. Dar click al botón **Guardar**.

   <img width="500" alt="Imagen 2. Ejemplo paso 5 y 6" src="https://github.com/user-attachments/assets/9c717571-bf29-46ee-92df-304ee6846bf7">
  
   > _Imagen 2. Ejemplo paso 5 y 6_

7. Invocar el bloque `kueski-widget-v2` en la página de producto.

   <img width="600" alt="Imagen 3. Ejemplo paso 7" src="https://github.com/user-attachments/assets/45a76c61-4ea6-47dd-8e66-99d5759e5c8e">
  
   > _Imagen 3. Ejemplo paso 7_

8. Guardar los cambios.

✅ **El widget _Kueski Pay_ ya es visible con la configuración seleccionada.**