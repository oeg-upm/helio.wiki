##  [Helio as dependency](#mvn_dependency)

Besides the compiled version of Helio, it can be also used as code dependency. For this end, the Helio materialiser library must be installed as a local maven dependency following these steps:
* Download the mvn folder from the [Helio Materialiser distribution](https://github.com/oeg-upm/Helio/tree/master/distributions/materialiser)
* Run the script *mvn-install* as follows:
`````
bash mvn-install.sh
`````
* Add the following dependencies in the pom of the project, replace the X.X.X with the correct Helio materialiser version.
````
<!-- Helio materialiser -->
<dependency>
    <groupId>upm.oeg.helio</groupId>
    <artifactId>materialiser</artifactId>
    <version>X.X.X</version>
</dependency>
````
The [Java Docs for the Helio materialiser](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/MaterialiserEngine.html) are available online.

### Reading mappings
Helio materialiser counts with two methods to instantiate the mappings, the first is providing the mappings as files that are parsed, the second consists of creating the mappings as Java objects (ORM).

#### Parsing mappings
Parsing the mappings from files is done with the following code fragment, which takes a directory and reads all the mapping files to instantiate a *HelioMaterialiserMapping*

`````
HelioMaterialiserMapping mappings = new HelioMaterialiserMapping();
MappingTranslator translator = new AutomaticTranslator();
		
File mappingFolder = new File("./mappings");
File[] files = mappingFolder.listFiles();
for(int index=0; index <files.length; index++) {
    File file = files[index];
    String mappingStr = readFile(file.getAbsolutePath());
    try {
        if(translator.isCompatible(mappingStr)) {	
            HelioMaterialiserMapping mappingAux = translator.translate(mappingStr);
            mapping.merge(mappingAux);
        }else {
            System.out.println("check the file: "+file);
        }
    }catch(Exception e) {
        System.out.println("check the file: "+file);
    }
}
`````
Notice that in this case the *AutomaticTranslator* was used, so mappings are loaded regardless their specification. Other translators are  JsonTranslator (for Helio mappings), RMLTranslator (for RML mappings), and WoTTranslator (for WoT-Mappings). 

#### Mappings as ORM

The *HelioMaterialiserMapping* can be built from scratch as Java objects, the following excerpt show how to build one using the JsonHandler and the FileProvider. 

`````
// 1. Building a data source
JsonObject providerConfiguration = new JsonObject();
providerConfiguration.addProperty("file","./my-file.json");
DataProvider memoryProvider = new FileProvider(object1);
memoryProvider.configure(providerConfiguration);

JsonObject handlerConfiguration = new JsonObject();
handlerConfiguration.addProperty("iterator", "$.book[*]");
DataHandler jsonHandler = new JsonHandler();
jsonHandler.configure(handlerConfiguration);
// new DataSource( String datasourceId, DataHandler handler, DataProvider provider, Integer refresh)
DataSource ds = new DataSource("test1", jsonHandler, memoryProvider, null); // null refresh means this is a synchronous data source

// 2. Build a rule set
Rule rule = new Rule();
rule.setPredicate(new EvaluableExpression("http://xmlns.com/foaf/0.1/name"));
rule.setObject(new EvaluableExpression("{$.title}") );
rule.setIsLiteral(true);

RuleSet rs = new RuleSet();
rs.getProperties().add(rule);
rs.setSubjectTemplate(new EvaluableExpression("http://fake-subject.es/objects"));
Set<String> datasourcesId = new HashSet<>();
datasourcesId.add("test1"); // put here the IDs of the datasources
rs.setDatasourcesId(datasourcesId);
rs.setResourceRuleId("rule set test");

// 3. Build the mappings
HelioMaterialiserMapping mappings = new HelioMaterialiserMapping();
mappings.getRuleSets().add(rs);
mappings.getDatasources().add(ds);
`````
Read the [Java Docs of the Mappings](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/mappings/package-summary.html) for further detailed information.

### Helio Materialiser object
Once a valid *HelioMaterialiserMapping* is created correctly, a *HelioMaterialiser* can be created to manage the generation of RDF, the following operations can be performed (check the [Java Docs for further information](https://oeg-upm.github.io/helio-framework/)):

`````
HelioMaterialiser helio = new HelioMaterialiser(mapping);
helio.updateSynchronousSources(); // updates all the RDF of the synchronous data sources, injecting in the cache the generated RDF
helio.getRDF(RDFFormat.TURTLE); // provides the last updated RDF, using the RDFFormat the output serialisation can be changed
helio.getResource("http://fake-subject.es/objects", RDFFormat.TURTLE) // provides all the las updated triples related to the provided subject
helio.query("Select * { ?s ?p ?o .}", SparqlResultsFormat.CSV); // solves the provided query over the last updated RDF, the query answer format can be changed with SparqlResultsFormat
helio.queryStream("Select * { ?s ?p ?o .}", SparqlResultsFormat.CSV); // the same as above but outputs a stream with the query answer
helio.close(); // closes all the background processes like the asynchronous data sources, if not close, the Helio thread will be alive due to background tasks
``````

### Advanced configurations

Finally, several features of Helio can be configured by modifying the following static variables

| Configuration 	| Description 	| Code 	|
|-	|-	|-	|
| Change the Helio cache 	| Helio uses a native store to keep the RDF generated, nevertheless, other data stores can be used (like GraphDB or Virtuoso among others) 	| ``````// Any RDF4J repository can be provided, https://rdf4j.org/documentation/programming/repository/<br>Repository repo = new SPARQLRepository("http://localhost:7200/repositories/discovery/statements");<br>HelioMaterialiser.HELIO_CACHE.changeRepository(repo);``````	|
| Change the Plugins folder 	| By default Helio looks for plugins in the directory *./plugins*, but this can be modified | `````HelioMaterialiser.PLUGINS_FOLDER = "./new-plugins-forlder"`````	|

## [Helio plugins](#plugins)
Helio is meant to provide easy mechanisms to extends its functionalities, for this end, a dynamic system to load plugins have been developed. Users can develop their own plugins, compile a jar, and reference the developed components in the mappings. Information of how develop the plugins and use them is detailed in the [plugins repository](https://github.com/oeg-upm/helio-plugins)
