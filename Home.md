# Welcome to the mask_plugin wiki!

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

##In Atlas map generation workflow: autogenerate masks features

##Call it from a plugin or python script of your own (API)



