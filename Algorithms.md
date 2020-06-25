Performing graph management tasks or queries is done via QGIS algorithms within the extensive QGIS processing framework. This page lists all available Graphium algorithms as well as some hints on how to apply them.

# Algorithm List

These algorithms are available:

* Graph Management
  * [Gip 2 Graphium Converter](Algorithms/Graph Management/Gip 2 Graphium Converter)
  * [OSM 2 Graphium Converter](Algorithms/Graph Management/OSM 2 Graphium Converter)
  * [Add Graph Version](Algorithms/Graph Management/Add Graph Version)
  * [Activate Graph Version](Algorithms/Graph Management/Activate Graph Version)
  * [Update Graph Version Attribute](Algorithms/Graph Management/Update Graph Version Attribute)
  * [Remove Graph Version](Algorithms/Graph Management/Remove Graph Version)
  * [Set Default Graph Version](Algorithms/Graph Management/Set Default Graph Version)
* Graph Data
  * [Add Segment Geometry](Algorithms/Graph Data/Add Segment Geometry)
  * [Update Segment Geometry](Algorithms/Graph Data/Update Segment Geometry)
  * [Download Graph Version](Algorithms/Graph Data/Download Graph Version)
* Utilities
  * [Map Matcher](Algorithms/Utilities/Map Matcher)
  * [GPX to JSON converter](Algorithms/Utilities/GPX to JSON converter)
  * [Routing](Algorithms/Utilities/Routing)

# Algorithm Usage

The algorithms are used for graph management tasks or graph queries. They can be accessed through several options:

- **Toolbox** (Gearwheel icon, Ctrl + Alt + T; highlighted in red in figure): Navigate to the Graphium node to find all algorithms.
- **QGIS locator** (input at the bottom left, Ctrl + K; highlighted in blue in figure): Type the name of the algorithm and hit Enter to start a algorithm.
- **Graph manager** (highlighted in green in figure): Some algorithms like adding, activating or removing a graph version can be initiated via buttons at the graph manager.

Other usage options include (1) the graphical modeler where several algorithm are combined to a processing model and (2) batch processing where one algorithm is executed for multiple datasets. More details about the QGIS processing framework are available [here](https://docs.qgis.org/3.10/en/docs/user_manual/processing/intro.html).