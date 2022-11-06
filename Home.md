# Recursive Delimited Array 
[![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome#readme)

<img src="docs/image/rda_logo.png" align="right" height="128">

Recursive Delimited Array, or RDA, is a text-encoding format for a string-based data container. RDA is for easily "serializing" any structured data, for storing or transporting the data cross-language and cross-platform.

## A Problem With XML/JSON
Schema is used by XM and JSON to specify the data types and the data structure of the content in a container, this makes data-exchange using XML and JSON containers application-dependent, because it's restricted to the applications with the specified data types and structure. If an application changes its data format and requires changing the schema, all other applications that it exchanges data with need to change their container-parsing logic to remain compatible. This can be especially difficult if the other applications are developed and maintained by different parties.
