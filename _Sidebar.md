# Recursive Delimited Array

Recursive Delimited Array (RDA) is an encoding format for storing and transporting structured data in a text string.

## [1. Introduction](1.-Introduction)
* [A problem with XML/JSON](1.-Introduction#a-problem-with-xmljson)
* [Universal data transport](1.-Introduction#universal-data-transport)
* [RDA: a generic data container](1.-Introduction#rda-a-generic-data-container)
* [Open source](1.-Introduction#open-source)

## [2. Using the API](2.-Using-the-API)
* [API Overview](2.-Using-the-API#data-model)
* [Using the RDA "container" (class Rda)](2.-Using-the-API#rda)
* [An universal object-serialization framework (interface IRdaSierializable)](2.-Using-the-API#i-rda)
* [An example](2.-Using-the-API#api-example)

## [3. Writing a parser](3.-Writing-a-parser)
* [RDA encoding rule](3.-Writing-a-parser#encoding-rule)
* [Some design thoughts](3.-Writing-a-parser#rda-class-design)

## [4. FAQ](4.-FAQ)
* [How to add elements collection into an RDA?](4.-FAQ#use-collection)
* [How to transport NULL object via RDA?](4.-FAQ#transport-null-object)
* [How to do validation with no schema?](4.-FAQ#no-schema-validation)
