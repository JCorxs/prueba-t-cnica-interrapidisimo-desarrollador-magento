# Prueba técnica desarrollador Magento

Proyecto local de práctica para la prueba técnica de Desarrollador Magento 2. Incluye
el módulo `Vendor_HelloWorld`, un plugin para la vista de producto y el
tema hijo `Vendor/customtheme`.

## 1. Entorno y tecnologías

-   Magento Open Source 2.4.9.
-   Docker / Docker Compose.
-   WSL2 con Ubuntu sobre Windows.
-   Proyecto base: `markshust/docker-magento`.
-   Dominio local: `https://magento.test`.
-   Código de Magento dentro de `src/`; scripts y configuración Docker
    en la raíz del repositorio.

Decisión: Se eligió markshust/docker-magento porque proporciona un entorno de desarrollo de Magento preconfigurado mediante Docker, con los servicios y dependencias necesarios para su funcionamiento. Esto permite simplificar la instalación, facilitar la reproducción del entorno en diferentes sistemas operativos y concentrar los esfuerzos en los requerimientos funcionales de la prueba técnica.

## 2. Requisitos previos

Este proyecto puede ejecutarse en Linux, macOS o Windows, siempre que
se disponga de Docker y Docker Compose.

- Linux: Docker Engine y Docker Compose.
- macOS: Docker Desktop para Mac.
- Windows: Docker Desktop con WSL2 y una distribución Linux como Ubuntu.
- Git.
- Claves de autenticación de Adobe Commerce Marketplace para una
  instalación nueva mediante Composer.

Los comandos de este README utilizan una terminal tipo Bash.

## 3. Estructura relevante

``` text
magento/
├── bin/                              # Scripts del entorno
└── src/
    ├── app/code/Vendor/HelloWorld/   # Módulo personalizado
    └── app/design/frontend/Vendor/
        └── customtheme/              # Tema hijo personalizado
```

Módulo:

``` text
src/app/code/Vendor/HelloWorld/
├── registration.php
├── etc/module.xml
├── etc/frontend/routes.xml
├── etc/frontend/di.xml
├── Controller/Index/Index.php
└── Plugin/ProductDescription.php
```

Tema:

``` text
src/app/design/frontend/Vendor/customtheme/
├── registration.php
├── theme.xml
├── Magento_Theme/layout/default.xml
└── web/
    ├── images/logo.svg
    └── css/source/_extend.less
```

## 4. Ejecutar el proyecto localmente

Estos pasos aplican a un checkout que ya fue instalado y configurado.

### 4.1 Iniciar los contenedores

Desde la raíz del repositorio, en Ubuntu/WSL:

``` bash
cd ~/projects/magento
bin/start
docker compose ps
```

Comprobar que los servicios principales estén activos, especialmente
`app`, `phpfpm`, `db` y `opensearch`.

### 4.2 Iniciar cron

``` bash
bin/cron start
```

### 4.3 Abrir el sitio

-   Tienda: https://magento.test
-   Ruta del módulo: https://magento.test/helloworld/index/index

Si Windows no resuelve `magento.test`, agregar al archivo
`C:\Windows\System32\drivers\etc\hosts`:

``` text
127.0.0.1 magento.test
```

Después, ejecutar una terminal de Windows como administrador:

``` powershell
ipconfig /flushdns
```

### 4.4 Comandos útiles

Ejecutar desde la raíz del repositorio:

``` bash
bin/magento --version
bin/magento cache:status
bin/magento module:status Vendor_HelloWorld
bin/magento cache:clean
```

Para detener el entorno:

``` bash
bin/stop
```

## 5. Instalación inicial desde cero

Esta sección es para una instalación nueva, no para cada inicio del
proyecto.

1.  Clonar el proyecto base `markshust/docker-magento`.
2.  Configurar las credenciales de Composer de Adobe Marketplace de
    forma segura.
3.  Descargar Magento 2.4.9:

``` bash
bin/download community 2.4.9
```

4.  Configurar el sitio local:

``` bash
bin/setup magento.test
```

5.  Configurar `magento.test` en el archivo `hosts` de Windows si hace
    falta.
6.  Iniciar los servicios y cron:

``` bash
bin/start
bin/cron start
```

La configuración inicial puede tardar varios minutos. No ejecutar
`bin/setup` sobre una instalación existente sin revisar antes sus
efectos.

## 6. Módulo `Vendor_HelloWorld`

Ubicación: `src/app/code/Vendor/HelloWorld/`.

Para habilitarlo y aplicar cambios:

``` bash
bin/magento module:enable Vendor_HelloWorld
bin/magento setup:upgrade
bin/magento cache:clean
```

Verificar:

``` bash
bin/magento module:status Vendor_HelloWorld
```

La ruta `https://magento.test/helloworld/index/index` debe mostrar:

``` text
Hola Mundo desde mi módulo
```

## 7. Plugin de descripción del producto

El plugin se declara en `etc/frontend/di.xml` y su clase está en
`Plugin/ProductDescription.php`. Implementa `afterToHtml` sobre
`Magento\Catalog\Block\Product\View\Description`.

**Decisión:** se filtra la instancia cuyo nombre de layout es
`product.info.overview`. Así el texto personalizado se agrega junto a la
descripción corta y no en otras instancias del mismo bloque, como SKU o
descripción larga.

Después de cambios de configuración:

``` bash
bin/magento cache:clean
```

## 8. Tema `Vendor/customtheme`

Ubicación: `src/app/design/frontend/Vendor/customtheme/`. Es un tema
hijo de `Magento/luma`, declarado en `theme.xml`.

Para asignarlo:

1.  Entrar al administrador.
2.  Ir a **Content → Design → Configuration**.
3.  Editar la configuración de diseño del sitio web.
4.  Seleccionar `Vendor/customtheme` en **Applied Theme**.
5.  Guardar.

El tema contiene un logo SVG configurado desde
`Magento_Theme/layout/default.xml` y una regla LESS para poner en rojo
el título de producto, ubicada en `web/css/source/_extend.less`.

### Regenerar los archivos estáticos

Después de modificar LESS:

``` bash
bin/magento setup:static-content:deploy -f en_US
bin/magento cache:clean
```

Recargar el navegador con `Ctrl + Shift + R`.

Si se requiere regenerar los estáticos del tema desde cero:

``` bash
docker exec magento-phpfpm-1 rm -rf pub/static/frontend/Vendor/customtheme
bin/magento setup:static-content:deploy -f en_US
```

El nombre `magento-phpfpm-1` es el del contenedor usado durante el
desarrollo; puede variar. Consultarlo con `docker compose ps`.

## 9. Decisiones técnicas tomadas

1.  **Módulo propio:** `Vendor_HelloWorld` mantiene la funcionalidad
    aislada del core y facilita su mantenimiento.
2.  **Ruta frontend propia:** `helloworld/index/index` permite probar el
    enrutamiento sin alterar rutas existentes.
3.  **Respuesta Raw en el controlador:** para mostrar "Hola Mundo" no se
    necesita crear layout ni plantilla.
4.  **Plugin `afterToHtml`:** modifica la salida del bloque sin
    reemplazar la clase original de Magento.
5.  **Filtro por `product.info.overview`:** evita insertar el texto en
    otras instancias del bloque Description.
6.  **Tema hijo de Luma:** reutiliza estilos y componentes del padre y
    mantiene las personalizaciones separadas.
7.  **Logo mediante layout XML:** `default.xml` modifica la
    configuración del bloque de logo sin editar el tema padre.
8.  **LESS mediante `_extend.less`:** utiliza el mecanismo de extensión
    de estilos de Magento, sin editar CSS generado ni archivos del core.
9.  **Modo Developer:** se mantuvo para facilitar desarrollo y
    depuración local. Se ejecutó el despliegue de estáticos
    explícitamente para regenerar y verificar los CSS.
10. **2FA deshabilitado solo localmente:** durante la práctica se
    deshabilitaron `Magento_AdminAdobeImsTwoFactorAuth` y
    `Magento_TwoFactorAuth` para facilitar el acceso al administrador.
    No se recomienda deshabilitar 2FA en producción.

## 10. Consideraciones

-   No modificar directamente archivos dentro de `vendor/`; implementar
    cambios en módulos o temas propios.
-   No subir claves de Marketplace, contraseñas ni archivos con
    secretos.
-   No ejecutar `setup:upgrade` ni `setup:static-content:deploy` en cada
    inicio; hacerlo cuando los cambios lo requieran.
-   Antes de producción, revisar modo de despliegue, permisos,
    compilación, archivos estáticos y seguridad.
-   Los comandos y rutas corresponden al entorno local utilizado y
    pueden variar si cambia la configuración Docker o la versión de
    Magento.
