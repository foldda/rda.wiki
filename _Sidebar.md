# Recursive Delimited Array

Recursive Delimited Array (RDA) is a schema-less data container format for building simple and flexible cross-application, cross-platform data pipelines.

## [1. Introduction](1.-Introduction)
* [**The problem**: the complexity in maintaining data pipelines](1.-Introduction#a-problem-with-xmljson)
* [**The idea**: a universal data-exchange system](1.-Introduction#rda-a-schema-less-container)
* [**The key element**: a one-size-fits-all data container](1.-Introduction#universal-data-transport)
* [**The offer**: about this project](1.-Introduction#about-this-project)

## [2. Using the API](2.-Using-the-API)
* [API Overview](2.-Using-the-API#data-model)
* [Using the RDA "container" (class Rda)](2.-Using-the-API#rda)
* [Implementing universal object-serialization (interface IRda)](2.-Using-the-API#i-rda)
* [An example](2.-Using-the-API#api-example)

## [3. Writing a parser](3.-Writing-a-parser)
* [RDA encoding rule](3.-Writing-a-parser#encoding-rule)
* [Some design thoughts](3.-Writing-a-parser#rda-class-design)

## [4. FAQ](4.-FAQ)
* [How to add elements collection into an RDA?](4.-FAQ#use-collection)
* [How to transport NULL object via RDA?](4.-FAQ#transport-null-object)
* [How to do validation with no schema?](4.-FAQ#no-schema-validation)
