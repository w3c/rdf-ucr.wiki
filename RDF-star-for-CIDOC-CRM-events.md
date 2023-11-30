## RDF-star for CIDOC-CRM events

This use case partly comes from https://github.com/w3c/rdf-ucr/issues/12#issuecomment-1563856312 via https://github.com/w3c/rdf-ucr/issues/14

It is similar to https://github.com/w3c/rdf-ucr/wiki/RDF-star-for-contextualizing-historical-assertions

### Motivation

It is useful to be able to connect events with the state of affairs that they create.

### Need for quoted triples

A quoted triple can be used to represent the event, and then connected to other information about the event.


### An example RDF graph that shows part of the use case

#### Naive representation

Here is a naive representation of two events represented using quoted triples.  Events that are current use asserted triples, events that are no longer current use unasserted triples.

```
@prefix ex: <http://example.org/tla/ontologies/2023/3/gender-assignment/> .
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://example.org/tla/ontologies/2023/3/gender-assignment> .

<ex:Gender_Eunuch> rdf:type <crm:E55_Type> ;
                   rdfs:label "Eunuch" .

<ex:Gender_Male> rdf:type crm:E55_Type ;
                 rdfs:label "Male" .

<ex:Ioannes_68> rdf:type crm:E21_Person ;
                rdfs:label "John the Orphanotrophos" .

<ex:Paphlagonian_family> rdf:type crm:E74_Group ;
                         rdfs:label "Family of John, Michael, & brothers" .

<< ex:Ioannes_68 rdf:type ex:Gender_Male >> rdf:type crm:E17_Type_Assignment ;
                             crm:P14_carried_out_by <ex:Paphlagonian_family> ;
                             crm:P183_ends_before_the_start_of << ex:Ioannes_68 rdf:type ex:Gender_Eunuch >> ;
                             rdfs:label "Birth gender assignment" .
                             
ex:Ioannes_68 rdf:type ex:Gender_Eunuch {| rdf:type crm:E17_Type_Assignment ;
                                  crm:P14_carried_out_by <ex:Paphlagonian_family> ;
                                  rdfs:label "Castration gender assignment" |} .
```

#### Better representation

The naive representation has problems when two events cause the same triple.   Consider adding 
```
<< ex:Ioannes_68 rdf:type ex:Gender_Male >> rdf:type crm:E17_Type_Assignment ;
                             crm:P14_carried_out_by <ex:emperor> ;
                             crm:P182_inverse_starts_after_or_with_the_end_of << ex:Ioannes_68 rdf:type ex:Gender_Eunuch >> ;
                             rdfs:label "Gender assignment by decree" .
```
The properties on `<< ex:Ioannes_68 rdf:type ex:Gender_Male >>` cannot be correctly separated.

To fix this problem requires creating events that are separate from the triple that they create, so the representation becomes:


```
@prefix ex: <http://example.org/tla/ontologies/2023/3/gender-assignment/> .
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://example.org/tla/ontologies/2023/3/gender-assignment> .

<ex:Gender_Eunuch> rdf:type <crm:E55_Type> ;
                   rdfs:label "Eunuch" .

<ex:Gender_Male> rdf:type crm:E55_Type ;
                 rdfs:label "Male" .

<ex:Ioannes_68> rdf:type crm:E21_Person ;
                rdfs:label "John the Orphanotrophos" .

<ex:Paphlagonian_family> rdf:type crm:E74_Group ;
                         rdfs:label "Family of John, Michael, & brothers" .

[] rdf:type crm:E17_Type_Assignment ;
   crms:effect << ex:Ioannes_68 rdf:type ex:Gender_Male >> 
   crm:P14_carried_out_by <ex:Paphlagonian_family> ;
   crm:P183_ends_before_the_start_of << ex:Ioannes_68 rdf:type ex:Gender_Eunuch >> ;
   rdfs:label "Birth gender assignment" .
                             
ex:Ioannes_68 rdf:type ex:Gender_Eunuch 

[] rdf:type crm:E17_Type_Assignment ;
   crms:effect << ex:Ioannes_68 rdf:type ex:Gender_Eunuch >> ;
   crm:P14_carried_out_by <ex:Paphlagonian_family> ;
   rdfs:label "Castration gender assignment" |} .

```

### Desired behaviour

Events are semantic, i.e., they affect not identifiers of entities but the actual entities themselves. So quoted triples should be transparent and will entail the triple with a changed identifier for the same entity. So the better representation graph plus 
```
ex:Ioannes_68 owl:sameAs ex:Ioannes .
```
entails
```
[] crms:effect << ex:Ioannes rdf:type ex:Gender_Male >> 
```


### Representing the use case without quoted triples

```
@prefix ex: <http://example.org/tla/ontologies/2023/3/gender-assignment/> .
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://example.org/tla/ontologies/2023/3/gender-assignment> .

<ex:Gender_Eunuch> rdf:type <crm:E55_Type> ;
                   rdfs:label "Eunuch" .

<ex:Gender_Male> rdf:type crm:E55_Type ;
                 rdfs:label "Male" .

<ex:Ioannes_68> rdf:type crm:E21_Person ;
                rdfs:label "John the Orphanotrophos" .

<ex:Paphlagonian_family> rdf:type crm:E74_Group ;
                         rdfs:label "Family of John, Michael, & brothers" .


<ex:Ioannes_68_gender_birth> rdf:type crm:E17_Type_Assignment ;
                             crm:P14_carried_out_by <ex:Paphlagonian_family> ;
                             crm:P183_ends_before_the_start_of <ex:Ioannes_68_gender_castration> ;
                             crm:P41_classified <ex:Ioannes_68> ;
                             crm:P42_assigned <ex:Gender_Male> ;
                             rdfs:label "Birth gender assignment" .

ex:Ioannes_68 rdf:type ex:Gender_Eunuch .
<ex:Ioannes_68_gender_castration> rdf:type crm:E17_Type_Assignment ;
                                  crm:P14_carried_out_by <ex:Paphlagonian_family> ;
                                  crm:P41_classified <ex:Ioannes_68> ;
                                  crm:P42_assigned <ex:Gender_Eunuch> ;
                                  rdfs:label "Castration gender assignment" .
```

Here there is no RDF connection between the events and any gender assignment for Ioannes.   Any connection has to be made outside of RDF.

### Analysis

This is an obvious use for quoted triples where the quoted triple is interpreted semantically, so replacing nodes in quoted triples that have the same denotation results in valid entailments.  There is also the problem of how to handle repeats, i.e., triples that result from two different events.   In the naive representation above the information from the two events would be attached to the same quoted triple resulting in unwarranted entailments and query results, so the triple cannot directly be the event.  Instead there has to be a separate event that is linked to the triple.