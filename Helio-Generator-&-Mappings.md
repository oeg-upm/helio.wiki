Helio generator is able to produce RDF from a set of heterogeneous data sources relying its own mappings. Additionally, the generator is easily extendable with plugins that allow retrieving data from new sources (like blockchains, or web APIs that produce enhanced data).


 ## Helio Mappings

Mappings in Helio are built upon 3 concepts: 

* Data Source: defines from where data is coming regardless the data format (data provider), and how data must be treated depending on the format regardless where it comes (data handler). Additionally, Data Sources can be defined as synchronous, and their RDF will be generated anytime a data request is issued, or asynchronous, and their RDF will be generated with a timer. Materialisation tools like [RMLMapper]() can be integrated as a data provider, query translation tools (like XX) can be integrated as a data provider that always provides the same data (the query that they translate is static). Check the [plugins section]() in order to create new data providers or handlers.

* Resource Rules: define how data is translated from the original format into RDF

* Linking Rules: define fuzzy rules to link the resources within the RDF data generated 

### Defining a Data Source
Helio expects a Data Source to be submitted as a JSON document. Let's use the following Data Source example to illustrate how to define a Data Source:
`````
{
    "datasources": [
        {
            "id": "EPW Values datasource",
            "handler": { "type": "JsonHandler", "iterator" : "$.epw[*]" },
            "provider": { "type": "FileProvider", "file" : "./data/ESP_CE_Ceuta.603200_TMYx.json" }
        }
    ]
}
`````
As it can be observed, the key **datasources** encodes an array of Data Sources, for the sake of this example only one was defined. The mandatory keys for a Data Source are **id** which uniquely identifies this Data Source, **handler** that defines the type of data handler to be used and its inputs, and **provider** that defines the type of the data provider and its inputs. The list of Data Providers and Data Handlers available along with the expected inputs are explained in the Tables below. Consider that in the tables some values are between brackets **[ ]**, in this cases the user must replace the whole expression (brackets included) for a valid input. For instance, the specification of the Json Handler **{ "type" : "JsonHandler", "iterator" : "[A valid Json Path]"}** has the expression **[A valid Json Path]**, to instantiate the specification a user should replace  **[A valid Json Path]** for a valid Json Path; for instance, **{ "type" : "JsonHandler", "iterator" : "$.epw[*]"}**.


| DataHandler |               Description               |                         Specification                         |
|:-----------:|:---------------------------------------:|:-------------------------------------------------------------:|
| JsonHandler | Allows interacting  with Json documents | { "type" : "JsonHandler", "iterator" : "[A valid Json Path]"} |

| DataProvider |               Description               |                         Specification                         |
|:------------:|:---------------------------------------:|:-------------------------------------------------------------:|
| FileProvider | Retrieves data from a local file        | { "type" : "FileProvider", "file" : "[A valid file path]"}    |



### Defining Resource Rules

### Defining a mapping

### Compatibility with other languages