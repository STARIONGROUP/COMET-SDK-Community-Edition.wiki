## Introduction

The [Classless DTO](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/ClasslessDto/ClasslessDTO.cs) is used to represent partial [[COMET Data Model]] [[DTO]] objects. It is a `Dictionary<string, object>`, where the key represents the name of a property of a [[DTO]] and the value is the value of that named property.

## Use

The [Classless DTO](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/ClasslessDto/ClasslessDTO.cs) is used to construct a [[POST|Annex-C#post-requests]] message to send to the [COMET&reg; Web Services](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition) to perform updates. [[ECSS-E-TM-10-25 Annex C|Annex-C]] allows partial updates to objects, it is possible to change only one property of an object in a data-source by including only that property in the update message.

The **Classless DTO** relies on the [[MetaInfo|Meta-Data#metainfo-classes]] classes for optimized reflection to determine how to convert a [[DTO]] into a Classless DTO.

---
<p align="center">[[« CDP4Common-CE Validation|Validation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE Exceptions »|Exceptions]]</p>