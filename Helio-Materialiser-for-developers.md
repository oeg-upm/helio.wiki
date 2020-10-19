Helio was originally designed to be a java library to assist third-party applications that integrate data. Due to this reason, the very same functionalities described in the [Helio Materialiser for users](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users) can be done programatically. Furthermore, advanced functionalities can be achieved and plugins with new capabilities can be developed and then used by either developers or users.

##  [Helio as dependency](#mvn_dependency)

In order to use Helio as a dependency, first download the [Helio Maven dependency](https://github.com/oeg-upm/helio/releases) from the releases. Then, the downloaded jar can be imported as an external library (it will depend on the IDE been used), or alternatively, the jar can be installed as a local maven dependency and then invoked from a *pom.xml* file. To install Helio as a maven dependency run the bash file *mvn-install* that is distributed with the Helio dependency jar. Then, Helio can be imported in the *pom.xml* as the following dependency:

````
<!-- Helio materialiser -->
<dependency>
    <groupId>upm.oeg.helio</groupId>
    <artifactId>materialiser</artifactId>
    <version>X.X.X</version>
</dependency>
````
**Notice that the X.X.X must be replaced with the correct version of Helio which is the one in the name of the downloaded jar**.

### Reading mappings
Helio materialiser counts with two methods to instantiate the mappings, the first is providing the mappings as files that are parsed, whereas, the second consists of creating the mappings as Java objects (ORM).

#### Parsing mappings
Parsing the mappings from files is done with the following code fragment, which takes a directory and reads all the mapping files to instantiate a [HelioMaterialiserMapping](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/mappings/HelioMaterialiserMapping.html)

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
Notice that in this case the *AutomaticTranslator* was used, so mappings are loaded regardless their specification. Other translators are JsonTranslator (for Helio mappings), RMLTranslator (for RML mappings), and WoTTranslator (for WoT-Mappings). Check the [Java Docs of Helio](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/MaterialiserEngine.html) for more information.

#### Mappings as ORM

The [HelioMaterialiserMapping](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/mappings/HelioMaterialiserMapping.html) can be built from scratch as Java objects, the following excerpt show how to build one using the JsonHandler and the FileProvider. 

`````
// 1. Building a data source
JsonObject providerConfiguration = new JsonObject();
providerConfiguration.addProperty("file","./my-file.json");
DataProvider memoryProvider = new FileProvider();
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

Read the [Java Docs of Helio](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/MaterialiserEngine.html) for further detailed information, like creating [Link Rules](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/mappings/LinkRule.html).

### Helio Materialiser object
Once a valid *HelioMaterialiserMapping* is created correctly, a [HelioMaterialiser](https://oeg-upm.github.io/helio-framework/helio/framework/materialiser/MaterialiserEngine.html) can be instantiated to manage the generation of RDF, the following operations can be performed:

`````
HelioMaterialiser helio = new HelioMaterialiser(mapping);
helio.updateSynchronousSources(); // updates all the RDF of the synchronous data sources, injecting in the cache the generated RDF
helio.getRDF(); // provides the last updated RDF as a Jena model
helio.getResource("http://fake-subject.es/objects") // provides all the las updated triples related to the provided subject as a Jena Model
helio.query("Select * { ?s ?p ?o .}", SparqlResultsFormat.CSV); // solves any SPARQL 1.1 query, with the exception of update queries, over the last updated RDF. The query answer format can be changed with SparqlResultsFormat
helio.close(); // closes all the background processes like the asynchronous data sources, if not close, the Helio thread will be alive due to background tasks
``````

### Advanced configuration

Finally, several features of Helio can be configured by modifying the following static variables

````
HelioConfiguration.THREADS_INJECTING_DATA = 100; // Sets the number of threads injecting data in the Helio repository
HelioConfiguration.THREADS_HANDLING_DATA = 100; // Sets the number of threads handling data in the Helio repository
HelioConfiguration.THREADS_LINKING_DATA = 100; // Sets the number of threads linking data in the Helio repository
HelioConfiguration.PLUGINS_FOLDER = "./plugins"; // Sets where the plugins are located
HelioConfiguration.DEFAULT_H2_PERSISTENT_CACHE_DIRECTORY = "./helio-storage"; // Sets where the persistency of the repositories will occur
HelioConfiguration.DEFAULT_CACHE_ID = "helio-storage";  // Sets the ID of the repository
HelioConfiguration.DEFAULT_BASE_URI = "http://helio.linkeddata.es/";  // Sets the base URI used by Helio generating the RDF
HelioConfiguration.HELIO_CACHE = new RDF4JMemoryCache(); // Sets the repository used by Helio, any implementation of MaterialiserCache can be passed as argument

HelioConfiguration.readConfigurationFile(String file) // Reads from a file the configuration
HelioConfiguration.instantiateCache(JsonObject jsonObject)  // Reads from a JsonObject the configuration

````

## [Helio plugins](#plugins)
Helio is meant to provide easy mechanisms to extends its functionalities, for this end, a dynamic system to load plugins have been developed. Users can develop their own plugins, compile a jar, and reference the developed components in the mappings. Information of how develop the plugins and use them is detailed in the [plugins repository](https://github.com/oeg-upm/helio-plugins). Once the plugin is developed, it has to be compiled into a jar, and such jar allocated in a plugin folder that Helio will can read, for this end check the [Helio Advanced Configuration](https://github.com/oeg-upm/helio/wiki/Helio-Materialiser-for-Users#advanced-configuration) to use the plugins in the materialiser or publisher; otherwise check the previous section to setup Helio plugins from code. As a result, the new components present in the jar will be available to be invoked in the mappings, or in the configuration file (like a repository implementation). 



## [Helio Java Docs](#java-docs)
The [Java Docs for the Helio materialiser](https://oeg-upm.github.io/helio-framework/) are available online.