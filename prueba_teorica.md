# Prueba teórica desarrollador Magento

## Sección 1
### 1. ¿Qué diferencia hay entre bloques, layouts y templates en Magento?
- Los Blocks son clases PHP donde se códifica la lógica para retornar la información que ira a la vista.
- Los Layouts son archivos XML donde se define la estrucutra de la página, se configura que elementos mostrar y en que parte.
- Los Templates son archivos .phtml que contienen el código html y php y reciben la información para mostrarla.

### 2. ¿Qué es un Dependency Injection (DI) y en qué archivo se suele configurar? 
DI es el patron de inyección de dependencias de clases desde el exterior que maneja magento, su objetivo es permitir desacoplar y reutilizar el código facilmente, se configura creando el archivo di.xml y se instancia en el constructor.

### 3. Explica la diferencia entre preference, plugin, observer:
- Preference permite cambiar la implementación de una clase o interfaz por otra, la utilizaria si quisiera reemplazar por completo una implementación por una personalizada.
- Los plugin sirven para ejecutar código antes, despues o alrededor de la ejecución de un método público, funciona como un interceptor y sus tipos son before, after y around. Lo usaria cuando necesite hacer un cambio en una funcionalidad existente que no amerite crear una nueva para reemplazarla.
- Los observer funcionan como un disparador, sirven para ejecutar código según un evento.

### 4. ¿Qué es un Patch (Data/Schema Patch)?
Son clases php donde se programan cambios en la base de datos que se realizaran durante la instalación o actualización de un módulo, los Schema path modifican la estructura de la base de datos y los Data patch la información en la base de datos, magento registra los patch ejecutados para que al ejecutar el comando "php bin/magento setup:upgrade" no se vuelvan a ejecutar nuevamente.

### 5. ¿Qué es el cache en Magento y cómo se limpia desde consola?
Es el mecanismo que tiene magento para almacenar información y el contenido temporalmente para mejorar el rendimiento, los tipos de cache son:
- Configuration Cache.
- Layout Cache.
- Block HTML Cache.
- Full Page Cache.
- Collections Data Cache.
El comando para limpiar el cache en general es "php bin/magento cache:clean" y se puede especificar el tipo de cache que se desee limpiar, por ejemplo "php bin/magento cache:clean config".

### 6. ¿Qué son los scopes de configuración (global, website, store view)?
Los scopes son configuraciónes de valores, hay 3 niveles que son:
- Global: Configuración general de la aplicación.
- Website: Configuración especifica para un sitio web.
- Store view: Configuración solo de una vista.

### 7. ¿Cómo funciona el sistema de eventos en Magento?
Cuando se ejecuta una acción en un módulo se dispara un evento, magento identifica los observers registrados para ese evento, reciben la información del evento y ejecutan su lógica "método execute()".
Ejemplo:
Se crea un archivo xml para el evento sales_order_place_after:
```
<event name="sales_order_place_after">
    <observer
        name="vendor_order_observer"
        instance="Vendor\Module\Observer\OrderObserver"/>
</event>
```
En la clase php se crea la lógica que se ejecutara:
```
namespace Vendor\Module\Observer;

use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;

class OrderObserver implements ObserverInterface
{
    public function execute(Observer $observer)
    {
        $order = $observer->getEvent()->getOrder();

        // Mi código
    }
}
```

## Sección 3

### 1. ¿En qué ruta del Administrador se pueden configurar las URLs amigables (SEO) de productos y categorías?
Se configuran en el administrador de magento en la ruta "Stores/Settings/Configuration/Catalog/Catalog/Search engine Optimization.

### 2. Crea un atributo de producto tipo texto llamado "Fabricante" y haz que se muestre en la ficha de producto. Explica los pasos.
- Ingresar en el administrador y navegar a "Stores/Attributes/Product"
- Click en "Add New Attribute" y crear un nuevo registro.
- En la sección "Storefront Properties" configurar "Visible on Catalog Pages On Storefront - Yes" para que el atributo aparezca en la ficha del producto en la sección de mas información.
- Ir a "Stores/Attributes/Attribute Set" y abrir el conjunto de atributos utilizado por el producto (Default), buscar el atributo "Fabricante" que estara sin asignar, arrastrarlo a un grupo (Product Details) y guardar.
- Finalmente dirigrse a "Catalog/Products", seleccionar el producto para editar el campo frabricante, ingresar el valor y guardar.
- Validar en la pagina del producto en la sección "More information" que se muestre el fabricante.

### 3. ¿Cómo se crea una regla de precio en carrito desde el administrador y qué opciones principales permite configurar?
Dirigirse a "Marketing/Promotions/Cart Price Rules" y dirigirse a "Add New Rule". Las principales opciones que se permiten configurar son:
- Rule information: Nombre de regla, descripción, estado, websites, grupos de clientes.
- Coupon: Sin cupón o con cupón
- Conditions: Condiciones para aplicar el descuento
- Actions: Tipo y cantidad del descuento, productos que aplican y condiciones.
- Labels: Texto que vera el cliente en su carrito.

### 4. ¿Dónde configurarías el correo de contacto general de la tienda?
Ir a "Stores/Settings/Configuration/General/Store Email Addresses" y en la sección de "General Contact" configurar:
- Email Sender Name: Nombre del remitente.
- Email Address: Correo electrónico de contacto general.