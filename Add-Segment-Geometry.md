[Algorithms](Algorithms) > [Graph Data](Algorithm-Group-Graph-Data) > `Graphium:AddSegmentGeometry`

This algorithm adds way segment geometries to a vector dataset that does not have a geometry yet.

# Input parameters

| ID | Parameter | Description |
| --- | --- | --- |
| INPUT | Input layer | Vector layer without a geometry column |
| FIELD_SEGMENT_ID | Segment ID field | Attribute of selected vector layer that contains the segment ID |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION * | Graph version |  |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph Manager#default-graph-version)).

# Output

- OUTPUT_SEGMENTS: A new vector layer with line geometries representing the segments. The attributes are copied to the new layer.
- OUTPUT_SEGMENT_COUNT: Total number of segments
- OUTPUT_SEGMENT_WITH_GEOMETRY_COUNT: Number of segments where a geometry has been found