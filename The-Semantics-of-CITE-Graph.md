# CITE Graph

Returns an ArrayList of Triple objects (subject-verb-object) reflecting all citable objects adjacent to a given URN.

## CTS URNs

If the parameter is a CTS leaf-node URN, Graph returns all adjacent data mapped to it, either URNs or data mapped through CITE Indices, or the CTS data (prev, next, text-content, etc.)

If the parameter is a CTS Range URN, Graph returns all data, as above, for every leaf node in the range.

If the parameter is a CTS citation to a containing element, e.g. `urn:cts:greekLit:tlg0012.tlg001.msA:1`, Graph returns anything indexed to that exact URN, as well as the URNs to all the leaf-nodes. In addition, it returns the sequence-values for each leaf-node URN (because that, with the URN itself, contains a complete OHCO2 model).

When Graph gets a CTS-URN with a subreference, it will drop the subreference before finding adjacent data. **But** it will (in every case) find any triple for which the subject matches the citation-level part of the URN.

## CITE URNs

Any CITE Image URN parameter, even one with a subreference, returns anything mapped to the image.

Any CITE Object URN parameter will return anything mapped to that object, as well as the object's properties.

Any URN to a CITE Collection (as opposed to an object) will return anything mapped to the *collection*, as well as the URNs for every object in the collection (and their sequence data, if an ordered collection).

A CITE Range URN (pointing to a range of objects in an ordered collection) will return all data mapped to each object-URN in that range. A range URN on an unordered collection is an error.
