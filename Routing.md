[Algorithms](Algorithms) > [Utilities](Algorithm-Group-Utilities) > `Graphium:routing`

Use this algorithm to find the fastest or shortest route between two coordinates. The route can be optimized for different modes of transport.

This algorithm will only return results if a Graphium Neo4j server is specified.

# Input parameters

| ID | Parameter | Description |
| --- | --- | --- |
| START_COORDINATE | Start coordinate |  |
| END_COORDINATE | End coordinate |  |
| ROUTING_MODE | Select routing mode | Options include 'CAR', 'BIKE' and 'PEDESTRIAN' |
| ROUTING_CRITERIA | Select routing criteria | Options include 'LENGTH', 'MIN_DURATION' and 'CURRENT_DURATION' |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION * | Graph version |  |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph-Manager#default-graph-version)).

# Output

- OUTPUT: Vector dataset with line geometry representing the route
- OUTPUT_PATH: Geometry-less vector dataset containing a list of the route segments and directions 
