Algunos plugins tienen un ciclo de uso simple: se activan, el usuario interactúa con el mapa, y se desactivan. Puede incluso que estén siempre activos y no tengan botón asociado para activarlos/desactivarlos. Sin embargo, es común que el plugin necesite una interfaz para que el usuario interactúe con ella, o en la que deba mostrar información. Esa interfaz se define en la plantilla o template. 

```html
<div class="m-miplugin">
   <button id="m-miplugincontrol-button">Show message</button>
</div>
```  
La interfaz puede ser tan simple o compleja como sea necesario. Los estilos pueden definirse en el fichero [miplugin.css](https://github.com/sigcorporativo-ja/Mapea4-dev/wiki/facade-assets-css-miplugin.css).  

En la sección [Gestión de parámetros](https://github.com/sigcorporativo-ja/Mapea4-dev/wiki/parametros) de esta wiki se explica cómo pueden utilizarse en el template parámetros establecidos por el plugin.

El plugin se encarga de la lógica asociada a esta vista, incluida la [gestión de eventos]().  