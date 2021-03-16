> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## IComparer

The COMET-SDK provides a set of Comparers that can be used to compare [[POCO]] objects. The Comparers implement the [IComparer](https://msdn.microsoft.com/en-us/library/8ehhxeaf(v=vs.110).aspx) interface. These comparers are primarily used to determine the sort order in GUI applications such as the [COMET-IME](https://github.com/RHEAGROUP/COMET-IME-Community-Edition). The following comparers are available:

| Name | Thing | Comparison |
| ---- | ----- | ---------- |
| ActualFiniteStateComparer | [ActualFiniteState](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ActualFiniteState.cs) | Comparison based on the Ordr of the referenced PossibleFiniteStates |
| DefinedThingComparer | [DefinedThing](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/DefinedThing.cs) | Comparison based on the **Name** property. | 
| ElementDefinitionComparer | [ElementDefinition](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ElementDefinition.cs) | Comparison based on **Name** property. |
| ElementUsageComparer | [ElementUsage](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ElementUsage.cs) | Comparison based on **Name** property. |
| OptionComparer | [Option](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/Option.cs) | Comparison based on the order of the Options in an Iteration. |
| OrderedItemComparer | - | Comparison of ordered items in an ordered list based on the key of the ordered item |
| ParameterBaseComparer | [ParameterBase](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterBase.cs) | Comparison based on  **Name** property. |
| ParameterGroupComparer | [ParameterGroup](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterGroup.cs) | Comparison based on **Name** property. |
| ParameterOverrideValueSetComparer | [ParameterOverrideValueSet](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterOverrideValueSet.cs) | Comparison based on the order of ActualState and Option. |
| ParameterSubscriptionValueSetComparer | [ParameterSubscriptionValueSet](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterSubscriptionValueSet.cs) | Comparison based on the order of ActualState. |
| ParameterValueSetComparer | [ParameterValueSet](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterValueSet.cs) | Comparison based on the order of the ActualState and Option. |
| ShortNameThingComparer | [ShortNameThing](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ShortNameThing.cs) | Comparison based on **ShortName** property. |

## IEqualityComparer

The COMET-SDK provides a set of Equialitu comparers to ascert equality between to objects. The Comparers implement the [IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1) interface. The following comparers are available:

| Name | Thing | Comparison |
| DtoThingIidComparer | [Thing](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Dto/Thing.cs) | Asserts equality between [[DTO]] `Thing`s based on their unique identifiers. |

---
<p align="center">[[« COMETCommon-CE Sentinel Things|Sentinel-Things]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[COMETCommon-CE Polyfills »|Polyfills]]</p>