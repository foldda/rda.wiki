# Recursive Delimited Array 
[![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome#readme)

<img src="docs/image/rda_logo.png" align="right" height="128">

Recursive Delimited Array, or RDA, is a text-encoding format for a string-based data container. RDA is for easily "serializing" any structured data, for storing or transporting the data cross-language and cross-platform.

## A Problem With XML/JSON

Because XML and JSON are using application-dependent schemas to specify the data types and the data structure of their content, only data with the specified types and structure for the targeted applications will fit into an XML or JSON container. If an application changes its data format and requires changing the schema, all other connected applications will need to change their container-parsing logic to remain compatible, and this can be especially difficult if the other applications are developed and maintained by different parties.

## A Schema-less Data Container

RDA is a text-encoded data container format similar to XML and JSON, but specifically designed to avoid being application-dependent: 