
1. [Install QGIS](https://qgis.org/en/site/forusers/download.html)
2. In QGIS, install the CKAN Plugin. 
3. Using the CKAN Plugin, load datasets for the Planning Project. 
4. Join Data files to attribute files
5. Create thematic maps. 

# 1. Install QGIS

Visit the [download page](https://qgis.org/en/site/forusers/download.html) and install QGIS 2.18. If you are installing on a mac, follow the instruction carefully, because you actually have to install several parts separately. Do not use QGIS 3, since the plugin we need is only available for QGIS 2.18. 

# 2. Install and COnfigure the CKAN Plugin. 

Start QGIS. In the `Plugins` menu click on `Manage and Install Plugins ...`. Search for "CKAN" and you should find the "CKAN-Browser" plugin. CLick on the name, then click on the "install " button. 

After installing the plugin, close the plugin browser, then click on the `Plugins` menu item again, and select the new option, `Open Data (CKAN) Browser`' Select the `Settings` sub-menu. In the first test box in the upper left, under the heading "Current OpenData (CKAN) Server" enter this URL: 

```
https://data.sandiegodata.org/api/3
```
Text the connection, and if it works, click 'Save' to close the window. 








