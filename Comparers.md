## IComparer

The CDP4-SDK provides a set of Comparers that can be used to compare [[POCO]] objects. The Comparers implement the [IComparer](https://msdn.microsoft.com/en-us/library/8ehhxeaf(v=vs.110).aspx) interface. These comparers are primarily used to determine the sort order in GUI applications such as the [CDP4-IME](https://github.com/RHEAGROUP/CDP4-IME-Community-Edition). The following comparers are available:

| Name | Thing | Comparison |
| ---- | ----- | ---------- | 
| DefinedThingComparer | [DefinedThing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/DefinedThing.cs) | Comparison based on the **Name** property. | 
| ElementDefinitionComparer | [ElementDefinition](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ElementDefinition.cs) | Comparison based on **Name** property. |
| ElementUsageComparer | [ElementUsage](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ElementUsage.cs) | Comparison based on **Name** property. |
| OptionComparer | [Option](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/Option.cs) | Comparison based on the order of the Options in an Iteration. |
| ParameterBaseComparer | [ParameterBase](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterBase.cs) | Comparison based on  **Name** property. |
| ParameterGroupComparer | [ParameterGroup](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterGroup.cs) | Comparison based on **Name** property. |
| ParameterOverrideValueSetComparer | [ParameterOverrideValueSet](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterOverrideValueSet.cs) | Comparison based on the order of ActualState and Option. |
| ParameterSubscriptionValueSetComparer | [ParameterSubscriptionValueSet](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterSubscriptionValueSet.cs) | Comparison based on the order of ActualState. |
| ParameterValueSetComparer | [ParameterValueSet](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterValueSet.cs) | Comparison based on the order of the ActualState and Option. |
| ShortNameThingComparer | [ShortNameThing](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ShortNameThing.cs) | Comparison based on **ShortName** property. |