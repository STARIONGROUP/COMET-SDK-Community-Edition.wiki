## Data Model Properties

Properties defined by the [[CDP4 Data Model]] are all decorated in the POCO's with the [[UmlInformation|https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/wiki/Meta-Data#umlinformationattribute]] C# annotation providing meta-data regarding that property. In case a property is a derived property it should only be used in a `Get` operation and not with a `Set` operation. In case the setter is called on such a property an `InvalidOperationException` is thrown. The getter of a derived property is implemented in the hand-coded partial class in a method of the same name, but prefixed with the word `Get`.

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