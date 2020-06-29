[Wiki Home](Home) > [Graph Manager](Graph-Manager)

The Graph Manager consists of three sections:

* Connections
* Graph management
* Default server and graph

# Connections

The connections to Graphium servers are managed in the connections section at the top of the Graph Manager. You can connect to a server to manage the road network graphs, create new connections and edit or delete existing ones. New or edited connections are set in the Connection Editor. More information about the editor is available [here](Connection-Editor).

# Graph management

After connecting to a Graphium server, the graph names are listed in the table. You can view the graph versions of the selected graph name using the button 'Manage selected graph name' or by double-clicking the respective graph name in the table. New graph names can be added using the button 'Add...'.

![Graph Manager 1](https://github.com/graphium-project/graphium-qgis-plugin/blob/master/screenshots/graph_manager_1.png)

Graph versions are listed in another table. It contains the following attributes:

- ID
- Graph version
- Type: HD if HD dataset
- State: INITIAL | ACTIVE | DELETED
- Valid from: Start timestamp of the validity time period of the graph version
- Valid to: End timestamp of the validity time period of the graph version

The attributes "Valid from" and "Valid to" can be edited. Double click the value in order to edit the value. Use this feature with care.

![Graph Manager 2](https://github.com/graphium-project/graphium-qgis-plugin/blob/master/screenshots/graph_manager_2.png)

# Default server and graph

You can set a default server, graph name and graph version. This setting is used to auto-fill the respective parameter inputs at the algorithms. To change the default graph version, connect to the Graphium server in the Graph Manager, select the graph name in the dropdown and the graph version in the table and press the "Set as default" button.