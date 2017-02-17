**Eventos de interacción con la interfaz**  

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
En este caso la gestión se realizará en el método _addEvents_. Dentro del mismo, y teniendo ya acceso a los elementos html de la interfaz del plugin, podemos llamar a tantos métodos de fachada o implementación como sea necesario. Por ejemplo, supongamos que queremos gestionar el evento de selección en un selector html de nuestro plugin:  
```javascript
M.control.scaleSelectorControl.prototype.addEvents = function(html)
{   
   this.element_ = html;
 
   // Evento click del selector html del plugin, con id 'SelectEscala'
   var intBtn = this.element_.querySelector('select#SelectEscala');
   goog.events.listen(intBtn, goog.events.EventType.CLICK, this.intClick_, false, this);  
}

// Operaciones asociadas al evento del selector del plugin
 M.control.scaleSelectorControl.prototype.intClick_ = function(evt) 
{
    // Por ej. llamar a una función de la implementacion
    this.getImpl().SelectEscala();
 }
```  
El uso de la librería closure para la gestión de eventos ofrece una serie de [ventajas](https://developers.google.com/closure/library/docs/events_tutorial), pero no es la única opción. Otra manera de hacer lo anterior:  
```javascript
// Se asocia el evento click del SelectEscala
 var select = this.element_.querySelector('select#SelectEscala');
 var this_ = this;  
 select.addEventListener('change', function(e) {
    this_.getImpl().SelectEscala();
 });
``` 
**Eventos de Mapea**  

Además de gestionar los eventos de la interfaz, puede que necesitemos gestionar los [eventos definidos en Mapea](https://github.com/sigcorporativo-ja/Mapea4/wiki/Eventos):

Supongamos que en nuestro ejemplo queremos que cuando se lance el evento de mapa completo, se llame a una función que lea las escalas del mismo:

```javascript
M.control.scaleSelectorControl.prototype.addEvents = function(html)
{   
   this.element_ = html;
   // Este evento es propio de Mapea, no es de interfaz
   this.on(M.evt.COMPLETED, function() {
      // Llamamos a un metodo de la fachada
      this.readMapScales();
   }, this);
 ...
```  
**Eventos de mapa** 
 
También podemos necesitar gestionar eventos de la librería de mapas que estemos usando, lo cual tendría que hacerse siempre en la parte de implementación del plugin, claro está. Supongamos que nuestro plugin necesita ejecutar lógica cuando se produce cambio de vista en el mapa, y que usaremos un evento de la librería base OL en la que tenemos la implementación.   
```javascript
M.control.scaleselectorControl.prototype.addEvents = function(html)
{  
      this.element_ = html;
      
      // Cuando el mapa se haya completado, lanzamos la gestion de
      // eventos de mapa desde la impl
      this.facadeMap_.on(M.evt.COMPLETED, function() {
         this.readMapScales();
         this.getImpl().registerEvents();
      }, this);
...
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
      this.facadeMap_.un(M.evt.xxx...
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