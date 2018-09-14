In the [prior step]](https://github.com/sandiegodata/planning-database/wiki/Get-Started-with-QGIS) we installed a CKAN browser plugin and loaded two files, resulting in the acreen that looks like this:

![](http://planning.sandiegodata.org/assets/loaded-tracts-hpi.png)

In this step we will join the two files and create a map. The general process is: 

1. Open the layer properties for the "Tracts" layer by double clicking on it in the left-side layer browser. 
2. In the left-side menu of the layer properties, select 'joins'. Join the tracts layer to the hpi layer. 
3. Set the style to 

# 1. Open Layer properties

Double click on the "tracts" layer to open the tracts Layer properties. Then select "join" from the left side of the layer properties window and click the "+" at the bottom of the window  to get the "Add Vector Join" window. 

# 2. Join the layers

In this window you should select: 
* Join Layer: hpi
* Join field: geoid
* Target field: geoid

![](http://planning.sandiegodata.org/assets/tract-hpi-join.png)

# 3.  After the join, in the same Layer Properties window, click on the "style" entry in the left-side menu. The top pull down menu should read "Single Symbol". Change it to "Graduated". 

Then, select a column in the "Column" pull down list that you want to use to color your map. 

If you select a column to 
 

