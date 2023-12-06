## Detailed Provenance in Cooperative Union Cataloguing

This use case comes from part of https://github.com/w3c/rdf-ucr/issues/23

This is a set of use cases based on needs for descriptive metadata in the [cooperative union catalogue](https://libris.kb.se/katalogisering/) that the National Library of Sweden is the steward of, comprising roughly 15 M records of descriptions of bibliographic resources (books (both fiction and non-fiction), music, posters, maps, archival collections, newspapers, academic journals, teaching materials and some [ephemera](https://en.wikipedia.org/wiki/Ephemera)), with about 50 M library holdings thereof and 40 K authority data (mainly agents and subject headings).

Our use cases are comprised of effective descriptions for contextual comprehension to aid in knowledge organization and discovery of bibliographic resources, including direct or mediated access, aiding in bibliographic research, and to provide a basis for coordinated services among the knowledge institutions and beyond. This includes providing organized, structured descriptive data to aid machine learning processing upon digitized materials, and to be combined with results of such processing. For this, the combination of metadata from a wide range of sources, and the maintenance of convergent practices for shared resource description, are important.

There a history of metadata practices in the library sector ranging from:
* the [MARC](https://www.loc.gov/marc/) standards,
* via [Dublin Core](https://www.dublincore.org/) metadata practices from the dawn of RDF and onwards,
* establishing and effectively using linked data among libraries,
* up to and including current practices for detailed statement provenance as practised by e.g. [Wikidata](https://www.wikidata.org/wiki/Help:Statements).

Our catalogue records are named graphs describing (with triples):
- the record itself, as an administrative unit of metadata,
- a main resource,
- optionally, its constituent parts or events (as blank nodes).

We currently use named graphs to provide isolation of different data sources and versions thereof. But many of our use cases would be much aided by tracking details down to the triple level. RDF-star looks promising here, provided that semantics and data ergonomics can aid our striving for convergent practices across related domains.

Here follows a number of simplified examples illustrating the sometimes overlapping scenarios we have or are expecting to encounter.

----

### Combining data from different sources, tracking provenance per fact

#### Assigning sources and selecting truths

To assert that a person has a certain death date, and to annotate a reference to source. This is crucial for publishing their copyrighted material after a legally defined period of time. We also need to ensure that it is clear whom we've chosen to believe is the source of both of these statements (the death date and the claim of source of the death date).

```turtle
<p1> a :Person ;
   :deathDate "1901" {| :source <wikidata/p1> |} .
<< <p1> :deathDate "1902" >> :source <book/x> .
```

#### Wikidata example

We're looking at Wikidata as a source of at least *suggested* data. As Wikidata came about before RDF-star was under way, it's current RDF representation is apparently a specialization of RDF reification. This can be mapped to RDF-star though:
```turtle
<http://www.wikidata.org/entity/Q102071> a sdo:Person ;
  rdfs:label "Tove Jansson"@fi ;
  sdo:deathDate "+2001-06-27T00:00:00Z"^^xsd:dateTime {| :reference
        [ :importedFromWikimediaProject_P143 <http://www.wikidata.org/entity/Q328> ] ,
        [ :statedIn_P248 <http://www.wikidata.org/entity/Q36578> ;
          :retrieved_P813 "+2014-04-24T00:00:00Z"^^xsd:dateTime ] ,
        [ :statedIn_P248 <http://www.wikidata.org/entity/Q17299517> ;
          :referenceUrl_P854 <http://explore.rkd.nl/en/explore/artists/233126> ;
          :rkdartistsId_P650 "233126" ;
          dct:title "Tove Jansson"@en ] ,
        [ :statedIn_P248 <http://www.wikidata.org/entity/Q2629164> ;
          :internetSpeculativeFictionDatabaseAuthorId_P1233 "2148" ;
          :subjectNamedAs_P1810 "Tove Jansson" ;
          :retrieved_P813 "+2017-10-09T00:00:00Z"^^xsd:dateTime ] ,
      |} .
```
(The above is an except of data made by a [wikidata conversion tool](https://github.com/kungbib/wikidatalab) which converts Wikidata to english-based terms and uses RDF-star instead of their own reification statements. We have experimented with this to make it easier to enrich our support data from Wikidata for common shared entities such as persons and geographic concepts.)

----

### Manage Classification Metadata

#### Automatic classification
```turtle
<introduction-to-physics> a :Text ;
    bf:classification <literature-education-physics> {|
            bf:assigner <annif> ;
            dc:date "2023-05-20T08:44:06Z"
        |} .
```
(Also see <https://github.com/json-ld/json-ld-star/issues/27#issuecomment-1445115968>) for an exemplification of why annotations are needed to prevent an anti-pattern of identity conflation where the object is conflated with the act of assignment.)

#### Automatic suggestion
```turtle
<introduction-to-physics> a :Text .
<< <introduction-to-physics> bf:classification <literature-education-physics> >>
  dc:creator <annif> ;
  dc:date "2023-05-20T08:44:06Z"^^xsd:dateTime .
```

#### Disputed assignment

```turtle
<introduction-to-physics> a :Text ;
  bf:classification <literature-education-physics> .

<< <literature-education-astrology> bf:assigner <annif> >> rdfs:comment "Not correct." .

<literature-education-physics> a :Topic ;
  dc:creator <education-consortium> ;
  dc:created "2023-05-20T08:44:06Z" .

<introduction-to-physics> a :Text ;
  bf:classification <literature-education-physics> {| bf:assigner <annif> ;
      dc:date "2023-05-20T08:44:06Z" |} .
```

----

### Metadata Discussions

Talking about descriptions, in whole or part, including suggestions and redactions.

#### Challenged metadata

Claims about the type of a resource:
```turtle
<introduction-to-physics> a :Text {|
    rdfs:comment "This is an audio book."@en {|
      dc:created "2023-05-20T09:14:30Z"^^xsd:dateTime |} |} .
<< <introduction-to-physics> a :Audio >> rdfs:comment "This is probably true."@en {|
    dc:created "2023-05-20T09:14:59Z"^^xsd:dateTime |} .
```
Disputed statements as recorded in Wikidata:
```turtle
wd:Q7835 a wikibase:Item ;
  wdt:P131 wd:Q756294 {| :startTime "1991-02-12T00:00:00Z"^^xsd:dateTime ;
      :statementDisputedBy wd:Q159 ;
      wikibase:rank wikibase:PreferredRank |} ,
    wd:Q15966495 {| :startTime "2014-03-18T00:00:00Z"^^xsd:dateTime ;
      :statementDisputedBy wd:Q212 ;
      wikibase:rank wikibase:PreferredRank |} .
```

----

### Assigning source of a stated "usage or access policy" for a resource

The specific use case is to provide a source reference for the given usage and access policy (rights for viewing, sharing or re-using).

Here is an example employing various designs, some deceptively similar despite very different semantics (some may be nonsensical).

Un-annotated:
```turtle
<x> a :Text ;
  :usageAndAccessPolicy <reserved> .
```
Star-annotated:
```turtle
<x> a :Text ;
  :usageAndAccessPolicy <reserved> {| :sourceConsulted <archive/unit/x> |} .

```
Companion property (does not scale for multiple values):
```turtle
<x> a :Text ;
  :usageAndAccessPolicy <reserved> ;
  :rightsBasis <archive/unit/x> .

```
Qualified Value (requires defining separate companion properties):
```turtle
<x> a :Text ;
  :qualifiedUsageAndAccessPolicy [
      :rightsBasis <archive/unit/x> ;
      :object <reserved>
    ] .

```
Reification (duplicates predicate and object):
```turtle
<x> a :Text ;
  :usageAndAccessPolicy <reserved> ;
  :hasStatement [
    :predicate :usageAndAccessPolicy ;
    :object <reserved> ;
    :sourceConsulted <unit-in-archive>
  ] .
```


### Analysis

This is a provenace use case.  When multiple sources and multiple recorders are involved provenance becomes more central and the veracity of statements also comes into question.

The transparency of literals and IRIs has yet to be determined.

The provenance examples suffer from using two independent links to create a single relationship.




