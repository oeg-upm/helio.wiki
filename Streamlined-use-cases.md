The streamlined use cases are a set of generic uses of Helio, they aim at explaining well-known and common uses of Helio:

* [Publishing linked data from one local RDF file](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-one-local-rdf-file)
* [Publishing linked data from multiple local RDF files](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-multiple-local-rdf-files)
* [Using a triple store with a SPARQL endpoint as Helio repository](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#using-a-triple-store-with-a-sparql-endpoint-as-helio-repository)
* [Publishing linked data from an existing triple store without materialising](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-an-existing-triple-store-without-materialising)
* [Materialising RDF from a set of CSV files using RML](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#materialising-rdf-from-a-set-of-csv-files-using-rml)
* [Publishing linked data from a CSV files using RML](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-a-csv-files-using-rml)

## [Publishing linked data from one local RDF file](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-one-local-rdf-file)
[Helio Publisher](https://github.com/oeg-upm/helio/wiki/Helio-Publisher) can be used to publish existing RDF stored in one file. Assuming the following directory tree:
````
helio 
│─ publisher-X.X.X.jar  # The publisher jar
└──mappings
   │─ helio-mapping.json  # The mappings to publish
   └─ data
       └──rdf-file.ttl # the RDF file with the data to be published
````
The file with the RDF data is the *rdf-file.ttl* allocated in the directory `/mappings/data/rdf-file.ttl`, notice that for this example the RDF data is in [Turtle](https://www.w3.org/TR/turtle/) however any RDF format could be used. Bear in mind that when the jar is running will take its directory as root when looking for either the mappings, or the directory file specified in the mapping. In order to publish the data with such file a user must pick the proper [Helio Components](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#helio-components) to be defined in the mapping. For this case, the suitable ones are the FileProvider (for reading the local file) and the RDFHandler (to manage the RDF data). In order to define the mapping, the first thing to do is define a suitable data source that will read the file and handle the data:

````
{
  "datasources" : [
      {
        "id" : "RDF file",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file.ttl"}
      }
  ],
}
````
Notice that the *RDFHandler* receives as input the pair "format" : "TTL", since the file is in Turtle however if the file would use another RDF serialisation the "TTL" should be replaced for another [supported format](https://jena.apache.org/documentation/io/rdf-input.html#determining-the-rdf-syntax). Then, a set of rules to translate the data must be included in the mapping. However, since the data is already RDF no further rules must be defined. As a result, the mapping must be extended as follows:

````
{
  "datasources" : [
      {
        "id" : "RDF file",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file.ttl"}
      }
  ],
  "resource_rules" : [
    { 
      "id" : "RDF file rules",
      "datasource_ids" : ["RDF file"]
    }
  ]
}
````
As it can be observed the *resource_rules* only define an empty rule set named *"RDF file rules"* that publishes the data coming from the data source *"RDF file"*. Once this mapping and the file data are allocated in the proper directory, as shown in the directory tree, the publisher can be ran. For this purpose run the following command:
````
java -jar publisher-X.X.X.jar --mappings=mappings --server.port=9000
````
As a result, Helio will publish the data in the port `9000`. In this example the flag `--mappings=` is pointing to the mappings folder, but any other folder could have been used by just providing such folder using the flag to Helio. For instance, if the mappings was stored in the folder `./test-01/` the flag when running the jar should be `--mappings=./test-01/`.

Notice that once published the data can be queried using SPARQL, the resources in the same namespace of Helio accessed, or the whole dataset can be downloaded. Bear in mind that in this example Helio runs in the `http://localhost:9000`, therefore, the RDF resources that should be published must have that domain, for instance, `http://localhost:9000/countries/spain`. Otherwise the resources will not be published.

## [Publishing linked data from multiple local RDF files](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-multiple-local-rdf-files)
[Helio Publisher](https://github.com/oeg-upm/helio/wiki/Helio-Publisher) can be used to publish existing RDF stored in multiple files. Assuming the following directory tree:
````
helio 
│─ publisher-X.X.X.jar  # The publisher jar
└──mappings
   │─ helio-mapping.json  # The mappings to publish
   └─ data
       │─ rdf-file-1.ttl # An RDF file with a piece data to be published
       │─ rdf-file-2.ttl # An RDF file with a piece data to be published
       │─ rdf-file-3.ttl # An RDF file with a piece data to be published
       │─ rdf-file-4.ttl # An RDF file with a piece data to be published
       └──rdf-file-5.ttl # An RDF file with a piece data to be published
````
There are several files that contain pieces of RDF data, namely: *rdf-file-1.ttl*, *rdf-file-2.ttl*, *rdf-file-3.ttl*, *rdf-file-4.ttl*, *rdf-file-5.ttl*. These files are  allocated in the directory `/mappings/data/`, notice that for this example the RDF data is in [Turtle](https://www.w3.org/TR/turtle/) however any RDF format could be used. Bear in mind that when the jar is running will take its directory as root when looking for either the mappings, or the directory file specified in the mapping. In order to publish all the data of these files a user must pick the proper [Helio Components](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#helio-components) to be defined in the mapping. For this case, the suitable ones are the FileProvider (for reading the local files) and the RDFHandler (to manage the RDF data of these files). In order to define the mapping, the first thing to do is define a suitable data source for each of file that will read such file and handle its data:

````
{
  "datasources" : [
      {
        "id" : "RDF file 1",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-1.ttl"}
      },{
        "id" : "RDF file 2",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-2.ttl"}
      },{
        "id" : "RDF file 3",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-3.ttl"}
      },{
        "id" : "RDF file 4",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-4.ttl"}
      },{
        "id" : "RDF file 5",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-5.ttl"}
      }
  ],
}
````
Notice that all the *RDFHandler* receive as input the pair "format" : "TTL", since all the files are written in Turtle however if one or more files would use another RDF serialisation the "TTL" should be replaced for another [supported format](https://jena.apache.org/documentation/io/rdf-input.html#determining-the-rdf-syntax). Then, a set of rules to translate the data must be included in the mapping. However, since the data is already RDF no further rules must be defined. As a result, the mapping must be extended as follows:

````
{
 "datasources" : [
      {
        "id" : "RDF file 1",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-1.ttl"}
      },{
        "id" : "RDF file 2",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-2.ttl"}
      },{
        "id" : "RDF file 3",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-3.ttl"}
      },{
        "id" : "RDF file 4",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-4.ttl"}
      },{
        "id" : "RDF file 5",
        "handler" : {"type" : "RDFHandler", "format" : "TTL"},
        "provider"  : { "type" : "FileProvider", "file" : "./mappings/data/rdf-file-5.ttl"}
      }
  ],
  "resource_rules" : [
    { 
      "id" : "RDF file rules",
      "datasource_ids" : ["RDF file 1", "RDF file 2", "RDF file 3", "RDF file 4", "RDF file 5"]
    }
  ]
}
````
As it can be observed the *resource_rules* only define an empty rule set named *"RDF file rules"* that publishes the data coming from the data sources, i.e.,  *"RDF file 1"*, "RDF file 2"*, "RDF file 3"*, "RDF file 4"*, and "RDF file 5"*. Once this mapping and the data files are allocated in the proper directory, as shown in the directory tree, the publisher can be ran. For this purpose run the following command:
````
java -jar publisher-X.X.X.jar --mappings=mappings --server.port=9000
````
As a result, Helio will publish the data in the port `9000`. In this example the flag `--mappings=` is pointing to the mappings folder, but any other folder could have been used by just providing such folder using the flag to Helio. For instance, if the mappings was stored in the folder `./test-01/` the flag when running the jar should be `--mappings=./test-01/`.

Notice that once published the data can be queried using SPARQL, the resources in the same namespace of Helio accessed, or the whole dataset can be downloaded. Bear in mind that in this example Helio runs in the `http://localhost:9000`, therefore, the RDF resources that should be published must have that domain, for instance, `http://localhost:9000/countries/spain`. Otherwise the resources will not be published.

## [Using a triple store with a SPARQL endpoint as Helio repository](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#using-a-triple-store-with-a-sparql-endpoint-as-helio-repository)

Using an external triple store as Helio repository entails that all the materialised RDF will be stored in that triple store, which fosters the efficiency in memory. Additionally, queries will be solved by the triple store directly, and thus, adopting the query answering time of the triple store. This feature becomes especially handy when the RDF generated should be stored in a triple store, easing the injection of data from a file directory to the triple store and offering updating mechanisms to have the latest version of the data. **As requirement the triple store must publish an endpoint SPARQL** that will be used by Helio to manage the generated RDF. 

Assuming the following directory tree:
````
helio 
│─ publisher-X.X.X.jar  # The publisher jar
│─ materialiser-X.X.X.jar  # The materialiser jar
│─ config
   │─ advanced-config.json # An Helio advanced configuration file
   └─ sparql-repository.ttl # An RDF4J Repository configuration file
└──mappings
   └─ helio-mapping.json  # The mappings to publish
````

The first thing to do is create an Helio [advanced configuration file](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#advanced-configuration). The following excerpt shows how this file must look like for this streamlined use case, in the previous directory tree this example depicts the file *./config/advanced-config.json*. Bear in mind that other options may appear in this file, the ones depicted are the strictly necessary for this streamlined use case.
```
{
    "repository" : {
			"type" : "RDF4JMemoryCache",
			"id" : "helio-storage", # must be the same in the sparql-repository.ttl file
			"configuration" : "./config/sparql-repository.ttl"
	}
}
```
Then, the file *./config/sparql-repository.ttl* must be created. This file is the one that allows Helio to connect to a specific SPARQL endpoint published by a triple store. The file follows the RDF4J specification for [Repositories templates](https://rdf4j.org/documentation/tools/repository-configuration/). Assuming that the triple store publishes a SPARQL endpoint for solving queries at http://localhost:7200/repositories/discovery, and another to insert triples at http://localhost:7200/repositories/discovery/statements. The following excerpt shows how the file must look like in order for Helio to use those endpoints:
````
@prefix sparql: <http://www.openrdf.org/config/repository/sparql#> .

@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
@prefix rep: <http://www.openrdf.org/config/repository#>.
@prefix sr: <http://www.openrdf.org/config/repository/sail#>.
@prefix sail: <http://www.openrdf.org/config/sail#>.
@prefix ms: <http://www.openrdf.org/config/sail/memory#>.

[] a rep:Repository ;
	rep:repositoryID "helio-storage" ; # must be the same id of the one in advanced-config.json
	rep:repositoryImpl [
		<http://www.openrdf.org/config/repository#repositoryType> "openrdf:SPARQLRepository";
		sparql:query-endpoint <http://localhost:7200/repositories/discovery>; # change this IRI for the corrent endpoint sparql for querying
		sparql:update-endpoint <http://localhost:7200/repositories/discovery/statements> ; # change this IRI for the corrent endpoint sparql for updating
	].
````
Consider that if the triple store uses a unique endpoint for querying and adding triplets the same address must be used in both properties *sparql:query-endpoint* and *sparql:update-endpoint*. The previous excerpt shows a [GraphDB](http://graphdb.ontotext.com/) endpoint that has a repository called discovery.

Then the [Helio Materialiser for users](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#helio-materialiser) and the [Helio Publisher](https://github.com/oeg-upm/helio/wiki/Helio-Publisher) are configured in the same way to use the external triple store as repository. Instead, the [Helio Materialiser for developers](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-developers) relies on a different method. 

### Configuring the Helio Materialiser (for users) and/or Helio Publisher

Once the  *./config/advanced-config.json* and *./config/sparql-repository.ttl* are ready, Helio must be ran using the configuration of those files. For this end, execute either the Helio materialiser or the publisher as follows:

````
java -jar materialiser-X.X.X.jar --mappings=./mappings/helio-mappings --config=./config/advanced-config.json
java -jar publisher-X.X.X.jar --server.port=8080 --mappings=./mappings/helio-mappings --config=./config/advanced-config.json
````

Notice that both jars count with the flag *config* that points to the *./config/advanced-config.json* file. In our example the external triple store was a GraphDB, in this case, after running Helio a set of named graphs should appear depending on the number of sources been considered in the mappings. Generally, these named graphs will belong to the name space *[http://helio.linkeddata.es/](http://localhost:7200/resource?uri=http%3A%2F%2Fhelio.linkeddata.es%2F114901269&role=context "http://helio.linkeddata.es/114901269")*.

### Configuring the Helio Materialiser (for developers)
Configuring Helio from the java code to adopt a triple store as repository is easy, just add the following line before creating an *HelioMaterialiser* object:
```
String configFile = "./config/advanced-config.json";
HelioConfiguration.readConfigurationFile(configFile);
```
The method *readConfigurationFile* will automatically read the Helio advanced configuration file and set up Helio to use the triple store.


## [Publishing linked data from an existing triple store with SPARQL without materialising](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-an-existing-triple-store-without-materialising)

In some scenarios perform a materialisation task to integrate herogeneous data sources is not necessary, and a user only wants to publish the RDF already stored in a triple store. For this end, the [Helio Publisher](https://github.com/oeg-upm/helio/wiki/Helio-Publisher) can be used.  **The only requirement is that the triple store must be supported by the [RD4J Repository template](https://rdf4j.org/documentation/tools/repository-configuration/)**.In this streamlined use case we are going to use a triple store (GraphDB) that publishes a SPARQL endpoint for querying at *http://localhost:7200/repositories/discovery* and another endpoint for adding triples at *http://localhost:7200/repositories/discovery/statements*.

Assuming the following directory tree:
````
helio 
│─ publisher-X.X.X.jar  # The publisher jar
│─ config
|  │─ advanced-config.json # An Helio advanced configuration file
|  └─ sparql-repository.ttl # An RDF4J Repository configuration file
└──mappings
   └─   # No mappings are used for publishing the data of the triple store
````

The first thing to do is configure Helio using an [advanced configuration file](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#advanced-configuration), for detailed information of how to do so read the [Using a triple store with a SPARQL endpoint as Helio repository](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#using-a-triple-store-with-a-sparql-endpoint-as-helio-repository) streamlined use case. The file *./config/advanced-config.json* must contain the following information
```
{
    "repository" : {
			"type" : "RDF4JMemoryCache",
			"id" : "helio-storage", # must be the same in the sparql-repository.ttl file
			"configuration" : "./config/sparql-repository.ttl"
	}
}
```
Then, the file *./config/sparql-repository.ttl* must follow the RDF4J specification for [Repositories templates](https://rdf4j.org/documentation/tools/repository-configuration/). For this use case this file must look like the following excerpt:
````
@prefix sparql: <http://www.openrdf.org/config/repository/sparql#> .

@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
@prefix rep: <http://www.openrdf.org/config/repository#>.
@prefix sr: <http://www.openrdf.org/config/repository/sail#>.
@prefix sail: <http://www.openrdf.org/config/sail#>.
@prefix ms: <http://www.openrdf.org/config/sail/memory#>.

[] a rep:Repository ;
	rep:repositoryID "helio-storage" ; # must be the same id of the one in advanced-config.json
	rep:repositoryImpl [
		<http://www.openrdf.org/config/repository#repositoryType> "openrdf:SPARQLRepository";
		sparql:query-endpoint <http://localhost:7200/repositories/discovery>; # change this IRI for the corrent endpoint sparql for querying
		sparql:update-endpoint <http://localhost:7200/repositories/discovery/statements> ; # change this IRI for the corrent endpoint sparql for updating
	].
````
Consider that if the triple store uses a unique endpoint for querying and adding triplets the same address must be used in both properties *sparql:query-endpoint* and *sparql:update-endpoint*. The previous excerpt shows a [GraphDB](http://graphdb.ontotext.com/) endpoint that has a repository called discovery.

Then the [Helio Publisher](https://github.com/oeg-upm/helio/wiki/Helio-Publisher) must be ran with the configuration of *./config/advanced-config.json*. For this end, the following command must be prompted:
````
java -jar publisher-X.X.X.jar --server.port=8080 --config=./config/advanced-config.json
````

Notice that the argument *mappings* was omitted since no materialisation is required. Once Helio has started it  will publish the RDF stored in the triple store, and will allow its consumption as usual, i.e., at resource, dataset, and SPARQL level. 

## [Materialising RDF from a set of CSV files using RML]()
## [Publishing linked data from a CSV files using RML]()