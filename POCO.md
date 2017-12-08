## Introduction

A **Plain Old CLR Object** or POCO is an object that is a constituent of a de-referenced object graph. POCO's are used in  end-user applications such as the [CDP4-IME](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition) where the full object graph is used to represent information to the end-user and to implement business logic of end-user applications. Each class defined in the CDP4 Data-Model is implemented, by means of code-generation and hand-coding, as a POCO and a [[DTO]]. All POCO's are code-generated as `partial` classes in the `AutoGenPoco` solution folder. Hand-coded logic is coded in class files with the same namespace and name in the `Poco` solution folder.

In the CDP4-SDK [[DTO]] instances are converted to [[POCO]] instances where properties of the [[DTO]]s that represent relationships, implemented as unique identifiers, are transformed into actual pointers to other [[POCO]] instances that match those unique identifiers. [[POCO]]s are stored in the [[Cache]] for _easy access_, and to compute updates to these objects by means of comparing the cached object and a temporary [[POCO]] that is updated by means of GUI interaction. 

## Thing

In the [[CDP4 Data Model]] there is one abstract super class from which all classes in the domain model derive. This is the [Thing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Poco/Thing.cs) class. A `Thing` POCO has a property called `ClassKind`, which is an assertion of the `ClassKind` of this Thing, denoting its actual class. The [ClassKind](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ClassKind.cs) enumeration is part of the [[CDP4 Data Model]] and is used include type information for serialization as well as for the specification of Permissions.

The [[CDP4 Data Model]] contains more concepts to facilitate Concurrent Design than are prescribed by [[ECSS E TM 10 25A Annex A]]. These extensions also derive from the `Thing` class and are processed by the [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). The CDP4 extensions to [[ECSS E TM 10 25A Annex A]] are decorated with the [[CDPVersion|Meta-Data#cdp-version]] C# Attribute.

Each `Thing` has a reference to the [[Cache]] that contains that `Thing` and to the `URI` of the data-source that it originated from.

## Data Model Properties

Properties defined by the [[CDP4 Data Model]] are all decorated in the POCO's with the [[UmlInformation|https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/wiki/Meta-Data#umlinformationattribute]] C# annotation providing meta-data regarding that property. In case a property is a derived property it should only be used in a `Get` operation and not with a `Set` operation. In case the setter is called on such a property an `InvalidOperationException` is thrown. The getter of a derived property is implemented in the hand-coded partial class in a method of the same name, but prefixed with the word `Get`.

An example is the POCO called `PrefixedUnit` which exposes a property called `ConversionFactor`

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