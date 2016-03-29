# Welcome to the mask plugin wiki!

Mask plugin was developped by Xavier Culos (AEAG) and contributed by Hugo Mercier (Oslandia) on funding by Agence de l'eau Adour Garonne. 

That tool is designed to help users to quickly generate cartographic masking layer to enlight an area of interest. 

Current features are:
* creates or modify a mask relying on current polygon selection (on active layer)
* creates or modify a mask via a call of do_mask function so that mask can be called programmatically from other plugins
* opens a dialog to choose mask layer properties:
  * style options (default is inverted polygon renderer + border shading)
  * buffer around mask 
  * filter labels of features falling outside area of interest (achieved by a $in_mask boolean filter on labeling placement options)
  * choose mask layer format (Memory or any OGR datasource)
 
See tutorial video here [https://www.youtube.com/watch?v=u29yGSQhX2g](https://www.youtube.com/watch?v=u29yGSQhX2g)

#How to use it ?
##Quick mask
1. Select some polygon feature(s) on a vector layer
2. Hit Mask Button ![mask button icon](https://github.com/aeag/mask/blob/master/mask/aeag_mask.png)
3. Choose mask properties (default should be just fine)
![mask_properties.png](https://github.com/aeag/mask/blob/master/doc/mask_properties.png)

##Advanced properties
### Style
This is QGis style chooser widget. You can save you style as a default for the plugin, and use Qgis style library to store different preformated styles. 
Current style relies on the inverted polygon renderer. Be aware that switching to another renderer will cover your zone of interest, not the area outside. 
### Buffer
It is possible to enlarge mask geometry by applying a buffer on it. Units parameters is the size of the buffer, in map units (meters for most projections)

### On the fly simplification

### Labeling filters

### Output format

##In Atlas map generation workflow: autogenerate masks features

##Call it from a plugin or python script of your own (API)



