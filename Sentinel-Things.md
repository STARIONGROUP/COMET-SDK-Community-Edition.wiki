> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## SentinelThingProvider

The [[Assembler]] is responsible for converting [[DTO]] instances that are returned by an [[Annex C]] data-ource into [[POCO]] instances. These [[POCO]] isntances are added to the [[Cache]], all the value properties are set and the reference properties are resolved. The reference properties are pointers to other [[POCO]] instances that should also reside in the [[Cache]]. The [[Assembler]] invokes the `ValidatePoco` on each [[POCO]] once it has been resolved. Unresolved reference properties will return `null` when the getter is called, in this case the [SentinelThingProvider](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenSentinel/SentinelThingProvider.cs) is used to provide sentinel instances of `Thing`s.

## Sentinel Thing

A sentinel `Thing` is an object that is used to make sure that in the [[POCO]] instances there are no properties that are `null` when these should not be `null` according to the [[COMET Data Model]]. As such, these sentinel `Thing`s stand guard to make sure that API developers do not have to take extra precautions to check for `null` when this should in principle not occur.

The COMET-SDK can be used to connect to any ECSS-E-TM-10-25A [[Annex C]] compliant data-source. To make sure that the COMET-SDK does not cause any problems due to incorrent and incomplete results being returned by an ECSS-E-TM-10-25A [[Annex C]] compliant data-source, sentinel `Thing`s are set by the [[Assembler]].

A sentinel Thing is characterized by the fact that it has as unique identifier the _empty GUID__: `00000000-0000-0000-0000-000000000000`. A sentinel Thing is not stored in the [[Cache]] and it's _Cache_ and _IDalUri_ property are `null`.

---
<p align="center">[[« CDP4Common-CE Permissions|Permissions]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE Comparers »|Comparers]]</p>