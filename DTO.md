## Introduction

A **Data Transfer Object** or DTO is an object that carries data between processes. DTO's are used to transfer data between the end-user applications such as the [COMET-IME](https://github.com/STARIONGROUP/COMET-IME-Community-Edition) and the [CDP4-COMET Web Services](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition). Each class defined in the CDP4-COMET Data-Model is implemented, by means of code-generation and hand-coding, as a DTO and a [[POCO]]. The CDP4-COMET Data-Model only defines properties and no methods. All DTO's are code-generated as `partial` classes in the `AutoGenDto` solution folder. Hand-coded logic is coded in class files with the same namespace and name in the `Dto` solution folder.

## Thing

In the [[CDP4-COMET Data Model|COMET Data Model]] there is one abstract super class from which all classes in the domain model derive. This is the [Thing](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Dto/Thing.cs) class. A `Thing` DTO has a property called `ClassKind`, which is an assertion of the `ClassKind` of this Thing, denoting its actual class. The [ClassKind](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ClassKind.cs) enumeration is part of the [[CDP4-COMET Data Model|COMET Data Model]] and is used include type information for serialization as well as for the specification of Permissions.

The [[CDP4-COMET Data Model|COMET Data Model]] contains more concepts to facilitate Concurrent Design than are prescribed by [[ECSS E TM 10 25A Annex A]]. These extensions also derive from the `Thing` class and are processed by the [CDP4-COMET Web Services](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition). The CDP4-COMET extensions to [[ECSS E TM 10 25A Annex A]] are decorated with the [[CDPVersion|Meta-Data#cdp-version]] C# Attribute.

## Containment

[[ECSS-E-TM-10-25A-Annex-A]] specifies an abstract super class called [TopContainer](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenDto/TopContainer.cs). The following definition applies to the `TopContainer` class:

> Representation of a top container. A concrete subclass of [TopContainer](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenDto/TopContainer.cs) must be instantiated as a singleton in a dataset. This singleton instance is the top containing object of all objects in the composite tree of objects in the dataset, and therefore also the natural first entry point for navigating to all data contained in the dataset through composite structure.

The containment tree is expressed in the [[CDP4-COMET Data Model|COMET Data Model]] by means of [composite aggregation](https://en.wikipedia.org/wiki/Class_diagram#Aggregation). Classes that are contained by another class in the [[CDP4-COMET Data Model|COMET Data Model]] are decorated by the [[Container|meta-data#ContainerAttribute]] C# attribute. The [[Container|meta-data#ContainerAttribute]] attribute has 2 properties:
  - the `ClassType` that specifies the `Type` of the container,
  - the `PropertyName` that specifies the name of the property that contains the decorated class.
A class in the [[CDP4-COMET Data Model|COMET Data Model]] will always only be contained by 1 other class in the [[CDP4-COMET Data Model|COMET Data Model]].

Read more about containment [[here|COMET-Data-Model#containment]].

## Constructor

Each CDP4-COMET DTO contains 2 constructors:
1. A Parameter-less constructor that includes initialization logic for `IEnumerable<T>` properties.
1. A constructor that takes as arguments the `unique identifier` and the `revision` number of the class. This constructor also initializes the `IEnumerable<T>` properties.

## Data Model Properties

Properties defined by the [[CDP4-COMET Data Model|COMET Data Model]] are all decorated in the DTO's with the [[UmlInformation|Meta-Data#umlinformationattribute]] C# annotation providing meta-data regarding that property as well as the [DataMember](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=netframework-4.7.1) attribute. Derived properties are provided in the DTO's for completeness only, the getters and setters should not be called, an `InvalidOperationException` exception will be thrown. Derived properties are also decorated with the `XmlIgonore` C# attribute so that XML serialization frameworks of .NET ignore these properties.

## Helper methods and Properties

The DTO's expose helper properties and helper methods to assist in using the DTO's in the COMET-SDK framework. These methods and properties are described below.

### Containment and Routes 

1. IterationContainerId: The unique identifier of the [Iteration](https://github.com/STARIONGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/Iteration.cs) that contains this `Thing`. If this is null or the empty Guid then the `Thing` is not contained by an Iteration, but by the [SiteDirectory](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/SiteDirectory.cs) or an [EngineeringModel](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/EngineeringModel.cs)
1. ContainerLevelKind: 
1. ContainerLists: A convenience property that contains a collection of properties that represent a containment relationship.
1. Contains: a method that is used to check if a [[DTO]] is contained by another [[DTO]].
1. Route: The route property represents the containment path of a [[DTO]]. It is similar to a URI, the containment starts at either the [SiteDirectory](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/SiteDirectory.cs) or an [EngineeringModel](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/EngineeringModel.cs). A containment property and unique identifier are separated by a forward slash `/`. e.g. SiteDirectory/{iid}/person/{iid}/emailAddress.
1. AddContainer: A method that is used to create the containment Route of a [[DTO]]. The [ClassKind](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ClassKind.cs) and unique identifier of each container is added. The immidiate container of the subject [[DTO]] is added first, the [SiteDirectory](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/SiteDirectory.cs) or [EngineeringModel](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/EngineeringModel.cs) is added to the list last.
1. GetTopContainerRoute: Returns either the [SiteDirectory](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/SiteDirectory.cs) route, or [Iteration](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/Iteration.cs) route of a [[DTO]].

### POCO

1. **InstantiatePoco**: used to instantiate a [[POCO]] on the basis of a [[DTO]]. All the value properties of the POCO are set to the value properties of the [[DTO]].
1. **RegisterSourceThing**: When a [[POCO]] is transformed into a [[DTO]] the `RegisterSourceThing` function is used to register the source [[POCO]] with the [[DTO]].
1. **QuerySourceThing**: returns the [[POCO]] that was registered with the [[DTO]] using the `RegisterSourceThing` function.

### DeepClone

The `DeeplCone<T>` method creates and returns a clone of a [[DTO]] where all properties that are defined as part of the [[CDP4-COMET Data Model|COMET Data Model]] are copied. 

### ResolveCopy and ResolveCopyReference

The `ResolveCopy` and `ResolveCopyReference` helper methods are convenience methods used by the [CDP4-COMET Web Services](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition). These should not be used by API developers. These methods are planned to be removed from the COMET-SDK and moved to the [CDP4-COMET Web Services](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition) project.

---
<p align="center">[[« CDP4-COMET Reference-Manual|Reference-Manual]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE POCO »|POCO]]</p>