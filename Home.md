> Recursive Delimited Array (RDA) is a text-encoding format for data object serialization, i.e. for storing and transporting structured data as a string.

## [Overview](1.-Overview)
* [A problem with XML/JSON](1.-Overview#the-problem)
* [Unifying application data-exchange](1.-Overview#udt)
* [A schema-less data container](1.-Overview#rda-string-examle)
* [Storage structure and supported data type](1.-Overview#rda-structure-type)

## [Using the API](2.-Using-the-API)
* [API Design](2.-Using-the-API#data-model)
* [About class Rda](2.-Using-the-API#rda)
* [About interface IRdaSierializable](2.-Using-the-API#i-rda)
* [An object-serialization example](2.-Using-the-API#api-example)

## [Writing a parser](3.-Writing-a-parser)
* [The encoding rules](3.-Writing-a-parser#encoding-rule)
* [The Rda class' design](3.-Writing-a-parser#rda-class-design)

## [FAQ](4.-FAQ)
* [How to add elements collection into an RDA?](4.-FAQ#use-collection)
* [How to transport NULL object via RDA?](4.-FAQ#transport-null-object)
* [How to do validation with no schema?](4.-FAQ#no-schema-validation)