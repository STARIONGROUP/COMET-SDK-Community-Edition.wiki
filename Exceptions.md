> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Overview

The following COMET-SDK exceptions are part of the CDP4Common library:

1. [[Cdp4ModelValidationException|Exceptions#cdp4modelvalidationexception]]
1. [[ContainmentException|Exceptions#containmentexception]]
1. [[IncompleteModelException|Exceptions#incompletemodelexception]]
1. [[NestedElementTreeException|Exceptions#nestedrlementtreeexception]]

> COMET-SDK exceptions must derive from `System.Exception`

### Cdp4ModelValidationException

The [Cdp4ModelValidationException](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Exceptions/Cdp4ModelValidationException.cs) is thrown when a [[COMET Data Model]] [[validation|Validation]] rule is vialoted. These validation rules are derived from the meta-model and are implemented in the [[MetaInfo|Meta-Data#MetaInfo-Classes]] classes.

### ContainmentException

The [ContainmentException](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Exceptions/ContainmentException.cs) is thrown when their is a fault in the [[Containment|COMET-Data-Model#Containment]] hierarchy of a [[POCO]].

### IncompleteModelException

The [IncompleteModelException](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Exceptions/IncompleteModelException.cs) is thrown when a [[POCO]] is incomplete, e.g. _An EngineeringModel shall contain at least one Iteration, when the Iteration object is missing while executing business logic an IncompleteModelException may be thrown_.

### NestedElementTreeException

The [NestedElementTreeException](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Common/Exceptions/NestedElementTreeException.cs) is thrown by the [[NestedElementTreeGenerator]] when there is a problem with the conditions to generate the Nested Element Tree are not met or when there is a problem with the [[POCO]] objects from which the tree is derived.

---
<p align="center">[[« COMETCommon-CE Classless DTO|Classless-DTO]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE NestedElementTreeGenerator »|NestedElementTreeGenerator]]</p>