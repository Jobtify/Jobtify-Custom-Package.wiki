
1.  Antes de la instalación debes asegurarte de lo siguiente:
* Contar con servidor apache + php 5.6 o superior
* Contar con las claves de acceso a Jobtify API Enterprise y el servicio activado.
* mod_rewrite activado.


2. Para la correcta instalación se debe clonar o descargar el proyecto, descomprimir y copiar todos los archivos en la ruta raíz a instalar. Por ejemplo:

> http://tuempresa.com/careers

> http://tuempresa.com/empleo

> http://vacantes.empresa.com

3. A continuación es necesario modificar el archivo config.php ubicado en la raíz de la carpeta de instalación:

3.1.   Configuraciones principales del sitio 
* Si tu instalación está en una sub carpeta del dominio principal, la configuración debe ser la siguiente:
>Para: http://tuempresa.com/vacantes


`define('ROOT_PATH', $_SERVER['DOCUMENT_ROOT'].'/');`
>
`define('__DR__', ROOT_PATH.'vacantes/');`
>
`define('__PATH__', 'http://'.$_SERVER['SERVER_NAME'].'/vacantes');`

* Si tu configuración está en la carpeta raíz de un dominio o sub dominio bastará con los siguiente:
> Para: http://empleodetuempresa.com/

`define('ROOT_PATH', $_SERVER['DOCUMENT_ROOT'].'/');`
>
`define('__DR__', ROOT_PATH.'/');`
>
`define('__PATH__', 'http://'.$_SERVER['SERVER_NAME'].'/');`


3.2. Personaliza la etiqueta "title" en el HTML del sitio.
>
`define('__NOMBRE__', "Jobtify Demo"); `


3.3. Define el icono (Facivon) del sitio web
>
`define('__FAVICON__', "URL_DE_TU_FAVICON");`


3.4. Define el TOKEN de acceso a API Enterprise.
>
`define('__TOKEN__', 'XXXXXXXXXXXXXXXXXXXXXXX');`

3.5. Define la clavee de acceso a API Enterprise.
>
`define('__KEY__', 'XXXX');`


3.6. Define el menú del sitio.
Si bien el menú puede ser insertado de manera automática desde el momento que se crea una plantilla personalizada, la intención de crear un menú automático es ayudar a la implementación fácil y rápida de aquellos que no está familiarizados con la programación y utilizan plantillas prediseñadas por nuestro equipo.
>
    define('__MENU__',serialize([
    	array("NOMBRE" => "Inicio", "URL"=> "", "TARGET"=>"_self"),
    	array("NOMBRE" => "Ofertas", "URL"=> "ofertas", "TARGET"=>"_self"),
    	//array("NOMBRE" => "Nosotros", "URL"=> "nosotros", "TARGET"=>"_self"),
    	])
    );

Parámetros:
* NOMBRE: Es el nombre del item del menú.
* URL: Es la dirección local que llevará al dar clic en el item del menú.
* TARGET: Es el tipo de direccción, puede ser un enlace (_SELF) interno o externo (_BLANK).

**Importante**. Puedes agregar rutas locales en la URL del menú o agregar rutas externas. Para las rutas externas solo asegúrate de incluir el http://.

3.7. Define la plantilla a utilizar. Usted puede personalizar su bolsa de empleo tanto como lo requiera, puede utilizar algunas de las plantillas predeterminadas o crear su propia plantilla. Para utilizar una plantilla es necesario definirla.

`define('__TEMPLATE__', 'default');`

Importante: Debe existir una carpeta con el nombre de la plantilla en **/themes/**

3.8. Define las páginas nuevas del sitio: Usted puede crear tantas páginas dentro de su bolsa de empleo como sea necesario, para ello necesita hacer dos cosas importantes. La primera es definirla en el siguiente bloque y la segunda es crearla dentro de la carpeta de su plantilla. Por ejemplo, si desea crear la ruta "www.miempresa.com.com/empleo/nosotros", debe crear el archivo nosotros.php dentro de su carpeta de plantilla y definirla a continuación. No es necesario especificar la extensión php del archivo, JCP lo hace de manera automática.

    define('__PAGES__', serialize([
    		array("SLASH" => "nosotros", "ARCHIVO" => "nosotros"),
    		array("SLASH" => "Busqueda", "ARCHIVO" => "busquedaavanzada"),
    		array("SLASH" => "terminos-y-condiciones-de-uso", "ARCHIVO" => "terminos"),
    		array("SLASH" => "aviso-de-privacidad", "ARCHIVO" => "privacidad"),

    	])
    );

Parámetros:
* SLASH: Es el nombre de la dirección/directorio que invocará a la plantilla: Por ejemplo: "www.miempresa.com.com/empleo/nosotros".
* ARCHIVO: Es el nombre del archivo con extensión .php que invocará desde su carpeta de plantilla personalizada.