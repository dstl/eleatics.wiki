The idea here is to apply the [ACH method](https://www.cia.gov/library/center-for-the-study-of-intelligence/csi-publications/books-and-monographs/psychology-of-intelligence-analysis/art11.html) in a way that is amenable to both humans and machines: making an analysis readable to both with [semantic markup of HTML](https://en.wikipedia.org/wiki/Semantic_HTML); and using [argumentation](https://en.wikipedia.org/wiki/Argumentation_theory) so that both can engage in the process. 

Consider this **[worked example](https://dstl.github.io/eleatics/argumentation/examples/ach/heur.xhtml)**...

## Semantic markup ##

The example is [XHTML+RDFa](https://en.wikipedia.org/wiki/XHTML%2BRDFa), where [RDFa](http://rdfa.info/) provides the semantic markup that gives back linked data, and using [XHTML](en.wikipedia.org/wiki/XHTML) (rather than just HTML) brings XML manipulation utilities such as [XSLT](https://en.wikipedia.org/wiki/XSLT) into play. Tools like [RDFa Play](http://rdfa.info/play/) and [RDF Translator](http://rdf-translator.appspot.com/) will extract the RDF from the web page. For example, **RDF Translator** operates on [Heur's Iraq WMD example](https://dstl.github.io/eleatics/argumentation/examples/ach/heur.xhtml) to give this [RDF/XML](http://rdf-translator.appspot.com/convert/detect/pretty-xml/html/https%3A%2F%2Fdstl.github.io%2Feleatics%2Fargumentation%2Fexamples%2Fach%2Fheur.xhtml).

There is a choice to be made about which RDF vocabularies to use in the RDFa markup. Ultimately, we're aiming at generating [Argument Interchange Format (AIF)](http://www.argumentinterchange.org/) and applying [argumentation](https://en.wikipedia.org/wiki/Argumentation_theory) - but we don't have to get there in one go. Instead, we might want to consider:

1. Argumentation isn't the only game in town. Let's not shut the door on other engines for ACH by making this too argumentation specific.
1. The ACH method encourages group discussion, and it encourages discussion of evidence and hypotheses when assigning them to the matrix, and it says all evidence and assumptions should be recorded. This suggests an "information list" is the central data structure around which the method revolves.
1. The semantic markup should be kept simple enough that the web page can be fairly easily hand-edited.

## Making an argument map ##

## The ACH method ##

## Notes ##

work in progress...