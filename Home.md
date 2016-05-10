ThreeDiToolbox is a QGIS plugin for working with 3Di models and netCDF results. For more information on 3Di see: http://www.3di.nu/

## How to use

![threeditoolbox_icons_menu](https://github.com/nens/threedi-qgis-plugin/blob/master/wiki/threeditoolbox_icons_menu.png)

You can access the plugin functionality via the plugin menu in QGIS, or, via the buttons on the toolbar (see screenshot above). The buttons on the toolbar are respectively for: (1) about information, (2) adding 3Di results (datasources), (3) opening the toolbox, (4) opening the graph tool, (5) opening the sideview tool.

### Adding datasources

For most use cases you will want to add datasources. To do so click on the 'add 3Di results' button and select your spatialite and netCDF files. The plugin can automatically generate the network layers from the netCDF and add it to the map if you select a netCDF with geometry information.

### Graph

The graph tool is for visualizing timeseries. Click on the tool to open it in a dock. You can now select features on the map if you have an active layer and add them to the graph. Multiple features are supported. The following layers are supported:

* the network layers generated from the netCDF
* v2 views
* (sewerage views)

The graph tool uses pyqtgraph. This means it has built-in support for adjusting the axes and also for exporting to various formates. Right-click on the graph to see the options.