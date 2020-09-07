Helio publisher enables a Linked Data service providing a Web layer for interacting with the Helio integrator API. In other words, the publisher provides a REST API, and a set of HTML views, for reading the RDF of a resource, the whole RDF produced underneath, and enables a SPARQL endpoint. Additionally, although Helio already provides the HTML views, a user can manage the existing views and define new views. The views created by the user can have RDF embedded, and thus, publish RDFa documents.

# [Publishing RDF](#publishing-rdf)

Download the latest [Helio Publisher](https://github.com/oeg-upm/helio/releases), the jar supports any of the following arguments:

* **--server.port=** (mandatory): specifies in which port Helio will run the service.
* **--mappings=** (mandatory): specifies the directory where the mapping files are located. The mapping files must be express in any supported format, additionally, different supported formats can be used at the same time to feed Helio. Currently, three mapping languages are supported the Helio mapping, [RML](https://rml.io/specs/rml/), or [Wot-Mappings](http://iot.linkeddata.es/def/wot-mappings/index-en.html).
* **--config=** (optional): specifies a file in which advanced configuration parameters can be found.

Notice that the arguments *mappings* and *config* are explained in detailed in the Helio for users section [Helio Materialiser](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#materialiser_qstart). 

In order to run the Helio publisher, the following command can be ran:
````
java -jar publisher-X.X.X.jar --server.port=8080 --mappings=./helio-mappings
````
The previous command will start a web service on the port 8080, that will publish as Linked Data the data integrated from the data sources specified in the mapping allocated in the *helio-mappings* directory. **Notice that the X.X.X must be replaced with the correct version of Helio which is the one in the name of the downloaded jar.**

**Compatibility with other languages:** Helio counts with different Mappings parsers, and extensions mechanisms to include new mappings. Currently, Helio supports its [own mappings](), [RML](https://rml.io/specs/rml/), and [Wot-Mappings](http://iot.linkeddata.es/def/wot-mappings/index-en.html). As a result, any of those mappings can be provided to Helio.


# Custom pages

# Publishing distributed data (coming soon)