[Algorithms](Algorithms) > [Graph Management](Algorithm-Group-Graph-Management) > `Graphium:RemoveGraphVersion`

This algorithm removes a graph version from the Graphium server. Its state will be changed to 'DELETED'.

# Input parameters

| ID | Parameter | Description |
| --- | --- | --- |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION * | Graph version |  |
| KEEP_METADATA | Keep metadata | If true, the graph metadata will be visible in the graph version list with state 'DELETED' (default True) |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph-Manager#default-graph-version)).

# Output

- OUTPUT_RESULT: State of the graph version (should be DELETED)