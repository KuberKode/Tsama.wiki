By default you will have access to various variables from the PHP super global [$_SERVER](https://www.php.net/reserved.variables.server) but the Tsama framework have a few static methods that can also return not just the global variables but also certain logic applied to the super global arrays and the result thereof as well as the arrays for the Tsama global variables such as $_WEB_CONFIG and $_DB_CONFIG and $_THEME_CONFIG.

By default you should be able to access the Server class via the Tsama namespace. Example:

```
<?php 
namespace Tsama;

$basedir = Server::GetFullBaseDir();

?>
```
or simply
```
$basedir = Tsama\Server::GetFullBaseDir();
```

The following methods are available:

## Server::GetProtocol()
Returns either `http` or `https` depending on the protocol enabled for your website. 

_NB: This differs from the super global  `$_SERVER['SERVER_PROTOCOL']`_

## Server::GetBaseDir()
Returns the base directory of your website installation.

## Server::GetDocumentRoot() or Server::GetDocRoot()
Returns the super global `$_SERVER['DOCUMENT_ROOT']`

## Server::GetDomain()
Returns the super global `$_SERVER['SERVER_NAME']`

## Server::GetPort()
Returns the super global `$_SERVER['SERVER_PORT']`

## Server::GetSubDir()
Returns the subdirectory the framework is installed in if different than the root of your website. 

_This is Tsama specific_

## Server::GetBaseUrl()
Returns the base url of your website, ending in a / . Example: `http://tsama.local/`

_This is Tsama specific_

## Server::GetFullBaseDir()
Returns exactly the same value as `Server::GetBaseDir()`

_This is Tsama specific_

## Server::GetFullSubDir()
Returns a formatted value of the subdirectory. Example: `/subdir/`

_This is Tsama specific_

## Server::GetRoute()
Returns an array with the current url route. 

Example: `http://tsama.local/page/carousel` will return `array( 'page', 'carousel' )`

_This is Tsama specific_

## Server::GetService()
Returns the current service being called.

_NB: The service is always first item in the route._

Example: `http://tsama.local/page/carousel` will return `page` as the service.

_This is Tsama specific_

## Server::GetWebsiteConfig ( [optional] $configName = null )
Returns the $_WEB_CONFIG array or a specific config within the array as an item of an array.

Example:

```
$siteConf = Server::GetWebsiteConfig();

$siteName = $siteConf["NAME"];
```
or
```
$siteConf = Server::GetWebsiteConfig("NAME");

$siteName = $siteConf["NAME"];
```
_This is Tsama specific_

## Server::GetDatabaseConfig ( [optional] $configName = null )
Returns the $_DB_CONFIG array or a specific config within the array as an item of an array.

Example:

```
$dbConf = Server::GetDatabaseConfig();

$dbDriver = $dbConf ["Driver"];
```
or
```
$dbConf = Server::GetDatabaseConfig("Driver");

$dbDriver = $dbConf ["Driver"];
```

_This is Tsama specific_

## Server::GetThemeConfig( [optional] $configName = null )
Returns the $_THEME_CONFIG array or a specific config within the array as an item of an array. The array will contain values from the default site theme configured in $_WEB_CONFIG.

Example:

```
$themeConf= Server::GetThemeConfig();

$themeConf= $dbConf ["BOOTSTRAP_MODE"];
```
or
```
$themeConf = Server::GetThemeConfig("BOOTSTRAP_MODE");

$themeConf = $dbConf ["BOOTSTRAP_MODE"];
```

## Server::GetTsamaVersion( )
Returns the Tsama version from $_TSAMA_VERSION

Example:

```
$version = Server::GetTsamaVersion();

```

_This is Tsama specific_

**NEXT** &raquo; [Adding content](https://github.com/KuberKode/Tsama/wiki/adding-content) &laquo;