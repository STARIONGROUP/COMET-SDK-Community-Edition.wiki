> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The COMET&reg; Data Model is a UML model that contains the concepts and their relationships that are used to perform Concurrent Design. The COMET&reg; Data Model is derived from [[ECSS-E-TM-10-25A-Annex-A]]. Due to the fact that the COMET&reg; Data Model is a pure extension of [[ECSS-E-TM-10-25A-Annex-A]] the implementations of it are 100% interoperable with other [[ECSS-E-TM-10-25A-Annex-A]] implementations. The [COMET-SDK](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition), the [COMET&reg; Desktop Application](https://github.com/RHEAGROUP/COMET-IME-Community-Edition) and the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) are all implementations of the COMET&reg; Data Model.

## Containment

Containment, or composite aggregation, is an important aspect of the [[COMET&reg; Data Model|COMET Data Model]]. All concrete classes, and most abstract classes, are accessible via the so-called containment hierarchy. This mechanism is supported in the COMET-SDK, but also provides the mechanism to access data via the REST API that is described in [[Annex C]]. The [[COMET&reg; Data Model|COMET Data Model]] is partitioned along 2 containment hierarchies starting at [SiteDirectory](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/SiteDirectory.cs) and [EngineeringModel](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/EngineeringModel.cs). Both the `SiteDirectory` class and the `EngineeringModel` class derive from the abstract super class [[TopContainer|https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/TopContainer.cs]].

> `SiteDirectory`: The Site-Directory is a singleton that represents an instance of one Concurrent Design repository, e.g. the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). It contains all the information regarding the different Engineering Models, Reference Data and users that exist in that repository.

> EngineeringModel: An Engineering Model represents a Concurrent Design activity or project that is performed on a Concurrent Design repository. It contains concepts to capture the problem specification, e.g. the requirements, and the solution, e.g. a parametric architecture. 

The [[DTO]] and [[POCO]] classes expose methods to interact with this containment hierarchy or `route`. The route of an object starts at a `TopContainer`, either `SiteDirectory` or `EngineeringModel`, and follows the properties that express an `aggregate composition` relationship. An example:

> An `Email Address` is contained by a `Person`. A `Person` is in turn contained by the `SiteDirectory`. The route is expressed as follows: `SiteDirectory\{iid}\person\{iid}\email\{iid}`

Note that this route contains the `{iid}` symbol. This is the unique identifier of the object. Also not that only `SiteDirectory` is Capitalized, all the other parts of the route are in lower-case only.

## ECSS-E-TM-10-25A-Annex-A Extensions

The following paragraphs provide a high-level overview of the concepts that are added to the COMET&reg; Data Model as extensions of [[ECSS-E-TM-10-25A-Annex-A]]. These extensions are based on concepts used in the CDP3, the [RHEA Group](https://www.rheagroup.com) Concurrent Design Platform that the COMET&reg; is an evolution of. The COMET&reg; extensions, both classes and extra properties on existing classes, have been modelled in the UML master model and have been decorated with a `CDPVersion` stereotype. Plain or vanilla [[ECSS-E-TM-10-25A-Annex-A]] has an implicit version of `1.0.0`. The version scheme follows [Semantic Versioning](https://semver.org/). 

The following table specifies the released versions of [[ECSS-E-TM-10-25A-Annex-A]] and how these map to COMET&reg; version numbers. The COMET&reg; extensions will increase the **MINOR** and **PATCH** version numbers. The [[ECSS-E-TM-10-25A-Annex-A]] version updates will increase the **MAJOR** version

| [[ECSS-E-TM-10-25A-Annex-A]] | COMET&reg; meta-model Version | Comment |
| ---------------------------- | ----------------------- | ------- | 
| 2.4.1 | 1.0.0 | plain [[ECSS-E-TM-10-25A-Annex-A]]
| 2.4.1 | 1.1.0 | [[ECSS-E-TM-10-25A-Annex-A]] wtih COMET&reg; exentensions
| 2.4.1 | 1.2.0 | [[ECSS-E-TM-10-25A-Annex-A]] wtih COMET&reg; exentensions

### Person and Domain-Of-Expertise permission handling

The COMET&reg; Data Model contains a mechanism to express the authorization or [[Permissions]] a `Person` or model `Participant` has by means of the `PersonRole` and the `ParticipantRole` classes. In essence, a role can be defined which has read or read-write access to a data model type or `ClassKind`.

> Example:If a Participant has read access to `ElementDefinition`s, that Participant has read access to all `ElementDefinition`s in an Engineering Model.

While this is suffucient for most use cases, sometimes it is not, and certains Persons or Domains of Expertise should be excluded from being able to read/write a specific instance. This is achieved by means of the following attributes on the `Thing` class.

  - excludedDomain: A list of DomainOfExpertise that is not authorized to read or write the Thing. A DomainOfExpertise cannot be excluded from it's own DomainOfExpertise
  - excludedPerson: A list of Person that is not authorized to read or write the Thing. A Person cannot be excluded from it's own Person.

### Ad-Hoc reporting

> description coming soon

### Diagrams

> description coming soon

### Stakeholder Value Mapping

> description coming soon

---
<p align="center">[[« Home|Home]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Code Generation »|Code-Generation]]</p>