Helio materialiser is able to produce RDF from a set of heterogeneous data sources relying its own mappings. Additionally, the materialiser is easily extendable with plugins that allow retrieving data from new sources (like blockchains, or web APIs that produce enhanced data).

Helio can be used as a compiled JAR, or installed as a maven dependency in order to use Helio internally in a third-party software.
 
 ## Getting started with Helio
 
Download the latest [Helio Materialiser distribution Jar](https://github.com/oeg-upm/Helio/tree/master/distributions/materialiser), afterwards run the helio command:
````
java -jar materialiser-X.X.X.jar --mappings=./mapps
````
The previous command executes Helio using the mappings under the folder *./mapps*, notice that *-X.X.X* must be replaced by the current version of the jar. The arguments that can be used are the following:

* **--mappings=** (mandatory): specifies the directory where the mappings file are located (bear in mind that Helio will put together all the mappings files creating a single one in memory)
* **--cache** (optional): specifies the type of cache that Helio will use. By default Helio will create a RDF4J repository nevertheless other can be used, check the [RDF4J documentation](https://rdf4j.org/documentation/programming/repository/) for more information. Currently, Helio supports the HTTPRepository, SPARQLRepository, ElasticsearchStore, and VirtuosoRepository. In order to use an alternative cache that the default one, [pick one of the cache configuration files](https://github.com/oeg-upm/Helio/blob/master/repository-configurations/), fill the necessary information and specify the directory of this file as input. For instance, for using the SPARQLRepository the file [parql-repository.json](https://github.com/oeg-upm/Helio/blob/master/repository-configurations/sparql-repository.json) must be filled, and then, provided to Helio as *--cache=./parql-repository.json*.
* **--write=** (optional): specifies a file in which the generated RDF will be written. This option can be used with the *--cache* flag.
* **--plugins** (optional): specifies a folder in which Helio plugins are located, so they can be used by Helio.
* **--close** (optional): specifies to Helio to shutdown the process after the data is generated, shutting down the asynchronous Data Sources.
* **--h** prints this information

The result of the previous command either creates a dump file (using the *--write*) or injects the generated RDF data into the selected cache (using the *--cache*). Notice that the Helio command does not finish after is executed, the reason are the asynchronous Data Sources that will be updated when required, and therefore, keep the process live. In order to specify Helio to shutdown after the generation of RDF the argument *--close* must be used.

#### Compatibility with other languages
Helio counts with different Mappings parsers, and extensions mechanisms to include new mappings. Currently, Helio supports its own mappings explained below and also [RML](https://rml.io/specs/rml/) and [Wot-Mappings](http://iot.linkeddata.es/def/wot-mappings/index-en.html). As a result, any of those mappings can be provided to Helio.

 ## Helio Mappings

Mappings in Helio are built upon 3 concepts: 

* Data Source: defines from where data is coming regardless the data format (data provider), and how data must be treated depending on the format regardless where it comes (data handler). Additionally, Data Sources can be defined as synchronous, and their RDF will be generated anytime a data request is issued, or asynchronous, and their RDF will be generated with a timer. Materialisation tools like [RMLMapper]() can be integrated as a data provider, query translation tools (like XX) can be integrated as a data provider that always provides the same data (the query that they translate is static). Check the [plugins section]() in order to create new data providers or handlers.

* Resource Rules: define how data is translated from the original format into RDF

* Linking Rules: define fuzzy rules to link the resources within the RDF data generated 

Each of these concepts can be defined in the same Json document encoding the mapping, or each can be defined in different files and Helio will read the different files and put them together.

### Defining a Data Source
Helio expects a Data Source to be submitted as a JSON document. Let's use the following Data Source example to illustrate how to define a Data Source:
`````
{
    "datasources": [
        {
            "id": "EPW Values datasource",
            "refresh" : 60000,
            "handler": { "type": "JsonHandler", "iterator" : "$.epw[*]" },
            "provider": { "type": "FileProvider", "file" : "./data/ESP_CE_Ceuta.603200_TMYx.json" }
        }
    ]
}
`````
As it can be observed, the key **datasources** encodes an array of Data Sources, for the sake of this example only one was defined. The mandatory keys for a Data Source are:

* **id** uniquely identifies this Data Source
* **refresh** (optional) if this key is specified, configures the Data Source as asynchronous and its data will be translated each milliseconds specified (in the example above each 60000 milliseconds). If this key is not present, the Data Source is configured as synchronous and will generate the RDF anytime a synchronous data update is required.
* **handler** that defines the type of data handler to be used and its inputs
* **provider** that defines the type of the data provider and its inputs. 

The list of Data Providers and Data Handlers available along with the expected inputs are explained in the Tables below. Consider that in the tables some values are between brackets *[ ]*, in this cases the user must replace the whole expression (brackets included) for a valid input. For instance, the specification of the Json Handler *{ "type" : "JsonHandler", "iterator" : "[A valid Json Path]"}* has the expression *[A valid Json Path]*, to instantiate the specification a user should replace  *[A valid Json Path]* for a valid Json Path; for instance, *{ "type" : "JsonHandler", "iterator" : "$.epw[\*]"}*.


| DataHandler |               Description               |                         Specification                         |
|:-----------:|:---------------------------------------:|:-------------------------------------------------------------:|
| JsonHandler | Allows interacting with Json documents using Json Paths| { "type" : "JsonHandler", "iterator" : "[A valid Json Path]"} |
| CsvHandler  | Allows interacting with CSV documents. Columns can be accessed using their name or their position | { "type" : "CsvHandler", "separator" : "[A valid column separator]", "delimitator" : "[(Optional) a valid text separator]", "has_headers" : "[(Optional) by default is true, it must be set to false if CSV does not have the column names in the first row]"} |
| XmlHandler  | Allows interacting with Xml documents using XPaths | { "type" : "XmlHandler", "iterator" : "[A valid XPath]"} |
| RegexHandler | Allows interacting with unstructured documents using regular expressions| { "type" : "RegexHandler", "iterator" : "[A valid regex]"} |
| HtmlHandler | Allows interacting with Html documents using the expressions supported by [JSoup expression](https://jsoup.org/) | { "type" : "HtmlHandler", "iterator" : "[A valid [JSoup expression](https://jsoup.org/)]"} |
| RDFHandler  | Allows interacting with RDF documents | { "type" : "RDFHandler", "iterator" : "[A valid mime type, [check RDF available ones](https://www.iana.org/assignments/media-types/media-types.xhtml) ]"} |


| DataProvider |               Description               |                         Specification                         |
|:------------:|:---------------------------------------:|:-------------------------------------------------------------:|
| FileProvider | Retrieves data from a local file        | { "type" : "FileProvider", "file" : "[A valid file path]"}    |
| URLProvider  | Retrieves data from a URL using http, https, ftp, or the file protocol | { "type" : "URLProvider", "url" : "[A valid url]"} |
| HttpProvider | Retrieves data through the HTTP protocol using GET or POST | { "type" : "HttpProvider", "url" : "[A valid url]", "method":"[GET or POST]","headers" : [(Optional) A valid Json with http headers]} |
| InMemoryProvider  | It can only be used when Helio is a code dependency. Allows passing a stream of data as input. | It must be initialised using the constructor *new InMemoryProvider(PipedInputStream pipedData)* |

**NOTICE THAT more components for Helio are available as [plugins]()**

### Defining Resource Rules
Helio expects a Resource Rule to be submitted as a JSON document. Let's use the following Resource Rule example to illustrate how to define a Resource Rule:

````
{
  "resource_rules": [
    {
      "id": "DryBulbTemperature",
      "datasource_ids": [
        "EPW Values datasource"
      ],
      "subject": "https://bimerr.iot.linkeddata.es/def/weather#DryBulbTemperature",
      "properties": [
        {
          "predicate": "http://www.w3.org/1999/02/22-rdf-syntax-ns#type",
          "object": "http://w3id.org/saref#Measurement",
          "is_literal": "False",
        },{
          "predicate": "https://saref.etsi.org/core/relatesToMeasurement",
          "object": "{$.value}",
          "is_literal": "True",
          "datatype" : "http://www.w3.org/2001/XMLSchema#nonNegativeInteger" 
        },{
          "predicate": "http://www.w3.org/2000/01/rdf-schema#label",
          "object": "Measured at {$.city}, {$.Year}-{$.Month}-{$.Day} at {$.Hour}",
          "is_literal": "True",
          "lang" : "en"
        }
      ]
    }
  ]
}
````
As it can be observed, the key **resource_rules** encodes an array of Resource Rules, for the sake of this example only one was defined. The mandatory keys for a Resource Rule are:
* **id** which uniquely identifies this Resource Rule
* **datasource_ids** defines an array that contains the *ids* of the Data Sources from where data will be took for been translated into RDF
* **subject** is a evaluable expression, in which the reference to data is encoded between *{* and *}* and functions are expressed between *[* and *]*
* **predicate** is an array of translation rules.

The translation rules are Json documents that specify a predicate and object that is related to the previous specified subject. The mandatory keys for the translation rules are:
* **predicate** and **object** are evaluable expressions, in which the reference to data is encoded between *{* and *}* and functions are expressed between *[* and *]*
* **is_literal** is a boolean that specifies whether the triple conformed by the predicate and the object refers to a data type (literal) or an object type (relationship to another URI).
* Optionally, **datatype** allows to define the datatype of a literal and **lang** allows to define the language in which the literal is expressed.
 
**NOTE:** prefixes are not allowed in the mappings

Notice that the **subject**, **predicate**, and **object** are evaluable expressions. This kind of expressions can be constant, like *https://bimerr.iot.linkeddata.es/def/weather#DryBulbTemperature*; contain any number of data references, like *https://bimerr.iot.linkeddata.es/weather/{$.city}/{$.Year}-{$.Month}-{$.Day}-{$.Hour}*; or contain functions, like *https://bimerr.iot.linkeddata.es/weather/[lower({$.city})]/[trim({$.Year})]-[trim({$.Month})]-[hash(concat({$.Day},{$.Hour}))]*. The list of available functions and their input is [specified here](http://www.h2database.com/html/functions.html), consider that functions are independent from lower or upper case, and thus, the functions *CONCAT* and *concat* will work.

### Defining Linking Rules

*TDB*

##  Helio as dependency

Besides the compiled version of Helio, it can be also used as code dependency. For this end, the Helio materialiser library must be installed as a local maven dependency following these steps:
* Download the mvn folder from the [Helio Materialiser distribution](https://github.com/oeg-upm/Helio/tree/master/distributions/materialiser)
* Run the script *mvn-install* as follows:
`````
bash mvn-install.sh
`````
* Add the following dependencies in the pom of the project, replace the X.X.X with the correct Helio versions.
````
<!-- Helio framework -->
<dependency>
    <groupId>upm.oeg.helio</groupId>
    <artifactId>framework</artifactId>
    <version>X.X.X</version>
</dependency>
<!-- Helio materialiser -->
<dependency>
    <groupId>upm.oeg.helio</groupId>
    <artifactId>materialiser</artifactId>
    <version>X.X.X</version>
</dependency>
````

### Reading mappings


#### Parsing mappings
#### Mappings as ORM

### Helio object
describe the API
### Advanced configurations
cache, threads, etc.

## Helio plugins
