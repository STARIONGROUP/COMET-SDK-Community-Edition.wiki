> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The correctness of [[POCO]] and [[DTO]] objects is validated/verified at different levels in the COMET-SDK. The following aspects are checked:

1. [[COMET&reg; Data Model|COMET Data Model]] property multiplicity
1. [[COMET&reg; Data Model|COMET Data Model]] Rule verification
1. Value validation

## property multiplicity

Each property of a class in the [[COMET&reg; Data Model|COMET Data Model]] has its multiplicity specified.

  - [[POCO]] properties are validated using the `ValidatePoco` method. Any validation errors that are encountered during the validation are availble via the `ValidationErrors` getter. The [[Assembler]] uses the `ValidatePoco` method during the synchronization process when [[DTO]] objects are transformed into [[POCO]] objects. A side-effect of the `ValidatePoco` method is that the properties of [[POCO]] classes that have a multiplicity of [1..1] and are not [[Containment|COMET-Data-Model#Containment]] are set to a sentinel Thing by the [SentinelThingProvider](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenSentinel/SentinelThingProvider.cs). This is used to make sure that the [[Cache]] is populated with Thing objects that have no unresolved references. The `ValidationErrors` property is used by the GUI of the [COMET-IME](https://github.com/RHEAGROUP/COMET-IME-Community-Edition) to display errors to the end user.
  - [[DTO]] properties are validated by means of the [[MetaInfo Classes|Meta-Data#metainfo-classes]] `Validate` method. A [[Cdp4ModelValidationException|Exceptions#cdp4modelvalidationexception]] is thrown when a validation error is incurred. The [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) make use of this mechanism to validate [[DTO]] objects that are sent to it.

## User Defined Rules

[[ECSS-E-TM-10-25A-Annex-A]] contains 5 different kinds or [Rule](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/Rule.cs) classes that can be used to verify the correctness of a Model.

1. [BinaryRelationshipRule](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/BinaryRelationshipRule.cs): representation of a validation rule for BinaryRelationships.
1. [DecompositionRule](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/DecompositionRule.cs): representation of a validation rule for system-of-interest decomposition through containingElement ElementDefinitions and containedElement ElementUsages.
1. [MultiRelationshipRule](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/MultiRelationshipRule.cs): representation of a validation rule for MultiRelationships that relate (potentially) more than two CategorizableThings.
1. [ParameterizedCategoryRule](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterizedCategoryRule.cs): A Rule that asserts that one or more parameters of a given ParameterType should be defined for CategorizableThings that are a member of the associated Category.
1. [ReferencerRule](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ReferencerRule.cs): representation of a validation rule for ElementDefinitions and the referencedElement NestedElements.

Each of these classes implements the `IRuleVerification` interface which exposes the `Verify` method. The **Verify** method is used to verify the contents of an **Iteration**. 

## Value validation

The [ValueValidator](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Validation/ValueValidator.cs) class is used to validate the correctness of values set on [ParameterValueSet](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterValueSet.cs).

> The default for value properties is `-` (hyphen).

For each [ParameterType](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/ParameterType.cs) there is a dedicated implementation of the `Validate` method. The **ValueValidator** is used by the GUI of the [COMET-IME](https://github.com/RHEAGROUP/COMET-IME-Community-Edition) to display validate user input for **Parameters**.

> Valid values for the [BooleanParameterType](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/BooleanParameterType.cs) are "-", "true", "false", "True", "False", "1" and "0".

---
<p align="center">[[« CDP4Common-CE Polyfills|Polyfills]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE Classless DTO »|Classless-DTO]]</p>