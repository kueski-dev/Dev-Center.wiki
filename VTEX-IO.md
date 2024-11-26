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
5. Dar click al botón **Agregar ROLES**. <br>
_Seleccionar y agregar el rol **Kueski Pay**._
6. Dar click al botón **GENERAR**.

   <img width="600" alt="Imagen 2. Ejemplo pasos 4,5 y 6" src="https://github.com/user-attachments/assets/e27e457e-25d3-4c80-81e9-079220dfaa29">

   > _Imagen 2. Ejemplo pasos 4,5 y 6_

7. Guardar la **Clave de aplicación** y el **Token de aplicación** que se acaban de generar en un lugar seguro, ya que serán usados más adelante.

   <img width="600" alt="Imagen 3. Ejemplo paso 7" src="https://github.com/user-attachments/assets/e0b11168-d410-4f29-88fd-4a5089b4ebbc">

   > _Imagen 3. Ejemplo paso 7_

> [!WARNING]
> No se podrá acceder al **Token de aplicación** una vez cerrada la ventana. En caso de no haberlo guardado, será necesario repetir la sección **Generar clave y token de aplicación**.

## Configurar proveedor Kueski Pay

1. En el menú del lado izquierdo, sigue el siguiente flujo: **Configuración de la tienda** -> **PAGO** -> **Proveedores**.
2. Dar click al botón **Nuevo proveedor**.

   <img width="700" alt="Imagen 1. Ejemplo paso 1 y 2" src="https://github.com/user-attachments/assets/a706525b-4593-4b23-87a3-f6d5d79e7767">

   > _Imagen 1. Ejemplo paso 1 y 2_

3. Escribir la palabra `kueski` en la barra de búsqueda.<br>
_Seleccionar la opción **KueskiPay**._

   <img width="600" alt="Imagen 2. Ejemplo paso 3" src="https://github.com/user-attachments/assets/51cd3385-5195-472d-beb1-8a6540485524">

   > _Imagen 2. Ejemplo paso 3_

4. Llenar los campos con la siguiente información:
   * **Clave de aplicación**: 
      * **Ambiente de Producción**: `prod_{{Clave de aplicación}}_{{API KEY Producción}}` <br>
Ejemplo: `prod_vtexappkey-kueskipaypartnermx-RGJLWD_1721a39a-37b4-4551-09-6478e0527g87`
      * **Ambiente de Sandbox**: `sandbox_{{Clave de aplicación}}_{{API KEY Sandbox}}` <br>
Ejemplo: `sandbox_vtexappkey-kueskipaypartnermx-RGJLWD_9be341br-49c1-4e32-8ga7-e2e8007f9048`
   * **Token de aplicación**: `Token de aplicación`
   * **Nombre**: `KueskiPay`
   * **Activar modo de pruebas**:
      * **Ambiente de Producción**: :black_square_button:
      * **Ambiente de Sandbox**: :white_check_mark:

5. Dar click al botón **Guardar**.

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

🎉 **El método de pago de _Kueski Pay_ ya está configurado y listo para usar en el comercio.**

# Configura KueskiPay en el checkout con Google Tag Manager

1. Entra a tu cuenta de [Google Tag Manager](http://www.google.com/tagmanager/)
2. Haz clic en el botón de configuración (<img width="60" alt="Screen Shot 2022-04-14 at 14 10 00" src="https://user-images.githubusercontent.com/101224062/163467902-f72154a7-af78-4f9e-9244-7d00804a8eac.png">
). <br>
Aparecerá un menú.
3. Haz clic en la pestaña **Espacio de trabajo**.
<img width="185" alt="Screen Shot 2022-04-14 at 14 11 29" src="https://user-images.githubusercontent.com/101224062/163468071-e1db863a-b474-4b1c-98e1-856296c9baa4.png">

4. Haz clic en el botón **Añadir nueva etiqueta**.<br>
Se desplegará una página para configurar la etiqueta. 
![Captura de Pantalla 2022-04-05 a la(s) 11 17 06](https://user-images.githubusercontent.com/101224062/163468120-cfcd9f96-2066-47d0-82ec-a3cbc3a6694c.png) <br>
> Imagen 1. Botón para añadir etiquetas

5. En el campo **Etiqueta sin título** escribe `Kueski Pay`.
6. Haz clic en el botón editar (
![Screen Shot 2022-04-14 at 13 23 14](https://user-images.githubusercontent.com/101224062/163461638-99a70468-5b3d-40cd-8221-0fae3a23a512.png)
) del cuadro **Configuración de la etiqueta**, el cual será visible al pasar el cursor sobre él.
7. En la sección **Personalizado**, haz clic en **HTML personalizado**. <br>
Se abrirá un modal para agregar el HTML. 
![Captura de Pantalla 2022-04-05 a la(s) 11 34 05](https://user-images.githubusercontent.com/101224062/163468158-daf5b4ed-0692-463d-95ce-62f2989fb0b3.png)
> Imagen 2. Botón para personalizar el HTML

8. Pega el siguiente código HTML en el campo **HTML**.
Este código realiza el llamado a _Kueski Pay_. 
```html
<script type="text/javascript" id='kpay-advertising-script' src="https://cdn.kueskipay.com/widgets.js?authorization=API-KEY&sandbox=false&integration=vtex"></script>
<script type="text/javascript">
  new KueskipayAdvertising({
    paymentConditionsId: 201,
  }).init();
</script>
```
![Screen Shot 2022-04-14 at 13 26 43](https://user-images.githubusercontent.com/101224062/163462134-26a0c336-1765-4d05-957b-ce2d87a965c4.png)

9. Haz clic en el botón editar (
![Screen Shot 2022-04-14 at 13 27 30](https://user-images.githubusercontent.com/101224062/163462250-89478f3c-9e5e-4437-b795-f45454f4fc6e.png)
), el cual será visible al pasar el cursor sobre el cuadro de **Activación**.
![Captura de Pantalla 2022-04-05 a la(s) 11 31 19](https://user-images.githubusercontent.com/101224062/163468253-05a60722-b453-40bf-9319-643ce0e7370c.png)
> Imagen 3. Botón para editar activación

10. Haz clic en el botón **+** (
![Screen Shot 2022-04-14 at 13 27 58](https://user-images.githubusercontent.com/101224062/163462317-4e18caba-34ec-432c-a14b-ae5696c0001e.png)
).
11. En el campo **Activador sin título** escribe `Activador Kueski Pay`.
12. Haz clic en el botón editar (![Screen Shot 2022-04-14 at 13 27 30](https://user-images.githubusercontent.com/101224062/163462250-89478f3c-9e5e-4437-b795-f45454f4fc6e.png) ), el cual será visible al pasar el cursor sobre el cuadro de Configuración del activador.
13. En la sección **Otros** haz clic en **Evento personalizado**.
Se desplegará una página para configurar el activador.
![Captura de Pantalla 2022-04-05 a la(s) 11 35 07](https://user-images.githubusercontent.com/101224062/163468286-cf288c72-57ce-46cd-8b7c-362ff4ae73ec.png)
> Imagen 4. Botón para configurar un evento personalizado

14. Configura un activador con referencia a la etiqueta de código _HTML_ previamente creada en el paso 7, de la siguiente manera:

    * **Tipo de activador:** `Evento personalizado` <br> ![Screen Shot 2022-04-14 at 13 33 42](https://user-images.githubusercontent.com/101224062/163463068-7c7834af-a54b-4afa-9e63-fd75b0935209.png)
    * **Nombre del evento:** `.*` <br> ![Screen Shot 2022-04-14 at 13 33 58](https://user-images.githubusercontent.com/101224062/163463107-0e751384-2daf-45f7-bfa5-2f0d69ef5492.png)
    * **Este activador se activa en:** `Algunos eventos personalizados` <br> ![Screen Shot 2022-04-14 at 13 34 09](https://user-images.githubusercontent.com/101224062/163463127-3ec4ec0d-618c-427e-ad7a-8dd2782da14f.png)
    * **Ejecute este activador cuando tenga lugar un evento y se cumplan todas las condiciones:** <br> ![Screen Shot 2022-04-14 at 13 33 23](https://user-images.githubusercontent.com/101224062/163463021-27ab3012-65b2-444d-8a0b-0210cb4ba7a9.png)

15. Haz clic en el botón **Guardar**. <br>
El activador está configurado. 
![Captura de Pantalla 2022-04-05 a la(s) 11 22 31](https://user-images.githubusercontent.com/101224062/163463270-4e256f23-24ff-4d69-9484-7ec54de357e0.png)
> Imagen 5. Activador configurado


16. Haz clic en el botón **Guardar**. <br>
El activador quedó referenciado al HTML recién creado. 
![Captura de Pantalla 2022-04-05 a la(s) 11 27 59](https://user-images.githubusercontent.com/101224062/163467550-fa24c0bf-9827-4c1c-9bfb-9fc0e7db4e5c.png)
> Imagen 6. Activador referenciado a HTML personalizado

17. Haz clic en el botón **Enviar** para publicar los cambios del _Espacio de trabajo de Google Tag Manager_ para que se visualice la forma de pago dentro del checkout de _VTEX_.

![Captura de Pantalla 2022-04-05 a la(s) 11 36 13](https://user-images.githubusercontent.com/101224062/163467691-62f61058-8cad-4c37-a6a0-990ac7150dac.png)
> Imagen 7. Botón para desplegar configuraciones

# Instalar widget de Kueski Pay

Los siguientes pasos a seguir son necesarios para instalar el widget de _Kueski Pay_ en tu plataforma de VTEX IO, para que sea visible en la página de producto.

1. Iniciar sesión en **VTEX IO CLI**
2. Instalar la aplicación **Kueski Pay Widget** con el siguiente comando:
   ```
   vtex install kueskipaypartnermx.kueskipaywidget@2.0.0
   ```
3. En el menú del lado derecho, seguir el siguiente flujo **Apps** -> **Gestión de aplicaciones** -> **Instaladas**
4. Dar click al botón **Configuración**, en la aplicación **Kueski widget**.

   <img width="600" alt="Imagen 1. Ejemplo paso 3 y 4" src="https://github.com/user-attachments/assets/b157399b-dd6b-4ca0-8a50-4fb975188e02">
  
   > _Imagen 2. Ejemplo paso 3 y 4_

5. Llenar los campos con la siguiente información:

   * **Kueski Pay Public-API-KEY**: `{{API KEY}}`
   * **Environment**: `Productivo`
     > Esta opción es para definir el ambiente correspondiente al valor Public-API-KEY, puedes elegir entre `Productivo` y `Pruebas`. 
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




 



 

 