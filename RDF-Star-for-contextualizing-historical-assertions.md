## RDF-Star for contextualizing historical assertions

In the RELEVEN project (https://releven.univie.ac.at/) we are developing a data model for recording contextual information about triples, so that users of our datastore can understand who has asserted the information in the triples and what they are basing these assertions on. 

### Motivation

The motivation is to record information about historical figures even when the information we have is contradictory and cannot be definitively resolved one way or another (which, after all, frequently happens), and to be able to do this without causing naive validation errors in ontology-based software.

### Need for quoted triples

At the moment the model is based on regular RDF, and specifically on the CIDOC-CRM entity E13 Attribute Assignment. The subject and object of the original triple become the objects of relationships P140 assigned attribute to and P141 assigned respectively, and the predicate is reified as an E55 Type to become the object of relationship P177 assigned property type. We can then use the predicates P14 carried out by to indicate who is responsible for the assertion, and P17 was motivated by to indicate the evidence for the assertion (e.g. a text passage, an inscription on an object, or even another assertion).

While the current approach works fine for representing the data, there is not a good way to validate the content of the attribute assignments - that is, to make sure that the subject, reified predicate, and object conform to the specification of the ontology. The range of the predicates P140 and P141 is sent intentionally broadly (to E1 CRM Entity) and the range of P177 can likewise be any reified predicate. For the time being validation is handled in the application logic, taking care not to allow users to create assertions of invalid triples.

Quoted triples would be to allow for the validation on the base triples, and still be able to attach the information about authority and context that is currently expressed via P14 and P17 properties.


### An example RDF graph that shows part of the use case

The image below shows a pair of gender assignments of Konstantinos Doukas; according to Anna Komnene he was male (presuambly from birth) but according to Michael the Syrian, he was castrated (thus assigned to the eunuch category) sometime during the reign of the emperor Botaneiates.

![Konstantinos Doukas gender](https://user-images.githubusercontent.com/422052/238136058-006d5ef5-de88-4b04-a138-ee3d3431fc4b.png)