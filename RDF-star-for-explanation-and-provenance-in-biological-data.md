## RDF-star for explanation and provenance in biological data

From https://github.com/w3c/rdf-ucr/issues/19

### Motivation

UniProt contains large amounts of biological data in RDF, running into billions of triples.

There is a need to refer to triples in the data, partly to provide information about why certain decisions were made and their sources.
These triples are always asserted and might have multiple explanations/attributions or none at all.
The explanations and attributions are themselves complicated resources named by an IRI.

Explanations and attributions are on asserted triples, in the vast majority of cases.

### Need for quoted triples

Currently the explanatory information is representing by creating RDF reifications and associating information with them, as in

```
<Q14739#SIP9E6E0C5B850FBF4F> up:fullName "3-beta-hydroxysterol Delta (14)-reductase" .
<#_9297DC3B72792B1A_up.fullName_D4E77F494F58CEA9> rdf:type rdf:Statement ;
  rdf:subject <Q14739#SIP9E6E0C5B850FBF4F> ;
  rdf:predicate up:fullName ;
  rdf:object "3-beta-hydroxysterol Delta (14)-reductase" ;
  up:attribution <Q14739#attribution-XX> .

<Q14739#attribution-XX> up:manual true ;
  up:evidence ECO:0000303 ;
  up:source citation:16784888 .
```

which contains evidence on why a certain protein is described with a specific name.

This syntax is inconvenient and also hard to optimize in general.
As the data is extremely large it is not feasible to maintain mappings that depend on order of visitation inside a single file to derive an temporary IRI.  
So SPARQL queries to find the attributions end up being complex, hard to write, and prone to error. 


### An example RDF graph that shows part of the use case

The above example is better represented using quoted triples, as in


```
<Q14739#SIP9E6E0C5B850FBF4F> up:fullName "3-beta-hydroxysterol Delta (14)-reductase"
  {| up:attribution [ up:manual true ;
     		      up:evidence ECO:0000303 ;
 		      up:source citation:16784888 ] |} .
```

which allows for simpler creation and easier querying.


### Desired behaviour

The information being stored is semantic, i.e., only the meaning of the IRIs and literals is important, not their precise form.

As information in UniProt is used in multiple settings, which can use different identifiers for the same entity and owl:sameAs statements to state their equality,
e.g., `http://identifiers.org/uniprot/X owl:sameAs http://purl.uniprot.org/uniprot/X`.

So a SPARQL engine that uses an entailment regime that includes owl:sameAs equality should return the same answers for

```
SELECT * WHERE { << <http://purl.uniprot.org/uniprot/X> ?p ?o >> ?p1 ?o1 }
```

and

```
SELECT * WHERE { << <http://identifiers.org/uniprot/X> ?p ?o >> ?p1 ?o1 }
```


## Analysis

This is a provenance-like use case but one that asks for transparent treatment of quoted triples.
It thus goes against the characterization of provenance as needing a semi-opaque treatment of quoted triples.