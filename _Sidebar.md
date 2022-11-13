# Recursive Delimited Array

Recursive Delimited Array (RDA) is a text-encoding format for serializing structured data.

## [1. Introduction](1.-Introduction)
* [A problem with XML/JSON](1.-Introduction#a-problem-with-xml/json)
* [Universal data transport](1.-Introduction#universal-data-transport)
* [A schema-less data container](1.-Introduction#a-schema-less-data-container)
* [Storage structure and supported data type](1.-Introduction#storage-structure-and-supported-data-type)

## [2. Using the API](2.-Using-the-API)
* [API Overview](2.-Using-the-API#data-model)
* [About class Rda](2.-Using-the-API#rda)
* [About interface IRdaSierializable](2.-Using-the-API#i-rda)
* [An object-serialization example](2.-Using-the-API#api-example)

## [3. Writing a parser](3.-Writing-a-parser)
* [The encoding rules](3.-Writing-a-parser#encoding-rule)
* [The Rda class' design](3.-Writing-a-parser#rda-class-design)

## [4. FAQ](4.-FAQ)
* [How to add elements collection into an RDA?](4.-FAQ#use-collection)
* [How to transport NULL object via RDA?](4.-FAQ#transport-null-object)
* [How to do validation with no schema?](4.-FAQ#no-schema-validation)
