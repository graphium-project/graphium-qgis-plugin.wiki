[Algorithms](Algorithms) > [Utilities](Algorithm-Group-Utilities) > `Graphium:mapmatcher`

This algorithm is used to link trajectories to the road network. More information about the map matching process is available [here](https://github.com/graphium-project/graphium-neo4j#map-matching).

This algorithm will only return results if a Graphium Neo4j server is specified.

# Input parameters

| ID | Parameter | Description |
| --- | --- | --- |
| INPUT | Input track file | Trajectory file in GPX or (Graphium) JSON format |
| SERVER_NAME * | Graphium server | Refers to name set in connection editor |
| GRAPH_NAME * | Graph name |  |
| GRAPH_VERSION | Graph version | Options include 'VALID_AT_TIME_OF_TRAJECTORY' and 'CURRENTLY_VALID' |

(*) By default, these parameters are set to the selected default graph version (see [Graph Manager](Graph-Manager#default-graph-version)).

# Output

- OUTPUT_MATCHED_SEGMENTS: Vector dataset containing the matched segments
- OUTPUT_NR_OF_U_TURNS: Number of detected U-turns
- OUTPUT_NR_OF_SHORTEST_PATH_SEARCHES: Number of routings during the map-matching
- OUTPUT_LENGTH: Length in meter of the matched path
- OUTPUT_MATCHED_FACTOR: Matched factor of the matched trajectory
- OUTPUT_MATCHED_POINTS: Number of matched track points
- OUTPUT_CERTAIN_PATH_END_SEGMENT_ID: segment ID of the last certain segment

The produced vector dataset (OUTPUT_MATCHED_SEGMENTS) contains the following attributes:

- segmentId: ID of the segment
- startPointIndex: index of the first track point linked to the segment
- endPointIndex: index of the last track point linked to the segment + 1
- enteringThroughStartNode (true | false): indicates if the segment is entered through the start node
- leavingThroughStartNode (true | false):  indicates if the segment is left through the start node
- enteringThroughEndNode (true | false): indicates if the segment is entered through the end node
- leavingThroughEndNode (true | false): indicates if the segment is left through the end node
- startSegment (true | false): indicates if the segment is the first one
- afterSkippedPart (true | false): indicates if the segment is the first one after a part that could not be matched
- fromPathSearch (true | false): indicates if the segment was found using a path search (routing)
- uTurnSegment (true | false): indicates if the track has a u-turn at this segment
- weight: calculated map-matching weight for this segment
- matchedFactor: average distance to the segment of all track points linked to the segment
