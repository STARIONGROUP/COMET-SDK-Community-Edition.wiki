## Introduction

**ECSS-E-TM-10-25A Annex C** specifies the implementation technology in order to exchange data that complies with the data model specified in [[ECSS-E-TM-10-25A Annex A|ECSS-E-TM-10-25A-Annex-A]]. Annex C contains prescribes 2 technologies that need to be supported by an implementation for it to be fully compliant with ECSS-E-TM-10-25A:

* [[JSON REST API|Annex-C#json-rest-api]]
* [[JSON Exchange File Format|Annex-C#file-based-exchange]]

## JSON REST API

The JSON REST API is a particular flavor of REST. Two HTTP verbs are supported: **GET** and **POST**, DELETE, PUT and PATCH are not supported. GET requests are used to retrieve data. POST requests are used to create, update and delete data; multiple operations are supported in one POST request, allowing an API user to add, update and delete different objects with one request.

## JSON Exchange File Format

> More information coming soon