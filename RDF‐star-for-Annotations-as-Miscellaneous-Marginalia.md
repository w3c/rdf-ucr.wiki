## Annotations as Miscellaneous Marginalia

This use case comes from part of https://github.com/w3c/rdf-ucr/issues/23

Data in library records is sometimes unstructured or of unknown origin. Some of this is superfluous legacy data, or has lost its differentiating value, but when it cannot be evaluated and cleaned up as noise, we prefer to keep them. They may contain hints about the source of a fact, the quality of that, or clarifying notes signifying intent better than a vocabulary term was able to represent.

These are cases where the line between facts of facts ("platonic triples") and "qualification" is blurred (rather than between facts and occurrences; which is more about a fact and its provenance(s)).

The DCMI has explored various uses of `rdf:value` were tested as a means of qualification for resources which were "more than just strings". See [Expressing Dublin Core™ metadata using the Resource Description Framework](https://www.dublincore.org/specifications/dublin-core/dc-rdf/) from 2008 for examples.

The common practice though, is still of [Using Dublin Core Qualifiers](https://www.dublincore.org/specifications/dublin-core/usageguide/qualifiers/) &mdash; that is, specific subproperties being more precise in meaning (such as `dct:issued` over just `dct:date`, or `dct:creator` over `dct:contributor`).

In linked library metadata, and in general, it is also common practice to combine multiple vocabularies, such as SKOS, FOAF and BIBO application specific, more fine-grained properties.

The [BIBFRAME ontology](https://www.loc.gov/bibframe/docs/index.html) defined by the Library of Congress also uses similar "value objects" to provide more granular descriptions of contributions, titles and structured notes. Some practices would benefit from more widely established patterns (while n-ary relations are known, but making these simple to understand by modelling them on e.g. explicit event descriptions or summary periods over time is still a novel area).. Which is more than muddy semantics, its more nonsense than any useful ambiguity.

Compare this also to [Schema.org Role](https://schema.org/Role) (see [blog post](http://blog.schema.org/2014/06/introducing-role.html)).

(I've written some more on this topic in a draft ontology/essay called [QuID](https://w3id.org/quid/).)

It would be beneficial to relegate this to a kind of "marginalia", and we find the RDF-star annotation form promising here. By putting the extraneous data *on* the triples they are about, it is clear that the triples itself are to be used as is, but someone (or a process) administering these triples can use the added annotation as guides for performing further assessment of its trustworthiness, specificity or related qualities.

---

This, however, is where the problem of what a triple denotes begin.

Compare this BIBFRAME data (with roots in MARC21 practices):
```turtle
prefix bf: <http://id.loc.gov/ontologies/bibframe/>

<print> bf:identifiedBy [ a bf:Isbn ; rdf:value "123" ; bf:status "invalid"@en ] .
```
to this "creative" use of RDF-star annotation:
```turtle
prefix bibo: <http://purl.org/ontology/bibo/>

<print> bibo:isbn "123" {| bf:status st:invalid ; bf:source [ :backCoverOf <print> ] |} .
```
The latter might become a prolific "anti-pattern" in the wild, unless RDF-star can be made *very* clear about what is correct and what is nonsense. This may appear simple: a triple cannot have a status, nor a source? Of course "it" can; its when it has *two of each* that the real trouble begins. This is a known problem in the RDF-star CG report, called the problem of the [RDF-star seminal example](https://w3c.github.io/rdf-star/cg-spec/2021-12-17.html#the-seminal-example). (There is an awful parallel to httpRange-14 here). *Perhaps* this would be a tad bit more sensible:
```turtle
<print> bibo:isbn "123" {| q:occurrence [ bf:status st:invalid ] ; bf:source [ :backCoverOf <print> ] |} .
```
(This might also be a problem of the pot calling the kettle black, since we gladly use distinct identities for ambiguous concepts, and accept that unicode strings are names of persons. These are *all* crude simplifications. Where is the line to be drawn, what is to be done when it is crossed? The strength of RDF here is the formal logical underpinning. Through that, it is least possible to be precise, and thus to point out contradiction.)

----

Another example is this, where source is "written in the margins" of the assertion of the creator of a cover page:

```turtle
<print> bf:relatedTo [
      bf:electronicLocator <cover-page.jpg> ;
      dc:creator <e-michael-mitchell> {|
          dc:source <https://americanwritersmuseum.org/stories-behind-classic-book-covers-the-catcher-in-the-rye/>
        |}
    ] {| rdfs:comment "Cover page"@en |} .
```

Here, "occurrence" is not the problem. The granularity is. The object of `bf:relatedTo`, the cover page itself, is the subject of a triple stating its creator. Then a provenance detail is squeezed into an annotation about this triple, where there is "little room". It *could* be described using an event about discovering the creator, relating back to the cover art itself (here a mere unknown, blank node), detailing the reading of the article and figuring out who it was. But that would take *a lot* of modelling; when all that is needed is a simple "hint", upon the triple itself. This *is* poor modeling, but there will always be an end to how good modeling can be in a specific context, given the limits of what is actually needed. (["All models are wrong, but some are useful"](https://en.wikipedia.org/wiki/All_models_are_wrong). Alas, even the useful ones will be misused...)

Thus, we consider RDF-star annotations *interesting* here, as a means for adding marginalia, or "post-it:s" if you will, where the *rules are more lax*. Of course, this won't fly if the rules for annotations are not lax.

Much pragmatic guidance might be needed here for usage patterns to stay sound and not diverge too much for interoperability, or even general legibility, to be maintained.

### PROV-O Qualification versus RDF-star Annotation

Here is another example, taken directly from the [PROV-O examples](https://www.w3.org/TR/prov-o/#narrative-example-simple-1).

Given:
```turtle
prefix xsd: <http://www.w3.org/2001/XMLSchema#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix : <https://example.net/terms/>
base <https://example.org/>

<derek> a prov:Agent .
<tutorial_blog> a prov:Plan, prov:Entity .
<illustrationist> a prov:Role .
<aggregated_by_regions> a prov:Entity .

```
This can be expressed using [qualified properties](https://www.w3.org/TR/prov-o/#description-qualified-terms), defined as companion properties for the given simple properties in PROV:
```turtle
## Example 8:
<illustration_activity> a prov:Activity;
  prov:usageQualification [ a prov:Usage;
        prov:entity <aggregated_by_regions>;
        prov:atTime "2011-07-14T03:03:03Z"^^xsd:dateTime
    ] ;
  ## Example 9:
  prov:qualifiedAssociation [ a prov:Association;
      prov:agent   <derek>;
      prov:hadRole <illustrationist>;
      prov:hadPlan <tutorial_blog>
    ] .

## Example 10:
<bar_chart> a prov:Entity;
  prov:qualifiedGeneration [ a prov:Generation;
      prov:activity <illustration_activity>;
      prov:atTime "2011-07-14T15:52:14Z"^^xsd:dateTime;
    ] ;
  # Example 11:
  prov:qualifiedDerivation [ a prov:Derivation;
      prov:entity        <aggregated_by_regions>;
      prov:hadActivity   <aggregating_activity>;
      prov:hadUsage      <use_of_aggregated_data>;
      prov:hadGeneration <generation_of_bar_chart>
    ] .
```

It is tempting to use RDF-star annotation for this:
```turtle
<illustration_activity> a prov:Activity;
  prov:used <aggregated_by_regions> {|
        prov:atTime "2011-07-14T03:03:03Z"^^xsd:dateTime
    |} ;
  prov:wasAssociatedWith <derek> {|
      prov:hadRole <illustrationist>;
      prov:hadPlan <tutorial_blog>
    |} .

<bar_chart> a prov:Entity;
  prov:wasGeneratedBy <illustration_activity> {|
      prov:atTime "2011-07-14T15:52:14Z"^^xsd:dateTime;
    |} ;
  prov:wasDerivedFrom <aggregated_by_regions> {|
      prov:hadActivity <aggregating_activity>;
      prov:hadUsage <use_of_aggregated_data>;
      prov:hadGeneration <generation_of_bar_chart>
    |} .
```

See also [a visualization of these two examples](https://niklasl.github.io/ldtr/demo/?url=../test/data/prov-qualification-annotation.trig).

Just as with the [RDF-star seminal example](https://w3c.github.io/rdf-star/cg-spec/2021-12-17.html#the-seminal-example), the annotation example is (probably?) wrong, given that the subject of the statement of the annotation is the *triple itself*, not the event it is a "Piercian index"(?) of.

There is a potential risk of letting a quoted triple itself be an "undefined subject", just as named graphs are undefined subjects...

Depending on final semantics, we probably need an indirection to the event itself, e.g. mandate usage of the suggested `ex:hasOccurrence` property.

It is also possible to define indirect property axioms in some utility ontology, e.g. `q:qualifiedSubject owl:propertyChainAxiom (ex:occurrenceOf rdf:subject)`, (along with perhaps `q:qualifiedPredicate`, `q:qualifiedObject`), to use an annotation to talk about what the constituents of a "crude" triple was "actually" about. To qualify "in the margins". (The assumption here would be for unstar predicates to be inferred, and that these are all `owl:FunctionalProperty` (and specializations of the plain old RDF reification properties), so that two "flat" statements about its subject can be inferred to be about the same entity.)

This means that an implicit, flat pair of "too simple" facts, e.g. "creator A and created 1" and "creator B and created 2", while impossible to group together (due to the missing "occurrence"), still imply "occurrence/creator" and "occurrence/created". (This is reminiscent of punning (cf. [Jeni Tennison](http://www.jenitennison.com/2012/05/11/using-punning-to-answer-httprange-14.html)) to determine the actual subject, but hopefully avoids some "muddy" ambiguity.)

### Analysis

It appears that an issue here is what to attach extra information (annotations) to.   In many cases, attaching the extra information directly to (or maybe even indirectly to) a triple is not correct because the triple is not what is being annotated.  Instead there is something else, like an event, that should be annotated.

So what is needed is some way of expressing events in RDF.  But nodes fill this need directly.  A node is something in the world that is related to other things in the world.   For example, nodes can represent events, with information about the event being represented as links to other nodes.

There are still several problems that need to be overcome.

One problem is using several independent links to represent a relationship with several components.  But this is a general problem with a general solution - create a node that represents the relationship and attach the links to it.

Another problem is annotations that appear to override the meaning of links or nodes.  Again, this is a general problem but this time without a general solution, or indeed maybe any solution within the strict confines of RDF(S).  As quoted triples provide a simpler way of attaching modal information to facts, annotations increase the visibility of this shortcoming of RDF(S).

A third problem is that it is often convenient to directly annotate triples, as sort of a short-hand for a more correct but more complex representation.  The issue is how to permit this kind of short-hand without making it difficult to switch over to a better representation.  The ideal solution, of course, would be to allow both representations to exist simultaneously and not have to worry about which one was used when retrieving information.   Unfortunately, RDF is not sufficiently powerful to support the ideal situation and not even powerful enough to support one-way switching from the simple representation to the better one when required.

### Analysis

RDF allows for both simplistic and complex representation.  As quoted triples are mostly on the simplistic side they expand the number of ways that representations can change as more sophistication is required.  RDF does not provide support for switching from simplistic to complex representations and quoted triples expose more of this shortcoming.

It is unclear what, if any, opacity is best for this use case.