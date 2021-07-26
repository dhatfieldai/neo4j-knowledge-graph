# Graph Knowledge System

An advanced Python-based platform for building, querying, and exposing custom research knowledge graphs using Neo4j and Cypher. This project enables the integration of registry data from relational databases into a flexible graph database, supporting custom ontologies and complex relationship queries for research data ecosystems.

## Key Features
- **Neo4j Native**: All data is modeled and queried using Neo4j, leveraging Cypher for advanced graph traversals and analytics.
- **Custom Ontology Support**: Define and manage your own research data ontologies and relationship types.
- **Flexible Data Import**: Import registry objects and relationships from MySQL and map them into a graph structure.
- **Graph API**: Expose graph queries and relationship navigation via a Flask-based web API.
- **Cypher-Powered Queries**: Use Cypher and APOC procedures for subgraph extraction, nested collections, and grant/funding network analysis.
- **Extensible Architecture**: Easily adapt to new data sources, ontologies, or graph analytics needs.

## Project Structure
- `DataNode.py`: Core node/relationship abstraction for ontology-driven graphs.
- `GraphLoader.py`: Handles Neo4j connectivity and Cypher-based data loading.
- `RegistryImporter.py`: Imports and transforms MySQL registry data into the graph.
- `RelationshipProvider.py`: Implements Cypher queries for subgraphs, nested collections, and funding networks.
- `webservice.py`: Flask API exposing graph and ontology queries.
- `loadGraph.py`: Example script for batch or single-object graph loading.
- `utils/Database.py`: MySQL connection utility.
- `myconfig.sample`: Sample config for MySQL and Neo4j credentials.
- `tests/test_queries.py`: Unit tests for graph and API logic.

## Requirements
- Python 3.6+
- Neo4j 4.x (with APOC plugin recommended)
- MySQL (for source registry data)

### Python Dependencies
See `requirements.txt`:
- neo4j==4.2
- PyMySQL==0.9.3
- Flask==1.0.2

Install dependencies:
```bash
pip install -r requirements.txt
```

## Configuration
Copy `myconfig.sample` to `myconfig.py` and update your MySQL and Neo4j connection details.

## Usage
### Import Data to Graph
Run the loader to import a data source:
```bash
python loadGraph.py
```

### Start the Graph API
Launch the Flask web service:
```bash
python webservice.py
```

### Example Cypher Queries (used internally)
- Subgraph extraction:
	```cypher
	MATCH(p:Identifier {identifier_value: $identifier_value, identifier_type: $identifier_type})
	CALL apoc.path.subgraphAll(p, {relationshipFilter: $path_def, minLevel: 1, maxLevel: 5})
	YIELD path RETURN path
	```
- Nested collections:
	```cypher
	MATCH(p:Identifier {identifier_value: $identifier_value, identifier_type: $identifier_type})
	CALL apoc.path.expandConfig(p, {relationshipFilter: $path_def, minLevel: 1, maxLevel: 10})
	YIELD path RETURN path
	```

## API Endpoints
- `/` — Daemon info
- `/get_nested_collections` — Query nested collections by identifier
- `/get_collection_tree` — Query collection tree by identifier

## Customization & Ontology
You can extend the ontology and relationship types in `RelationshipProvider.py` and `DataNode.py` to fit your research domain. Cypher queries can be adapted for new analytics or graph traversals.

## Testing
Run unit tests:
```bash
python -m unittest discover tests
```
