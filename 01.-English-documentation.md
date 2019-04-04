A new file was uploaded to the master brach for English speakers. Also, all docstrings were translated. Here is a documentation of the graph_analysis file. Any grammar corrections are welcome.

**Atributes ** Name: description

* list: this list is an array of music21 chord-format entries
* file: reference to the xml input file
* nodes: the set of nodes created in the graph
* references: an array simmilar to list with the reference to the id of the nodes. It is useful to create matrixes
* edges_base: edges list
* incidence_matrix: incidence matrix
* adjacency_matrix: adjacency matrix
* aux_matrixes: array of auxiliary matrixes

**Method**: description

* **__init__:** sets the initial values for the Class GraphAnalysis in order to guarantee the creation of a new object. 
* **load_file**: this procedure opens a dialog window to load the XML file in which the set segmentation is stored.
* **generate_node(list_u, index):** generates a new set node. list_u: is a music21 object used to get the all node's information, index: is the identity of the node
* **confirm_inclusion(set_u):** confirms if the set is already part of the graph. set_u: current set. returns -1 if the node does not exist, but if it does, it returns the node's id number.
* **generate_edges_base:** reads the references list and builds the first edges based on the order of the list
* **generate_adjacency_matrix_d:** creates the adjacency matrix as in a directed graph.
* **generate_incidence_matrix:** creates the incidence matrix.
* **generate_graph:** once the file is loaded, this procedure turns the chord list into set objects over which the operations will be made.
* **add_node(set_u):** This method allows to add nodes manually when they cannot be added directly form de music XML file, for example when the set has too many pitches or when micotones are used. set_u: list of pitches as MIDI numbers.
* **add_edge(self, init, ending):** adds an edge defined by the user or automated procedure. init: begening node, ending: ending node.
* **delete_edge(self, index):** deletes an edge in the list edges_base. index: possition of the edge in the list edges_base.
* **join_with_graph(self, graph2):** joins two sub-graphs. It is a very useful method that connects with the analytical practice of form segmentation.
* **add_auxiliary_matrix(matrix, name):** adds AuxiliaryMatrix objects to the aux_matrixes array. Those can be consulted, modified and exported. matrix: matrix or procedure to generate a matrix, name: text to identify the matrix.
* **get_by_name(forte_name):** looks for the node with the provided forte name. forte_name: provided forte name for the set.
* **get_by_id(ident):** given an identification number, returns the forte name of the set.
* **get_by_set(set_u):** looks for the node with the provided set. set_u: elements in the set [list].
* **search_quality_relations:** runs through the adjacency matrix to find Tn/tnI or quality change relations and assigns a number according to the case: 1 for transposition, 2 for inversion, 3 fot quality change, and with the latter one, an amount according to the magnitud of the transformation, which is presented as voice leading metric, angle and distance in SPECTRA.
* **get_adjacent_set_nodes(ident):** returns a list of the adjacent sets to a given set. ident: identification number og the set.
* **export_graph:** exports to CSV files the nodes and edges of the graph. This files are intended to be used with Gephi to generate the visual representation.
* **export_matrix_q:** exports the first auxiliary matrix, the quality change relations, into a CSV file with the edges and the information of the relations stored in the matrix.
* **export_aux_matrix(index):** exports the selected auxiliary matrix. index: position in the auxiliary matrix array.
* **save_as:** saves in a txt file with JSON codification.
* **open_net:** allows to read a TXT file with JSON codification where a graph has been stored.
* **export_tendency_q:** exports a CSV file with the quality auxiliary matrix values.
* **export_tendency_aux_matrix(index): exports a CSV file with the associated values to each pair in an auxiliary matrix defined by the user. index: position in the auxiliary matrix array.
