# Números a Letras + Angularjs + WebApi !

## Descripción:
Éste aplicativo tiene por objetivo aceptar peticiones de traducción de números a letras a través de una aplicación web de una sola página, el modulo de procesamiento debe ser extensible, lo cual se traduce a que debe permitir transformar números a distintos idiomas, la aplicación de una sola página debe estar elaborada en angular y las peticiones atendidas por un modulo webapi bajo el esquema de desarrollo definido en Visual Studio  2015.

## Objetivos:
1. Configurar Angularjs
2. Configurar WebApi
3. Refactoring de módulo extensible que convierte [de números a Letras.](https://numbertoletter.codeplex.com/).
 
### Angularjs

Editar el archivo  [bower.json](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/bower.json) y agregar las siguientes referencias:

"angularjs": "1.3.15" <br/>
"angular-route": "1.3.15" <br/>
"angular-resource": "1.3.15" <br/>
"angular-bootstrap": "0.13.0" <br/>

Es necesario crear una plantilla base [Index.html](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/wwwroot/Index.html), en la cual se hará referencia a las librerías de angular. 

Crear la siguiente estructura de directorio en wwwroot:

+App<br/>
|--[WebApp.js](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/wwwroot/App/webApp.js)<br/>
|--[clientRoute.js](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/wwwroot/App/clientRoute.js)<br/>
|--+home <br/>
....|--+controllers<br/>
........|--[homeController.js](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/wwwroot/App/home/controllers/homeController.js)<br/>
....|--+html<br/>
........|--[home.html](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/wwwroot/App/home/html/home.html)<br/>
....|--+service<br/>
........|--[homeService.js](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/wwwroot/App/home/service/homeService.js)<br/>

## WebApi

1. Primero es necesario configurar [Startup.cs](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/Startup.cs)
2. Luego se ha definido la clase que sirve de enlace entre el controlador y la aplicación de una sola pagina elaborada con angular, en este caso la [Clase NumberModel](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/Models/NumberModel.cs)
3. Insertar el Controlador que procesará las peticiones solicitadas definiendo el método post, el cual retornará una cadena de texto con la equivalencia en letras del numero enviado, estando definido en la Clase  [NumberController](https://github.com/GinoLlerena/NumerosLetras/blob/master/src/WebApp/Controllers/NumberController.cs)

### Módulo de Conversión de Números a Letras

Tal como se menciona líneas arriba, se ha hecho un refactoring de dicho modulo tratando de aprovechar las nuevas características implementadas en C# 6, para tal efecto se ha considerado el uso de:<br/>
1. Operadores condicionales que comprueban los Null<br/>
2. Propiedades inicializadas en línea.<br/>
3. Lambda expressions en funciones.<br/>