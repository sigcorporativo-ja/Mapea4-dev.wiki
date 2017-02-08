La presente guía pretende servir de ayuda en el desarrollo de plugins para Mapea4.  

Para realizar esta labor, el [paquete de desarrollo de plugins](https://github.com/sigcorporativo-ja/Mapea4-dev) simplifica en gran medida el trabajo a realizar, al automatizar las tareas de creación de estructura y contenido base del plugin. Partimos de la base de que el desarrollador ha usado dicho paquete para crear la estructura de su plugin, y dispone ya por tanto de los ficheros que se describen en esta guía.

**Fachada e implementación**  

En el desarrollo de Mapea 4 son importantes los conceptos de **fachada** e **implementación**. Uno de los objetivos de Mapea es independizar en medida de lo posible los desarrollos funcionales de las librerías de mapas en la que se apoyan (open layers, leaflet, etc.), de modo que adaptar un desarrollo a una nueva librería de mapas implique rehacer la menor parte posible.

Mapea 4 presenta una fachada común a todas las implementaciones con la que el desarrollador podrá realizar la mayoría de acciones. Bajo esta fachada están las distintas implementaciones que realizan las acciones concretas con las librerías en las que se basan.

Por tanto, a la hora de desarrollar un plugin es muy importante llevar a cabo todas las operaciones independientes de la librería de mapas base a la fachada del mismo, y dejar en la implementación las acciones que sí están ligadas a la librería base.  

**Dependencias entre componentes**  

Las dependencias entre los distintos componentes que desarrollemos de nuestro plugin (controles, capas, etc) se gestionan a través de la librería _closure_ de Google.  

La definición del plugin y todos sus componentes colgarán del namespace _M_, sin embargo, las dependencias se establecerán a partir del namespace _P_ ya que de lo contrario, el plugin renombrará la librería de Mapea al compilar.