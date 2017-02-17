**Eventos: de interacción con la interfaz y de Mapea**  

La gestión de los eventos en el pugin se suele iniciar en la [fachada del control](https://github.com/sigcorporativo-ja/Mapea4-dev/wiki/facade-js-mipluginControl.js), después de haber compilado el _template_ en el método _createView_, ya que necesitamos tener acceso a los **elementos** html de la interfaz del plugin:  
```javascript
M.control.scaleSelectorControl.prototype.createView = function(map) 
{
  var this_ = this;    
  var promise = new Promise(function(success, fail) {
    M.template.compile('mapea/plugins/scaleSelector/templates/scaleSelector.html', {
           'vars': {'scales':this_.scales_}
     }).then(function(html) {
          this_.addEvents(html);
          success(html);
     });   
    });
    
    return promise;
};
```  
En este caso la gestión se realizará en el método **_addEvents_**. Dentro del mismo, y teniendo ya acceso a los elementos html de la interfaz del plugin, podemos llamar a tantos métodos de fachada o implementación como sea necesario.  

_Ejemplo 1_ - Nuestro plugin consiste en un selector de escalas, pero en vez de recibirlas como parámetros en el constructor, queremos que se rellene el selector con las escalas del mapa (cuando este está [completo](https://github.com/sigcorporativo-ja/Mapea4/wiki/Eventos)):   
```javascript
M.control.scaleselectorControl.prototype.addEvents = function(html)
{
// Obtengo el selector a rellenar   
var selector = html.querySelector('select#SelectEscala');

// Cuando el mapa tiene todas sus escalas ya calculadas (M.evt.COMPLETED) 
 this.map_.on(M.evt.COMPLETED, function() {
         // Tengo una funcion para leer las escalas del mapa
         this.readMapScales(selector);
      }, this);
```  

_Ejemplo 2_ - Supongamos que queremos además gestionar el evento de selección de escala en el select. Añadiríamos a lo anterior lo siguiente:  
```javascript  
goog.events.listen(intBtn, goog.events.EventType.CLICK, this.selectEscala(), false, this);
```  
El uso de la librería closure para la gestión de eventos ofrece una serie de [ventajas](https://developers.google.com/closure/library/docs/events_tutorial), pero no es la única opción. Otra manera de hacer lo anterior:  
```javascript
 var this_ = this;  
 selector.addEventListener('change', function(e) {
      this_.selectEscala();
   },this);
``` 

**Eventos de mapa** 
 
También podemos necesitar gestionar eventos de la librería de mapas que estemos usando, lo cual tendría que hacerse siempre en la parte de implementación del plugin, claro está. Supongamos que nuestro plugin necesita ejecutar lógica cuando se produce cambio de vista en el mapa, y que usaremos un evento de la librería base OL en la que tenemos la implementación.   
```javascript
      this.map_.on(M.evt.COMPLETED, function() {
         this.readMapScales(selector);
         // Accedemos a la impl para los eventos de la libreria de mapas
         this.getImpl().registerEvents();
      }, this);
```  
Y en la implementación del plugin:  
```javascript
M.impl.control.scaleselectorControl.prototype.registerEvents = function() {
      if (!M.utils.isNullOrEmpty(this.facadeMap_)) {
         // Si cambia el nivel de zoom hay que actualizar la escala
         this.facadeMap_.getMapImpl().on('moveend', updateScaleValue, this);
      }
   };
```  
**Desvincular eventos**  

Es muy importante tener en cuenta que si vinculamos eventos, debemos desvincularlos en caso de que el plugin se elimine del mapa, o podrían ocasionarse errores. Normalmente, el proceso de desvinculación de eventos se iniciará con las destrucción del plugin en su método destroy:
```javascript
M.plugin.scaleselector.prototype.destroy = function(map) {
   this.control_.unregisterEvents();
...
```
En la fachada podemos desvincular los eventos de Mapea, y llamar si es necesario a la desvinculación de eventos de la implementación, en caso de que los hubiera:
```javascript  
M.control.scaleselectorControl.prototype.unregisterEvents = function() {
     // desvinculamos eventos de Mapea
      this.map_.un(M.evt.xxx...
     // desvinculamos eventos de implementacion
      this.getImpl().unregisterEvents();
   };
...
``` 
```javascript  
M.impl.control.scaleselectorControl.prototype.unregisterEvents = function() {
   if (!M.utils.isNullOrEmpty(this.facadeMap_)) {
      this.facadeMap_.getMapImpl().un('moveend', updateScaleValue, this);
   }
};
```