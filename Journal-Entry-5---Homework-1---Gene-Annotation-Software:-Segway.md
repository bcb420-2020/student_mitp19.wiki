1. What sort of data is it? What sort of information does it offer us?
    * The data provides information on the properties of chromatin along the genome. In Segway, multiple chromatin datasets are aggregated and annotated along a single genome. 
2. When and where was is published?
    * There seems to be several preprint papers (here, and here). [Segway 2.0](https://academic.oup.com/bioinformatics/article/34/4/669/4209995) was published in Bioinformatics, Volume 34, Issue 4, 15 Feb 2018.
3. Is this annotation set updated regularly or is it a static source?
    * Yes. There is no set time/ date of updates, but the first related paper looks to be released in 2012 and the latest in 2020. 
    * The data (both the ontology definition and the annotations) can be downloaded directly from their website but are also available through zenodo as DOIs.
5. How is the data formatted and released? Does it exist in some sort of standard file format?
    * Ontology files are available in OBO or OWL format. OBO is human readable file where as OWL is xml representation of the ontology graph.
Annotation files are available in GAF (Go annotation file) which is a flat file defined by GO or in a GPAD which is also flat file defined by GO but is designed to be more normalized.
GO annotations are also available through many of the popular gene/protein search engines like ensembl, ncbi or uniprot. All annotations come from GO. The annotations found for each species in GO are often supplied by the primary data source for the given species (For example MGI for mouse, and HGNC for human...)
6. What identifiers are associated with these annotations?
    * Depends on the annotation source. The Primary database choose the primary GO identifier but often recognized official symbol and ids are used. (For example HGNC symbol and ID for human)
If you get your GO annotations from a different source (for ensembl for example) they will be mapped to the primary identifier of that data source (ensembl gene ids for example.)