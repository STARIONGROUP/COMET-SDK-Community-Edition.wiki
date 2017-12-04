## Introduction

The CDP4-SDK provides different means to use and inspect the structure of the [[CDP4 Data Model]]. This can be useful for serialization and deserialization purposes, but also for the construction of the full object graph based on the [[POCO]] classes. Two mechanisms are provided for this purpuse. The `UmlInformationAttribute` C# attribute and the `MetaInfo` classes.

### UmlInformationAttribute

The [UmlInformationAttribute](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Attributes/UmlInformationAttribute.cs) is used to decorate properties of [[CDP4 Data Model]] classes with information derived from the UML model. The `UmlInformationAttribute` has the following properties:

  - **Aggregation**: Specification of the `AggregationKind` which has as possible values `None`, `Shared`, and `Composite`
  - **IsOrdered**: A value that indicates whether the property is `ordered`. Ordered properties are encapsulated by the [OrderedItem](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/3a39211b174fb266d63adfe2d793352b7f372a8e/CDP4Common/Types/OrderedItem.cs) class that makes use of a key/value pair to maintain the order.
  - **IsDerived**: A value that indicates whether the property is `derived`. Derived properties are included on the [[DTO]] classes for completeness but will throw an `InvalidOperation` exception when called. The [[POCO]] classes also contain the derived properties, where the getter is hand-coded in a partial class.
  - **IsNullable**: A value that indicates whether the property is `nullable`
  - **IsPersistent**: A value that indicates whether the property is `persistent`. Persistent properties are stored by a server implementation, non-persistent properties are not stored by a server implementation and are only used client-side.

The `UmlInformationAttribute` can be used with reflection to extract all attributes that are decorated with this attribute. In combination with [LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) developers can query specific attributes and operate on them. It also provide a self-documenting mechanism for the [[DTO]] and [[POCO]] classes. For Example: the fact that a property is persisted by the server or not is now also apparent from the code in the CDP4-SDK.

### CDP Version

The [[CDP4 Data Model]] is in essence an extension of [[ECSS-E-TM-10-25A]]. It includes extra classes and properties on existing classes that extend the data model based on experience gained in the last 10+ years with CDP3. The properties and classes in the data model that are extensions of [[ECSS-E-TM-10-25A]] are decorated with the [CDPVersionAttribute](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Attributes/CDPVersionAttribute.cs).

The `CDPVersion` attribute has one property called `Version`, this denotes the version of the data-model that the extension (a class or a property) is a member of. 

The [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) make use of this attribute to return valid data to a client that makes use of the REST API. In case a client does not specify what version of the CDP4 Data Model it supports, the response will be pure [[ECSS-E-TM-10-25A Annex C.2|Annex C]]. In case the `CDPVersion` is specified, including the actual version number, those classes and properties that are a member of that version will be returned. This mechanimsm ensures that multiple implementations of the [[CDP4 Data Model]] can be used in combination in one Concurrent Design environment.

### MetaInfo Classes

All the classes that are part of the [[CDP4 Data Model] are implemented as a [[DTO]] and a [[POCO]]. Next to the [[DTO]]s and the [[POCO]]s, the CDP4-SDK also provides for each of these classes a `MetaInfo` Class. 



