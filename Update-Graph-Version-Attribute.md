[Algorithms](Algorithms) > [Graph Management](Algorithm-Group-Graph-Management) > `Graphium:UpdateGraphVersionAttribute`

This algorithm is used to update a metadata attribute (e.g. valid_from) of the graph version.

# Input parameters

| ID | Parameter | Description |
| --- | --- | --- |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION * | Graph version |  |
| ATTRIBUTE | Attribute |  |
| NEW_VALUE | New value |  |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph-Manager#default-graph-version)).

# Output

- OUTPUT_NEW_VALUE: New value