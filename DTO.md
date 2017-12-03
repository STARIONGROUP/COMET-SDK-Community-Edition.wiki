## Introduction

A **Data Transfer Object** or DTO is an object that carries data between processes. DTO's are used to transfer data between the end-user applications such as the [CDP4-IME](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition) and the [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). Each class defined in the CDP4 Data-Model is implemented, by means of code-generation and hand-coding, as a DTO and a [[POCO]]. The CDP4 Data-Model only defines properties and no methods. Properties defined by the CDP4 Data-Model are attributed in the DTO's with the [[UmlInformation]] C# annotation providing meta-data regarding that property.

## Thing

In [[ECSS-E-TM-10-25A-Annex-A]] there is one abstract super class from which all classes in the domain model derive. This is the [Thing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Dto/Thing.cs) class. A `Thing` DTO has a property called `ClassKind`, which is an assertion of the `ClassKind` of this Thing, denoting its actual class. The [ClassKind](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ClassKind.cs) enumeration is part of [[ECSS E TM 10 25A Annex A]] and is used include type information for serialization as well as for the specification of Permissions.

The CDP4-SDK contains more concepts to facilitate Concurrent Design than are prescribed by [[ECSS E TM 10 25A Annex A]]. These extensions also derive from the `Thing` class and are processed by the [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition).

## Containment

[[ECSS-E-TM-10-25A-Annex-A]] specifies an abstract super class called [TopContainer](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenDto/TopContainer.cs). The following definition applies to the `TopContainer` class:

> Representation of a top container. A concrete subclass of [TopContainer](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenDto/TopContainer.cs) must be instantiated as a singleton in a dataset. This singleton instance is the top containing object of all objects in the composite tree of objects in the dataset, and therefore also the natural first entry point for navigating to all data contained in the dataset through composite structure.

Each class in the CDP4 data-model is 

## Constructor

Each CDP4 DTO contains 2 constructors:
1. A Parameter-less constructor that includes initialization logic for `IEnumerable<T>` properties.
1. A constructor that takes as arguments the `unique identifier` and the `revision` number of the class. This constructor also initializes the `IEnumerable<T>` properties.

## Helper methods and Properties




  

