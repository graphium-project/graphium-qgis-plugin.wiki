[Algorithms](Algorithms) > [Graph Management](Algorithm-Group-Graph-Management) > `Graphium:AddGraphVersion`

The algorithm imports a new graph version to the Graphium server.

# Input parameters

| ID | Parameter | Description |
| --- | --- | ---
| SOURCE_FILE | Input graph file | Graphium dataset file in JSON format |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION * | Graph version |  |
| HD_WAYSEGMENTS | HD Waysegments | Indicates if dataset a High Definition (HD) dataset |
| OVERRIDE_IF_EXISTS | Override graph version if it exists | Boolean value that indicates if the graph version should be overridden if it already exists |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph Manager#default-graph-version)).

New graph version will be uploaded to the Graphium Server

# Output

- OUTPUT_STATE: State of the graph version