## mipluginControl.js  
**> Constructor**  
Al igual que hicimos con el plugin, proveemos la dependencia de nuestro control con la directiva _provide_, y definimos su constructor. En este constructor realizaremos normalmente los siguientes pasos:      
```javascript  
goog.provide('P.control.miPluginControl');

M.control.miPluginControl = (function() {
   // 1. Comprobar que la implementación usada del mapa tiene disponible el control
   // que estamos creando
   if (M.utils.isUndefined(M.impl.control.miPluginControl)) {
      M.exception('La implementación usada no crea controles miPluginControl');
   }
   // 2. Instanciar la implementación del control
   var impl = new M.impl.control.miPluginControl();

   // 3. Llamar al super constructor (scope, implementation, controlName)
   goog.base(this, impl, "miPlugin");
});
// 4. Especificamos la directiva para heredar de M.Control
goog.inherits(M.control.miPluginControl, M.Control);

```
**> createView**  
Con este método generamos la vista del control, que además es parámetro de salida. Puede implementarse de dos formas:
  
1. La forma recomendada es haciendo uso de **templates de [handlebars](http://handlebarsjs.com/)**. Creamos un template en la [carpeta templates](https://github.com/sigcorporativo-ja/Mapea4-dev/wiki/templates-miplugin.html) del plugin.  
Y devolvemos la compilación de dicha plantilla especificando su nombre y extensión al método _M.template.compile_:
  ```javascript
  // OPCION A: Compilar el template indicando unicamente su nombre, para que lo incluya
  // en el plugin final compilado (recomendado)
  M.control.miPluginControl.prototype.createView = function(map) {
     return M.template.compile('miplugin.html');
  };

  // OPCION B: Externalizar el template indicando una url, para que lo busque ahi
  M.control.miPluginControl.prototype.createView = function(map) {
     return M.template.compile('[http://url/]miplugin.html',{
                'jsonp':true
      });
  };
  
  ```
2. Otra opción es devolver directamente el HTML creándolo con javascript mediante la API DOM del navegador, por ejemplo:  

  ```javascript  
  M.control.miPluginControl.prototype.createView = function(map) {
    var ctrlDiv = document.createElement('div');
    ctrolDiv.className = 'mi-control-plugin';
    return ctrlDiv;
  };  
  ```
  
Es probable que la vista del control deba tener eventos asociados cuando se interactúa con ella. Para saber más sobre cómo gestionarlos: [gestión de eventos](https://github.com/sigcorporativo-ja/Mapea4-dev/wiki/eventos).  

Otro aspecto importante de este método es que recibe como parámetro de entrada el mapa al que pertenecerá. En caso de que nuestro control necesite acceder al mismo y sus características, podemos inicializar una variable interna para que haga referencia a dicho mapa, y así esté disponible desde cualquier punto del control en su fachada:  
```javascript  
  M.control.miPluginControl.prototype.createView = function(map) {
    this.facadeMap_ = map;
    ...
  };  

 M.control.miPluginControl.prototype.otraFuncion(){
    var nivelZoom = this.facadeMap_.getZoom();
    ...
 }
``` 

**> getActivationButton**  
Este método devuelve el elemento HTML que representará el botón que activará y desactivará el control. Recibe el HTML generado por _createView_. En nuestro ejemplo, es un botón con id “m-miplugincontrol-button”:  
```javascript  
M.control.miPluginControl.prototype.getActivationButton = function(html) {
   return html.querySelector('button#m-miplugincontrol-button');
};
``` 