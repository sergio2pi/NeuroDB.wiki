# Ejemplo de uso

En una sesión experimental se registra la actividad cerebral de un ratón. A este animal se le han colocado una cantidad N de electrodos, cada uno representa un canal del cual obtendremos una señal.

La respuesta a estímulos se verán reflejadas en picos de mayor amplitud que la señal promedio. Estos picos tienen una forma especifica y son llamados "spikes".

![Signals](http://web.fi.uba.ar/~shinojosa/ratspikes.png)

En una sesión se pueden obtener miles de spikes y los que comparten características similares, se puede decir que pertenecen a un mismo grupo de neuronas. Mediante técnicas denominadas de "clustering" se los agrupa en "clusters".

![clustering](http://web.fi.uba.ar/~shinojosa/clustering.png)

Con los clusters, por ejemplo, se puede deducir que sector o que grupo de neuronas tuvo más actividad ante un estimulo.

Los registros de cada canal son guardados en archivos binarios. Neurodb permite levantar estos archivos, reconstruir la señal de cada canal, quitarle el ruido, obtener los spikes y los clusters, y guardarlos en una base de datos. También posee una interfaz para recuperar la información deseada.