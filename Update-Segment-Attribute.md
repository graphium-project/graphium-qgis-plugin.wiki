[Algorithms](Algorithms) > [Graph Data](Algorithm-Group-Graph-Data) > `Graphium:UpdateSegmentAttribute`

This algorithm writes an attribute of a graph segment in a field of the vector data set.

This algorithm can modify layer features "in-place" (without creating a new layer, [more information](https://docs.qgis.org/3.10/en/docs/user_manual/working_with_vector/editing_geometry_attributes.html#the-processing-in-place-layer-modifier)).

# Input parameters

| ID | Parameter | Description |
| --- | --- | --- |
| (INPUT) | Input layer | Only applies if used not in-place |
| FIELD_SEGMENT_ID | Segment ID field | Attribute of selected vector layer that contains the segment ID |
| SEGMENT_ATTRIBUTE | Segment Attribute |  |
| FIELD_TARGET | Target field (will be updated) | Attribute of selected vector layer that will be updated with the attribute value |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION * | Graph version |  |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph Manager#default-graph-version)).

# Output

- In-place mode: Features with updated geometries in selected vector layer
- Normal mode: New vector layer with updated attributes