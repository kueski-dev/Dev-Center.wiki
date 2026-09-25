# Antes de iniciar

Los requisitos para instalar el método de pago Kueski Pay en Magento son los siguientes:
- Versión Magento: `2.4.6 - 2.4.9`
- Nota: para Magento `>= 2.4.9` se requiere el plugin Kueski `>= v2.20.0`
- Versión PHP: `8.1 - 8.5`
- Versión Composer: `composer V2.X`

> [!TIP] 
> Tener a la mano la llave API KEY y API SECRET proporcionada por el equipo de Kueski, ya que serán solicitadas durante la sección *Configurar módulo de Kueski Pay*.

# Instalar módulo de Kueski Pay

Los siguientes pasos a seguir son necesarios para instalar el módulo de *Kueski Pay* en tu plataforma de Magento y poder hacer uso de su método de pago.

1. Abre la terminal.
2. Ve a la carpeta raíz del proyecto de Magento. *(Esta carpeta puede variar de un proyecto a otro).*
3. Escribe en la terminal el siguiente comando:
```bash
bin/composer config repositories.kueski composer https://repo.packagist.com/kueski
```
4. Añade a Composer la llave para obtener el módulo:
```bash
composer config --global --auth http-basic.repo.packagist.com token 45a3f4718d0db6184116e28d94c7c705f338b085e358d40b7792342e3ca5
```
5. Instala el módulo de Kueski Pay:
```bash
composer require kueski/magento2-payment
```
6. Actualiza Composer:
```bash
composer update
```
> [!IMPORTANT]
> Este paso es opcional.
7. Incluye el módulo de Magento en la tienda:
```bash
php bin/magento setup:upgrade
```
8. Compila para incluir el nuevo módulo:
```bash
php bin/magento setup:di:compile
```
9. Limpia el caché de Magento:
```bash
php bin/magento cache:clean
php bin/magento cache:flush
```
10. Despliega y actualiza los módulos en la tienda:
```bash
php bin/magento setup:static-content:deploy
```
> [!WARNING]
> Este paso es únicamente para la tienda en modo producción.

# Configurar módulo de Kueski Pay

1. Ingresa a tu tienda de Magento.
2. En el menú del lado izquierdo, sigue el siguiente flujo **STORES** -> **Configuration**.
![Ejemplo paso 2](https://github.com/kueski-dev/Dev-Center/assets/125920554/1f760016-c6d5-4c4b-bf85-9555b5f1ed5f)
> _Imagen 1. Ejemplo paso 2_
3. En la sección **Sales** haz click en **Payment Methods**.
![Ejemplo paso 3](https://github.com/kueski-dev/Dev-Center/assets/125920554/802164a6-250a-447c-b31d-c7164a782f66)
> _Imagen 2. Ejemplo paso 3_
4. Selecciona el método de pago *Kueski*.
5. Llena los campos con la siguiente información:
   - **Enabled**: Yes
   - **Approved Order Status (version 2.17.0 en adelante)**: Kueski aprobado / Processing
   - **Payment from Applicable Countries**: All Allowed Countries
   - **Environment**:
     - **Ambiente de Producción**: Production
     - **Ambiente de Sandbox**: Sandbox
     - **Ambiente Staging**: Staging
   - **Api Key**: `{{API KEY}}`
   - **Api Secret Key**: `{{API SECRET}}`

> [!WARNING]
> El **API KEY** y **API SECRET** ingresados deberán de corresponder al ambiente que se haya seleccionado en el campo *Environment*.

<img width="1126" height="719" alt="image" src="https://github.com/user-attachments/assets/61ef87d7-eb3d-4202-8c04-0cf560303637" />

> _Imagen 3. Ejemplo paso 5_

6. Custom Success URL:
   - En caso que el comercio tenga una página de success personalizada, se debe ingresar en este campo.
   *Ejemplo:* `checkout/onepage/success`

# Configurar Widget de Kueski Pay

En caso de tener el módulo instalado y el widget no sea visible, será necesario ajustar la posición en la cual debe mostrarse:

**PDP WIDGET POSITION**
- **Automático:** Intenta colocarlo en la posición más cercana al precio.
- **Después del precio:** Intenta colocarlo debajo del precio.
- **Después de agregar al carrito:** Intenta colocarlo debajo del botón "Agregar al carrito".
- **Información principal:** Intenta colocarlo encima de la descripción del producto.

En caso que no se muestre con alguna de las opciones anteriores, seleccionar **"Personalizado"**:
En este apartado se despliegan dos campos:
- **Custom Parent Container:** Se debe colocar el contenedor personalizado. (`product.main`)
- **Custom After Element:** Se debe colocar el nombre del bloque donde se mostrará el widget. (`product.info.price`)
*(Esto aplica en templates propios y/o personalizados)*

<img width="1097" height="295" alt="image" src="https://github.com/user-attachments/assets/70602af2-6f1b-40ef-a87c-1e6c4c298e93" />

> _Imagen 4. Ejemplo de configuración del Widget_

**WIDGET ATTRIBUTES**
- **Font Size:** 12
- **Text Align:** left
- **Link Color:**

![Ejemplo paso 6](https://github.com/kueski-dev/Dev-Center/assets/125920554/9a8e29f7-2b1d-4d81-9a99-584af86b2059)
> _Imagen 5. Ejemplo configuración de atributos_

# Actualizar módulo de Kueski Pay

En caso de tener el módulo instalado y desactualizado, será necesario actualizarlo ejecutando los siguientes comandos en la terminal:
```bash
composer clear-cache
composer update kueski/magento2-payment
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:clean
php bin/magento cache:flush
```