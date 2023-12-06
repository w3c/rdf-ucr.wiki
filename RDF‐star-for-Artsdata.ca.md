## RDF-star for Artsdata.ca

This use case comes from https://github.com/w3c/rdf-ucr/issues/25

### Motivation

Artsdata.ca wants to gather together information from multiple sources.  Each source becomes a separate named graph.

Artsdata.ca wants to build up a combined view of the (some of) the information in the sources and to associate with each triple in the combination information about the sources and genesis of the triple.  Not all the triples will be asserted in the combination.

### Description

Artsdata.ca is a Knowledge Commons ([ODI pattern](https://collaborative-data.theodi.org/patterns/project-types/knowledge-commons)) project.  Artsdata.ca aims to empower the Canadian arts sector to actively promote a more fair and equitable digital ecosystem. Visit the website for more information http://kg.artsdata.ca.

This use case seeks to represent information typically found in the cultural sector about performing arts productions, works, upcoming events, people, places and organizations. It also aims to carefully track provenance from multiple data sources (due to numerous sector wide community contributors) and organize the information, which at times may be conflicting and overlapping, into a an actionable knowledge graph that facilitates data re-use.  

### What you want to be able to do
The system should capture statements about upcoming events, works, people, places, organizations and **metadata** about each statement. Metadata includes provenance and other meta information.  Specifically, the system needs to be able to distinguish between identical statements (identical subject-predicate-object triples) in order to capture metadata for each. 

### What is the role of RDF-star quoted triples in your use case:
RDF-star has a role in recording metadata on triples and is used in conjunction with named graphs.  Artsdata.ca uses a combination of named graphs **and** RDF-star in order to manage triple metadata.

Artsdata.ca uses Named Graphs to group together triples from external data feeds. These graphs are replaced frequently and are in sync with the external data feed. In other words, the graphs are secondary storage in sync with the master data of the external source. Triples can only be added, updated and deleted in the external data source.  There can be automated transformations when ingesting the external data source, but the data always flows from the external data source to the internal data source, not the other way around. Edits are never made in the Artsdata graph, and nothing flows back out to the external source.

Further, in order to facilitate data re-use, Artsdata.ca provides several services.  Examples of services that Artsdata.ca provide include an IRI minting service, a reconciliation service and a query service (SPARQL). In Artsdata.ca, triples across graphs can have identical subject-object patterns with sometimes different or even contradictory values in the object position.  Therefore, in order to provide the said services, an internal selection of triples is made based on a common data model, data shape conformance, and several other factors.  This is similar to the Wikidata best rank approach (Wikidata triples using the predicate prefix wdt:). Select triples are **copied** into a separate graph to avoid being deleted or changed when those graphs are synced with the data source. These select triples form a collection of master data graphs that are unique to Artsdata.ca. RDF-star is used to track metadata of these triples inside the master data graphs.

In other words:
* RDF-star is used to record metadata on select triples used for minting new URIs, and deemed authoritative for answering questions posed to the knowledge graph.
* Named graphs are used to record provenance metadata on large collections of statements synced with external sources and manage their lifecycle.

### Why it is hard or impossible to do what you want to do without quoted triples:

When answering a query to Artsdata, the JSON-LD response needs to have easy-to-parse metadata about individual triples.  The client application (front-end) will want to display this metadata next to each triple (like a footnote). Metadata should be nested within the relevant objects. 

AFAIK graphs cannot be added within graphs. Otherwise I could use graphs to track metadata inside an existing graph.

It is important that this metadata be part of the triples, exported with the triples, and copied over when the triples are copied, not something that is non-standard like a named graph which requires quads.

Turtle syntax is used for many activities including importing and exporting triples.

In this use case JSON-LD-Star will need to be used with JSON-LD Framing to create the tree layout needed to meet different client needs.

###  How you want quoted triples to behave in your use case:

Example of an event with 2 locations from 4 datasets. Each dataset has provenance metadata such as source website, downloadUrl and dateCreated.  Datasets have their most recent version loaded into a separate named graph. 

```
adr:Event1  a schema:Event .

<< adr:Event1 schema:location  adr:Place1 >>  prov:wasDerivedFrom  adr:Dataset#1, adr:Dataset#2 .

<< adr:Event1 schema:location  adr:Place2 >>  prov:wasDerivedFrom  adr:Dataset#3, adr:Dataset#4 .
```

An algorithm is run to assert the best location for this event, knowing that only a single location should be chosen. The location adr:Place1 is selected and asserted in the graph because it is the more precise location (Place1 is the theatre within the arts centre building Place2). The triple was asserted by adr:AssertionAlgorithm#1. The AssertionAlgorithm#1 looks for the best place for the event using several factors including containedInPlace relations and ranking of the source dataset. 

The other location is claimed by datasets 3, 4 but is not asserted in the graph.

Here is the result:

```
adr:Event1  a schema:Event ; 
    schema:location  adr:Place1 .

<< adr:Event1 schema:location  adr:Place1 >>  prov:wasDerivedFrom  adr:Dataset#1, adr:Dataset#2 ;
      prov:wasGeneratedBy [ a prov:Activity ;
               prov:used adr:AssertionAlgorithm#1 ;
               prov:endedAtTime "2023-09-20T20:00:00-04:00"^^xsd:dateTime ] .

<< adr:Event1 schema:location  adr:Place2 >>  prov:wasDerivedFrom  adr:Dataset#3, adr:Dataset#4 .
```


### Analysis

This is another provenance use case.  It is unclear what version of transparency is desired and whether occurrences are needed.