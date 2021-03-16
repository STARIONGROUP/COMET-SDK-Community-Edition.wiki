> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The [Classless DTO](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/ClasslessDto/ClasslessDTO.cs) is used to represent partial [[COMET Data Model]] [[DTO]] objects. It is a `Dictionary<string, object>`, where the key represents the name of a property of a [[DTO]] and the value is the value of that named property.

## Use

The [Classless DTO](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/ClasslessDto/ClasslessDTO.cs) is used to construct a [[POST|Annex-C#post-requests]] message to send to the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) to perform updates. [[ECSS-E-TM-10-25 Annex C|Annex-C]] allows partial updates to objects, it is possible to change only one property of an object in a data-source by including only that property in the update message.

The **Classless DTO** relies on the [[MetaInfo|Meta-Data#metainfo-classes]] classes for optimized reflection to determine how to convert a [[DTO]] into a Classless DTO.

---
<p align="center">[[« CDP4Common-CE Validation|Validation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE Exceptions »|Exceptions]]</p>