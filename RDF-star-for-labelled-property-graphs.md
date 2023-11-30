## RDF-star for labelled property graphs

This is the general case of representing labelled property graphs, taken from https://github.com/w3c/rdf-ucr/issues/16 and https://github.com/w3c/rdf-star/issues/33

As a KG vendor, we want Stardog customers to have easy to use means to attach properties to edges in their RDF graph or load property graph data with edge properties. Here "easy" specifically means that neither the customer nor the database should have to wreck the data model (and queries) to use any of the workarounds available in plain RDF for that purpose (like the RDF reification). For example, if the customer has `:pavel :worksAt :Stardog` edge in the data and wants to add `... :since 2011` to it, neither they nor the database should have to transform it into a bunch of different triples like `[] rdf:subject :pavel ; rdfs:predicate :worksAt ...` (and then also rewrite queries so that `?s :worksAt :Stardog` still returns `:pavel`).

Also we want to enable customers to store that annotated statement in any named graph they want so we don't want to use named graphs for representing statement-level metadata.

### Definition of labelled property graphs

The first problem is determining just what a labelled property graph is.

Digesting information about neo4j's Cypher one gets the following definitions:
* A labelled property graph is a set of nodes and edges. Each node has zero or more labels, which are identifier strings; and a partial mapping from keys to values. Each edge has a start node; an end node; a relationship type, which is an identifier string; and a partial mapping from keys to values.
* An identifier string is a string (that may have to satisify certain constraints). 
* A key is a string. 
* A value is a string, an integer, a float, a boolean, or a time- or space- related value or a homogeneous list of one of these types.

### Representing labelled property graphs in RDF-star

At first glance it appears that there is a natural injection of these labelled property graphs (LPG) into RDF-star, as follows:
* An LPG identifier string is an RDF IRI.
* An LPG key is an RDF IRI.
* An atomic LPG value is an RDF literal.
* A list LPG value is an RDF list containing the list elements.
* An LPG node is an RDF blank node.
* An LPG label on a node is an RDF triple with the node as subject, the label as object, and rdf:type as predicate.
* An LPG mapping on a node is set of RDF triples with the node as subject, the keys as predicates, and the values as objects.
* An LPG edge is an RDF triple with the start node as subject, the end node as object, and the label as predicate.
* An LPG edge mapping is a set of RDF-star triples whose subject is the quoted RDF triple corresponding to the edge as subject, the keys as predicates, and the values as objects.

This appears to show that RDF-star is considerably more general than labelled property graphs, as
* RDF lists can be heterogeneous;
* in RDF-star the values of mappings can be any node, including quoted triples, not just literals; and
* in RDF-star the subjects of triples can be quoted triples, not just IRIs.

### Parts of labelled property graphs that do not fit into RDF-star

There are two differences between LPGs and RDF that affect this mapping.
1. In LPGs graphs values are dataype values, not literals.
2. In LPGs there can be multiple edges with the same start node, end node, and relationship type.

To capture the first difference would require that RDF graphs normalize literals, so that querying
```
:john :age "35"^xsd:int .
```
with 
```
:john :age "035"^xsd:int .
```
would result in a match.
In general, LPGs do not place the same emphasis on surface syntax that RDF does.


Capturing the second difference requires a fundamental change in RDF from RDF graphs being sets of triples to RDF graphs being bags of triples.  

In the LPG corresponding to
```
:a :b :c {| :d 1 |} .
:a :b :c {| :e 1 |} .
```
there is no match for
```
:a :b ?x {| :d ?y ; :e ?z |} .
```
but there is in RDF-star.

### Analysis

Labelled property graphs do not store the string version of literals, instead using an internal normalized form, so literals are treated transparently.  Labelled property graphs have no way of asserting equality between nodes, so it is unclear whether IRIs should be treated transparently or opaquely.  Labelled property graphs can have multiple edges with the same start node, end node, and relationship type so unique quoted triples cannot be used directly.
