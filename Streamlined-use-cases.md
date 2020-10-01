The streamlined use cases are a set of generic uses of Helio, they aim at explaining well-known and common uses of Helio:

* [Publishing linked data from one local RDF file](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-one-local-rdf-file)
* [Publishing linked data from multiple local RDF files](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-multiple-local-rdf-files)
* [Using a triple store with a SPARQL endpoint as Helio repository](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#using-a-triple-store-with-a-sparql-endpoint-as-helio-repository)
* [Publishing linked data from an existing triple store](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-an-existing-triple-store)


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
## [Publishing linked data from an existing triple store](https://github.com/oeg-upm/helio/wiki/Streamlined-use-cases#publishing-linked-data-from-an-existing-triple-store)