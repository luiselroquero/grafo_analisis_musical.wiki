Welcome to the grafo_analisis_musical wiki!

For English Documentation ------>

**Atributos del grafo analítico.** Nombre del atributo: descripción
* listado: lista de los conjuntos en notación de music21
* archivo: archivo xml cargado con la segmentación definida por el analista en un pro-grama de notación como Finale, Sibelius o MuseScore.
* vertices: listado de nodos/conjunto que se encuentran en el archivo cargado.
* referencias: lista de números asignados como identidad los nodos/conjunto en orden de aparición en el archivo xml.
* aristas_base: listado de parejas de elementos consecutivos. A partir de este listado se pueden generar las matrices. Es posible añadir más aristas según el analista identifique nodos que deben estar conectados en algún sentido particular.
* matriz_incidencia: una matriz de n x m donde, n es la cantidad de vértices encontrados y m la cantidad de aristas. A través de esta matriz es posible calcular el grado de entrada o salida de cada vértice.
* matriz_adyacencia: es la matriz que muestra los nodos conectados. Se ha definido como grafo dirigido. 
* matrices_auxiliares: son las matrices que se definen como transformaciones, para generarlas se debe recorrer la matriz de adyacencia y cuando se identifica que hay cone-xión, se cuantifica la magnitud a través de alguna métrica de transformación.


** Métodos implementados en el grafo analítico y su descripción.**

**Método**: descripción
* **__init__**: otorga un valor inicial a los atributos, de tal manera que se garanti-ce la existencia de un objeto nuevo.
* **cargar_archivo:** Abre una ventana de diálogo para encontrar el archivo XML con la información definida por el analista como segmentación.
* **generar_nodo(listado, index)**: listado: conjunto en formato Music21 o como lista de elementos en números MIDI.
index: número de identidad. Este método crea un nodo/conjunto a partir de las informaciones suministradas. 
* **confirmar_inclusion(conjunto)**:	conjunto: es un listado de elementos o un acorde Music21. Con este método se realiza una búsqueda en los nodos/conjunto previamente añadidos para determinar si el conjunto que se ingre-sa ya ha sido añadido o no. **Valor de retorno**: -1 si no ha sido añadido o el número de identi-dad en caso de ya existir el conjunto en el listado de no-dos/conjunto.
* **generar_aristas_base**: recorre el listado de referencias para armar parejas de elementos consecutivos y añadirlas al atributo aristas_base.
* **generar_matriz_adyacencia**: recorre el listado aristas_base y crea una matriz de nxn, donde n es la cantidad de nodos/conjunto identificados por la herramienta. En caso de existir una conexión desde un nodo hacia otro, se gene-ra 1 como valor para la posición que corresponde a la pareja, 0 si no existe conexión.
* **generar_matriz_incidencia**: recorre el listado aristas_base creando una matriz de nxm, donde n ese el número de nodos/conjunto y m la cantidad de aristas. En este caso las casillas en la matriz tienen como valor 1 si el nodo es el destino en la relación, -1 si es el punto de partida y 0 si no existe la relación.
* **generar_grafo**: hace uso de los atributos mencionados anteriormente para crear el grafo, representado en la información que almacenan los atributos previamente descritos y con las restricciones descritas, impuestas por los métodos.
* **agregar_nodo(conjunto)**: conjunto: un listado de números MIDI que representan la reducción o segmentación propuesta por el analista. Este método se integró para construir manualmente el listado de nodos/conjunto o para agregar elementos que no pueden ser agregados a través del archivo XML.
* **agregar_arista(partida, final)**: 	partida: es la identidad del nodo de partida en la relación. 
final: es la identidad del nodo destino en la relación. Con este método se puede agregar manualmente una relación al listado aristas_base, siempre y cuando existan los nodos que con-forman la relación.
* **eliminar_arista(index)**: index: es la posición que ocupa la arista en el listado aristas_base. Sirve para eliminar una relación que se agregó automáticamente o que fue añadida erróneamente a través de la entrada manual.
* **unir_con_grafo(grafo2)**: grafo2: un objeto grafo. Este objeto toma los atributos de un grafo diferente y los integra a sus propios atributos, cambiando las referencias en el caso que sea necesario para integrar un nuevo grafo con más elementos y relaciones. 
* ** agregar_matriz_auxiliar(matriz, nombre)**:	matriz: es una matriz de nxn, donde n es la cantidad de nodos del grafo, producto del cálculo de una métrica particular que no haya sido incluida en la implementación de esta herramienta. 
nombre: denominación que otorga el usuario a la trasformación o métrica calculada.
Agrega al atributo matrices_aux una matriz auxiliar definida por el usuario.
* **consulta_por_nombre(nombre_forte)**	nombre_forte: es el nombre de referencia para tipos de conjunto sin la agrupación en una sola clase por transposición e inversión. **Valor de retorno**: Un listado de referencias que son coincidentes con el nombre proporcionado.
* **consulta_por_id(ident)**: ident: el número de identidad que se está buscando. **Valor de retorno**: el nombre Forte del conjunto que es identificado con el número proporcionado.
* **consulta_por_conjunto(conjunto)**: conjunto: listado de clases de altura. **Valor de retorno**: el número de identidad de un nodo/conjunto coincidente con el listado proporcionado.
* **buscar_relaciones_cualidad**: este método recorre la matriz de adyacencia buscando relaciones y sobre los conjuntos pertenecientes a la relación, identificando el tipo de operación que sería necesaria para la transformación: 1 para transposición, 2 para inversión y 3 para un cambio de cualidad. Adicionalmente, calcula la distancia en el espacio de conducción de voces para clases de conjunto si ocurre un cambio de cualidad o la cantidad de la transposición asociada a la transposición y la inversión. Si es un cambio de cualidad también se calcula el espectro, con el propósito de encontrar la distancia euclidiana y el ángulo entre los conjuntos que hacen parte de una relación.** Valor de retorno**: una matriz en la que se refleja un conjunto con un identificador de operación, la distancia entre dos conjuntos a través de 
* **obtener_conjuntos_nodos_adyacentes(ident)**: ident: número asignado para identificar un nodo/conjunto. **Valor de retorno**: un listado de parejas de identidad y listado de clases tónicas, adyacentes al conjunto referido en la entrada. 
exportar_grafo	Este método permite generar dos archivos CSV, uno con los nodos y otro con las aristas. Estos archivos pueden ser leídos en Excel o en Gephi, según le resulte conveniente al analista. Se puede especificar el nombre de los archivos a través de un cuadro de diálogo.
* **exportar_matriz_q**: permite exportar a un archivo CSV la matriz auxiliar de relaciones de cualidad, cuando esta ha sido añadida en la primera posición del listado de matrices auxiliares, de lo contrario se debe usar el siguiente método en esta tabla. Permite nombrar el archivo a través de un cuadro de diálogo.
* **exportar_matriz_aux(index)**: index: es la posición que ocupa en el listado de matrices auxiliares. Sirve para exportar a un archivo CSV una matriz añadida por el usuario. El nombre del archivo es asignado por el usuario a través de un cuadro de diálogo.
* **guardar_como**: permite guardar un grafo en un archivo de texto (TXT) con codificación JSON. Esto supone una ventaja para continuar un análisis o unir grafos en diferentes etapas del análisis musical e incluso, la posibilidad de estudiar un repertorio a partir de la unión de diferentes obras guardadas en archivos diferentes.
* **abrir_red**: Complementando el método anterior de esta tabla, éste permite cargar un archivo TXT con codificación JSON en el que se ha guardado un grafo previamente.
* **exportar_tendencia_q**: cuando ha sido agregada la matriz de relaciones de cualidad en la primera posición de las matrices auxiliares, esta función permite exportar el valor de las relaciones encontradas, entre las parejas que se encuentran en el listado de aristas_base. El archivo que se genera es de tipo CSV y puede ser leído en Excel, permitiendo una rápida construcción de gráficos.
* **exportar_tendencia_matriz_aux(index)**: index: es la posición que ocupa en el listado de matrices auxiliares).
Para cualquier otro tipo de métrica o transformación que sea definida por el usuario es posible exportar a un archivo CSV las cuantificaciones que éstas proporcionan respecto a cada pareja en el arreglo de aristas_base. Al igual que el método anterior, la finalidad de este archivo es construir gráficos a través de Excel o algún otro software que lo permita.
