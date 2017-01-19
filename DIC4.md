citations in Dillmanns, e.g. Kid. f. 9 should be wrapped in an element for indexing, sorting and browsing by citation.

this should link to the text in BM using the DTS protocol.

currently this has this format for the url 

http://betamasaheft.aai.uni-hamburg.de/api/dts/LIT1367Exodus/1/2/4-7


and returns a json result with the text UNTRANSFORMED and references for navigation


now this returns a parsable xml entry for the xslt
http://betamasaheft.aai.uni-hamburg.de/api/xml/LIT1367Exodus/1/2/4-7

but it assumes the book level, which is not there. needs fixing of the api structure to be more generic