### class ArcGISProject
Provides access to ArcGIS Pro project methods and properties. A reference to this object is essential for most map scripting operations.

Link: http://pro.arcgis.com/en/pro-app/arcpy/mapping/arcgisproject-class.htm

### ArcGISProject.listMaps()
Returns a Python list of Map objects in an ArcGIS project (.aprx).

### class Map
The Map is the primary object for referencing and managing layers and tables within an ArcGIS Pro project.

Link: http://pro.arcgis.com/en/pro-app/arcpy/mapping/map-class.htm

### Map.listLayers()
Returns a Python list of Layer objects that exist within a map.

### class SpatialReference
Each part of the spatial reference has a number of properties (especially the coordinate system) that defines what map projection options are used to define horizontal coordinates.

Link: http://pro.arcgis.com/en/pro-app/arcpy/classes/spatialreference.htm

class env
Environment settings are exposed as properties on ArcPy's env class. These properties can be used to retrieve the current values or to set them. Geoprocessing environment settings can be thought of as additional parameters that affect a tool's results.

Link: http://pro.arcgis.com/en/pro-app/arcpy/classes/env.htm