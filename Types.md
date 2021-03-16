> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

Several properties of classes of the [[COMET Data Model]] have properties that do not explicitly exist as a `Type` in C#. These specific Types have been added to the COMET-SDK for convenience.

## ContainerList<T>

Containment, or composite aggregation, is an important aspect of the [[COMET Data Model|COMET Data Model#Containment]]. These containment structures are implemented in C# by subclassing the `List<T>` class. The plain `List<T>` is used for properties that have a multiplicity larger than 1 and that are not a composite aggregation.

The `ContainerList<T>` is subclasses the `List<T>` class where `T` is constrained to `Thing`. The `ContainerList<T>` is initialized using the container `Thing`. Each time contained `Things` are added to this list, the container property of the `Things` is set to the `Container` property of the `ContainerList<T>`.

## OrderedItemList<T>

Several properties of the [[COMET Data Model]] represent and ordered list. These properties are implemented using the `OrderedItemList<T>` class. The `OrderedItemList<T>` class can be used for both composite aggregations or plain references. The `OrderedItemList<T>` maintains the keys that are used to maintain the order of the items in the list. [[Annex C]] specifies the protocol used to update these ordered lists. This protocol supports multiple add, delete and move operations from concurrent sessions.

The `OrderedItemList<T>` makes use of the `OrderedItem` class to maintain order. The `OrderedItem` class has the following properties:

- K: the key (index) as a `long`.
- V: the object that is stored in the slot specified by K.
- M: the index to which an object should be moved

> Note: the `M` property of the OrderedItem is read-only and is used for serialization purposes. In order to move an item to a new index, use the `MoveItem` method.

The `MoveItem` method should be moved to re-order items in the `OrderedItemList<T>`

## ValueArray

> More information coming soon

---
<p align="center">[[« CDP4Common-CE Cache|Cache]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Common-CE Meta Data »|Meta-Data]]</p>