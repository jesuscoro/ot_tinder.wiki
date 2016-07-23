# Aplicación de ejemplo.

Aplicación que muestra un listado de personas permitiéndonos seleccionar qué personas nos gustan. 

Está estructurada en 3 módulos, app, data y domain

## App
Capa de presentación de datos. Es una aplicación Android que Contiene Activities, Fragments y todos los controles y componentes típicos de una aplicación. Sigue el patrón MVP (Model-View-Presenter).

Utiliza las librerías:
* Glide ([https://github.com/bumptech/glide](https://github.com/bumptech/glide)) para mostrar imágenes
* ButterKnife ([http://jakewharton.github.io/butterknife/](http://jakewharton.github.io/butterknife/)) para inyección de dependencias de la vista



## Data
Capa de datos de la aplicación. Puede obtener