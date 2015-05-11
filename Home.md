# Números a Letras !

## Objetivos:
1. Configurar Angularjs
2. Configurar WebApi
3. Refactoring módulo extensible que convierte números a letras.
 
### Angularjs

Editar el archivo  [bower.json](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/bower.json) y agregar las siguientes referencias:

"angularjs": "1.3.15" <br/>
"angular-route": "1.3.15" <br/>
"angular-resource": "1.3.15" <br/>
"angular-bootstrap": "0.13.0" <br/>

Es necesario crear una plantilla base [Index.html](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/wwwroot/Index.html), en la cual se hará referencia a las librerías de angular. 

Crear la siguiente estructura de directorio en wwwroot:

App<br/>
<tab to=t1>|----[WebApp](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/wwwroot/App/webApp.js)<br/>
<tab to=t1>|----[clientRoute](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/wwwroot/App/clientRoute.js)<br/>
<tab to=t1>|----home <br/>
<tab to=t1>|----controllers<br/>
<tab to=t1>|----[homeController.js](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/wwwroot/App/home/controllers/homeController.js)<br/>
<tab to=t1>|----html<br/>
<tab to=t1>|----[home.html](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/wwwroot/App/home/html/home.html)<br/>
<tab to=t1>|----service<br/>
<tab to=t1>|----[homeService.js](https://github.com/GinoLlerena/NumerosLetras/blob/master/WebApp/wwwroot/App/home/service/homeService.js)<br/>