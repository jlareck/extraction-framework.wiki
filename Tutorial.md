# How to start developing new Extractor

## Wikidata extractors overview
The Wikidata pages are represented in xml+json format. For parsing all the data from Wikidata entities, the Extraction Framework uses Wikidata Toolkit Library. Wikidata Toolkit library is the main library for wikidata extractors because it contains all necessary methods for getting data from each entity. 

## First steps
Firstly you need to create a class that is extended from *JsonNodeExtractor*. Then you need to implement `extract` method. E.g.  `override def extract(page: JsonNode, subjectUri: String): Seq[Quad]` . The extract method is the method that is responsible for the data extraction. It contains




All the extractors must implement the *extract* method.


## 