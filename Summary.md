## Complete use cases



### [RDF star for recording commit deltas to an RDF graph](https://github.com/w3c/rdf-ucr/wiki/RDF-star-for-recording-commit-deltas-to-an-RDF-graph)

Status
: Ready for consideration by working group

Implications
: This use case requires complete opaqueness, including for blank nodes, as blank nodes in the commit deltas refer to specific blank nodes in a graph.

### [RDF-star for CIDOC-CRM events](https://github.com/w3c/rdf-ucr/wiki/RDF-star-for-CIDOC-CRM-events)

Status
: Ready for consideration by working group

Implications
: Events are semantic entities so this use case requires complete transparency.  There can be two events with the same base triple, so unique quoted triples cannot be used directly.

### [RDF star for labelled property graphs](https://github.com/w3c/rdf-ucr/wiki/RDF-star-for-labelled-property-graphs)

Status
: Ready for consideration by working group

Implications
: Labelled property graphs do not store the string version of literals so literals are treated transparently.  Labelled property graphs can have multiple edges with the same start node, end node, and relationship type so unique quoted triples cannot be used directly.

### [Capturing-triple-origin-in-SPARQL-star](https://github.com/w3c/rdf-ucr/wiki/Capturing-triple-origin-in-SPARQL-star)

Status
: Ready for consideration by working group

Implications
: This use case is about adding a new feature to SPARQL capturing source information, although CONSTRUCT queries using source information are naturally captured as annotations on triples.
