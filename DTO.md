## Introduction

A **Data Transfer Object** or DTO is an object that carries data between processes. DTO's are used to transfer data between the end-user applications such as the [CDP4-IME](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition) and the [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). Each class defined in the CDP4 Data-Model is implemented, by means of code-generation and hand-coding, as a DTO and a [[POCO]]. The CDP4 Data-Model only defines properties and no methods. All DTO's are code-generated as `partial` classes in the `AutoGenDto` solution folder. Hand-coded logic is coded in class files with the same namespace and name in the `Dto` solution folder.

## Thing

In the [[CDP4 Data Model]] there is one abstract super class from which all classes in the domain model derive. This is the [Thing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Dto/Thing.cs) class. A `Thing` DTO has a property called `ClassKind`, which is an assertion of the `ClassKind` of this Thing, denoting its actual class. The [ClassKind](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ClassKind.cs) enumeration is part of the [[CDP4 Data Model]] and is used include type information for serialization as well as for the specification of Permissions.

The [[CDP4 Data Model]] contains more concepts to facilitate Concurrent Design than are prescribed by [[ECSS E TM 10 25A Annex A]]. These extensions also derive from the `Thing` class and are processed by the [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). The CDP4 extensions to [[ECSS E TM 10 25A Annex A]] are decorated with the [[CDPVersion]] C# Attribute.

## Containment

[[ECSS-E-TM-10-25A-Annex-A]] specifies an abstract super class called [TopContainer](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenDto/TopContainer.cs). The following definition applies to the `TopContainer` class:

> Representation of a top container. A concrete subclass of [TopContainer](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenDto/TopContainer.cs) must be instantiated as a singleton in a dataset. This singleton instance is the top containing object of all objects in the composite tree of objects in the dataset, and therefore also the natural first entry point for navigating to all data contained in the dataset through composite structure.

The containment tree is expressed in the [[CDP4 Data Model]] by means of [composite aggregation](https://en.wikipedia.org/wiki/Class_diagram#Aggregation). Classes that are contained by another class in the [[CDP4 Data Model]] are decorated by the [[Container]] C# attribute. The [[Container]] attribute has 2 properties:
  - the `ClassType` that specifies the `Type` of the container,
  - the `PropertyName` that specifies the name of the property that contains the decorated class.
A class in the [[CDP4 Data Model]] will always only be contained by 1 other class in the [[CDP4 Data Model]].

## Constructor

Each CDP4 DTO contains 2 constructors:
1. A Parameter-less constructor that includes initialization logic for `IEnumerable<T>` properties.
1. A constructor that takes as arguments the `unique identifier` and the `revision` number of the class. This constructor also initializes the `IEnumerable<T>` properties.

## Data Model Properties

Properties defined by the [[CDP4 Data Model]] are all decorated in the DTO's with the [[UmlInformation]] C# annotation providing meta-data regarding that property. In case a property is a derived property it should only be used in a `Get` operation and not with a `Set` operation. In case the setter is called on such a property an `InvalidOperationException` is thrown. The getter of a derived property is implemented in the hand-coded partial class in a method of the same name, but prefixed with the word `Get`.

An example is the DTO called `PrefixedUnit` which exposes a property called `ConversionFactor`

```C#
[UmlInformation(aggregation: AggregationKind.None, isDerived: true, isOrdered: false, isNullable: false, isPersistent: false)]
public override string ConversionFactor
{
    get { return this.GetDerivedConversionFactor(); }
    set { throw new InvalidOperationException("Forbidden Set value for the derived property PrefixedUnit.ConversionFactor"); }
}
```

The `GetDerivedConversionFactor` method is implemented in the hand-coded `PrefixedUnit` class as follows:

```C#
protected string GetDerivedConversionFactor()
{
    return this.Prefix == null ? string.Empty : this.Prefix.ConversionFactor;
}
```

## Helper methods and Properties




  

