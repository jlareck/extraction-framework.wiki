# How to start developing new Extractor

## Wikidata extractors overview
The Wikidata pages are represented in xml+json format. For parsing all the data from Wikidata entities, the Extraction Framework uses Wikidata Toolkit Library. Wikidata Toolkit library is the main library for wikidata extractors because it contains all necessary methods for getting data from each entity. 

## First steps
Firstly you need to create a class that is extended from *JsonNodeExtractor*. Then you need to implement `extract` method. E.g.  `override def extract(page: JsonNode, subjectUri: String): Seq[Quad]` . The extract method is the method that is responsible for the data extraction. As you can see it contains a parameter with JsonNode class type. JsonNode class has two variables: *wikiPage* and *wikiDataDocument*.
Json Node class:
```
class JsonNode  (
                  val wikiPage : WikiPage,
                  val wikiDataDocument : JsonDeserializer
                  )
  extends Node(List.empty, 0) {
  def toPlainText: String = ""
  def toWikiText: String = ""
}
```
The *WikiPage class* represents the Wikipedia/Wikidata/Wikmedia Commons page. It consist of many fields that contains many different variables: `id, title, redirect, revision, timestamp, contributorID, contributorName, source, format`. Wikitext of the page from which you want to extract the data you can find in *source* field. 

So, 
All the extractors must implement the *extract* method.


## 