Welcome to the Helio wiki!

Helio is a framework that allows publishing RDF data as a Linked Data service, in which data comes from different heterogeneous sources. The translation of data into RDF can be performed using different tools from the literature, or the Helio materialisation engine. Additionally, the RDF produced is injected automatically in a triple store and can be versioned. Finally, Helio offers also the necessary components to publish the RDF at resource level, dataset level, and enables a SPARQL endpoint. Nevertheless, Helio also allow users to define dynamic views of the data and associate html views, that can have embedded RDF (RDFa).

The different actions performed by Helio are divided in the following software artifacts:

* [Helio generator & Helio mappings](https://github.com/oeg-upm/Helio/wiki/Helio-Generator-&-Mappings)
* [Helio integrator](https://github.com/oeg-upm/Helio/wiki/Helio-Integrator)
* [Helio publisher](https://github.com/oeg-upm/Helio/wiki/Helio-Publisher)
* [Helio use cases and examples]()

## [Mappings](#mappings)

Mappings in Helio are built upon 3 concepts: Connectors, Datasources, and Resource Rules. The connectors

### Defining Connectors
Connectors are specified as the following example shows:
````
 "connector"  : {
         "arguments" : ["https://datos.madrid.es/egob/catalogo/200073-5-puntos-transporte-navegadores.kml"],
         "type" : "URLConnector",
  }
````
The previous connector describes how to access a file that is published online, it can be observed  that 




### Defining Datasources

### Defining Resource Rules

### Defining a mapping

### Compatibility with other languages


## [Use Cases](#use-cases)
The following section provides a ready-to-run set of use cases in which Helio was used to publish Knowledge Graphs from heterogeneous sources:

* Knowledge Graph of thee Ontology Engineering Group: this use case publishes a Knowledge Graph from the web page of the research group, google scholar, and twitter.

* Knowledge Graph of thee Photometers: this use case publishes a Knowledge Graph from a set of REST API endpoints that belong to the European project STARS4All. The endpoints publish different features of a set of photometers deployed across the world. The data of the photometers is enhanced with the DBpedia locations, allowing to perform queries that ask about photometers in countries with a population that is above a certain threshold.

* Knowledge Graph from a Blockchain: this use case publishes a Knowledge Graph from the content of an Hyperledger blockchain.