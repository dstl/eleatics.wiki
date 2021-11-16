Argument Maps created in an editor that supports GraphML can be transformed to AIF. A method for doing this is described [here](https://dstl.github.io/eleatics/argumentation/graphml/).

### Notes
1. The use of yEd as tool, and OVA-style argument maps as a representation, are arbitrary choices. The same general approach can apply to any XML representation of arguments where a mapping can be defined between glyphs in the argument map and the classes and properties of AIF. Notably, this includes [SVG](https://www.w3.org/TR/SVG2/) and [XHTML](https://www.w3.org/TR/xhtml-basic/).
2. Other transformations of the argument map can be imagined. For example, [graphml-to-skos.xsl](/dstl/eleatics/blob/master/argumentation/xsl/graphml-to-skos.xsl) generates a SKOS vocabulary from the I-nodes.
3. It’s possible to go the other way, and generate GraphML from AIF. Generating a graph with no visualization or layout is simple, but manual effort is needed to style and layout the argument map once the GraphML is imported into yEd. There are likely to be options within yEd and associated tools to make this easy, but these have not yet been investigated.
4. This is strictly a proof-of-concept exercise and does not imply that yEd should be used a tool for argumentation. It does imply, however, that GraphML can be used as format for documenting and exchanging example arguments between researchers; and for authorities to communicate argumentation requirements to suppliers. Further, this approach (or something like it) is required to effectively and unambiguously define and disseminate argument schemes between parties.
5. Currently, this is an informal proof-of-concept. Suggestions for enhancement or modification are welcome.

## AIF to GraphML
As per note 3 above - work in progress...


