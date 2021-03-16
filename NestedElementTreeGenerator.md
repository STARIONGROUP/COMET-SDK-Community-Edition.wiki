> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

With the COMET&reg; users can model an architecture of a complex system. This is done by means of ElementDefinitions and ElementUsages. With these two concepts an implicit architecture can be modelled. Each ElementDefinition can contain multiple ElementUsages that reference other ElementDefinitions than the one they are contained by.

Below you see an example of a car that contains a chassis which in turn contains 4 wheels:

```C#
var car = new ElementDefinition();
elementDefinition.Shortname = "CAR";
elementDefinition.Name = "Car"

var chassis = new ElementDefinition();
elementDefinition.Shortname = "CHASS";
elementDefinition.Name = "Chassis";

var chassis_1 = new ElementUsage();
chassis_1.ElementDefinition = chassis;

var body = new ElementDefinition();
elementDefinition.Shortname = "BOD";
elementDefinition.Name = "Body";

var body_1 = new ElementUsage();
body_1.ElementDefinition = body;

var wheel = new ElementDefinition();
elementDefinition.Shortname = "WHEEL";
elementDefinition.Name = "Wheel"

var wheel_1 = new ElementUsage();
wheelLeftFront.ElementDefinition = wheel;

var Wheel_2 = new ElementUsage();
wheelLeftFront.ElementDefinition = wheel;

var Wheel_3 = new ElementUsage();
wheelLeftFront.ElementDefinition = wheel;

var Wheel_4 = new ElementUsage();
wheelLeftFront.ElementDefinition = wheel;

car.ContainedElement.Add(chassis_1);
car.ContainedElement.Add(body_1);

chassis.ContainedElement.Add(wheel_1);
chassis.ContainedElement.Add(wheel_2);
chassis.ContainedElement.Add(wheel_3);
chassis.ContainedElement.Add(wheel_4);
```

From this implicit structure it is possible to create an explicit tree. This is done by recursively iterating through the ElementDefintions, their contained ElementUsages and the ElementDefintions that these reference. This tree can be created starting at any ElementDefinition. The [[CDP4&reg; Data Model|CDP4 Data Model]] makes it possible to state that one ElementDefinition that is contained by an Iteration is the TopElement of that Iteration, also known as the root-node. From this root-node the complete explicit tree of a model can be generated.

An Iteration can also contain Options. Options make it possible to create design variances by explicitely stating that an ElementUsage that is contained by an ElementDefinition should be excluded from an Option. When an ElementUsage is excluded, it should be excluded when the explicit Option tree is created.

## NestedElementTreeGenerator

The [NestedElementTreeGenerator](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/Helpers/NestedElementTreeGenerator.cs) is used to create an explicit Option tree based on the ElementDefinitions, ElementUsages and Parameters contained in an iteration. The algorithm starts at the ElementDefinition that is the root node of an iteration and recursively iterates through the ElementUsages and referenced ElementDefinitions. These are translated into [NestedElement](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/NestedElement.cs) objects; the contained Parameters, ParameterOverrides and ParameterSubscriptions are translated into [NestedParameter](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4Common/AutoGenPoco/NestedParameter.cs) objects. The result is an explicit tree of NestedElements and NesterParamters where one NestedElement is marked as being the root. The root NestedElement is a translation of the ElementDefinition that is the TopElement of the Iteration.

---
<p align="center">[[« CDP4Common-CE Exceptions|Exceptions]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[CDP4Rules-CE Overview »|CDP4Rules-Overview]]</p>