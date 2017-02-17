## miplugin.js  

El espacio de nombre será el nombre del plugin añadido al espacio de nombre _P.plugin_. Si va a contener uno o varios controles, deberá incluir las directivas _require_ de closure correspondientes:
```javascript  
goog.provide('P.plugin.miPlugin');
goog.require('P.control.miPluginControl');
```
**> Constructor**  
En este constructor instanciaremos el plugin que se esté usando y llamamos al super (al constructor de M.Plugin del que heredamos) mediante la directiva base de closure. Una vez definido el constructor tenemos que indicar que nuestro plugin hereda de _M.Plugin_ a través de la directiva _inherits_ de closure:
```javascript  
M.plugin.miPlugin = (function() {
	goog.base(this);
});
goog.inherits(M.plugin.miPlugin, M.Plugin);
```
También en este método podemos declarar las variables que deba tener el plugin, que dependerán de las necesidades del mismo. Por lo general, hay tres variables que tener en cuenta:  

* El nombre del plugin
* El objeto mapa.
* El panel del plugin, en caso de que vaya a tener y gestionarlo.
* El o los controles que forman parte del plugin.  

Así lo anterior quedaría:  
```javascript  
M.plugin.miPlugin = (function() {

   this.name = 'miPlugin';
   this.facadeMap_ = null;
   this.control_ = null;
   this.panel_ = null;
	
   goog.base(this);
});
goog.inherits(M.plugin.miPlugin, M.Plugin);
```


**> addTo**   
Será llamado una vez que se añada al mapa. Este es el método principal de un plugin ya que recibe como parámetro la instancia del mapa sobre el cual funcionará. Las acciones que podemos realizar en este método incluyen:  
* Asignación del objeto mapa.
* Inicialización de posibles controles internos.
* Inicialización del posible panel contendor.  

Por ejemplo, si nuestro plugin contendrá un control, en este método será donde lo creemos y lo añadamos al mapa:  
```javascript  
M.plugin.miPlugin.prototype.addTo = function(map) {
   // Inicializamos controles 
   this.control_ = new M.control.miPluginControl();
   map.addControls([this.control]);
   // Guardamos referencia al mapa contenedor
   this.facadeMap_ = map;
};
```  
Si el plugin dispone de un Panel, al añadir el control al mismo, este lo añadrirá a su vez al mapa, por lo que no tendremos que hacerlo explícitamente:

```javascript  
  this.panel_ = new M.ui.Panel('mipanel', {
                "collapsible": false,
                "className": "m-map-info",
                "position": M.ui.position.TR
        });
    }
  // esto asigna a su vez el panel al control
  this.panel_.addControls(this.control_);
  this.map_.addPanels(this.panel_);
```  
Es recomendable que después de añadir el plugin al mapa, se lance el evento M.evt.ADDED_TO_MAP. Cada plugin, en función de su lógica interna, deberá hacer unas u otras comprobaciones previas (¿están inicializados los controles internos? etc.). Por ejemplo:
```javascript  
var this_ = this;
  // Cuando el control se haya añadido al mapa, lanzo el evento
  this.control_.on(M.evt.ADDED_TO_MAP, function (){
       this_.fire(M.evt.ADDED_TO_MAP);} );
};
```

**> destroy**  
Este método será ejecutado cuando el plugin sea removido del mapa. Es decir, será en este método donde tendremos que deshacer los cambios que realizó dicho plugin. Por ejemplo, para el caso anterior, tendremos que eliminar el control personalizado del mapa:  
```javascript  
M.plugin.miPlugin.prototype.destroy = function(map) {
   this.facadeMap_.removeControls([miControl]);
   this.facadeMap_ = null;
};
```
**> getControl**  
Dar acceso a los posibles controles internos desde fuera del plugin es opcional, el desarrollador deberá evaluar si es necesario o si facilita su uso.  
```javascript  
M.plugin.miPlugin.prototype.getControl = function() {
   if(this.control_){
    return this.control_;
   }
};
```