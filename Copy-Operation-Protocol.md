# Introduction

The copy operation is a CDP4 extension of the [ECSS-E-TM-10-25A Annexe C](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/wiki/Annex-C) which defines the **create**, **update** and **delete** operations.

Here after is defined in more details the copy operation.

# JSON REST API Extension

```
{
  "_delete", [],
  "_update": [],
  "_create": [],
  "_copy": [
    {
      "source": {
        "thing": {
          "iid": "fe9295c5-af99-494e-86ff-e715837806ae",
          "type": "ElementDefinition" 
        },
        "topContainer": {
          "iid": "9ec982e4-ef72-4953-aa85-b158a95d8d56",
          "type": "EngineeringModel"
        },
        "iterationId": "e163c5ad-f32b-4387-b805-f4b34600bc2c"
      },
      "target": {
        "container": {
	  "iid": "e163c5ad-f32b-4387-b805-f4b34600bc2c",
	  "type": "Iteration"
	},
	"topContainer": {
	  "iid": "9ec982e4-ef72-4953-aa85-b158a95d8d56",
	  "type": "EngineeringModel"
	},
	"iterationId": "e163c5ad-f32b-4387-b805-f4b34600bc2c"	
      },
      "options": {
	"copyKind": "Deep",
	"keepValues": true,
	"keepOwner": true
      },
      "activeOwner" : "0e92edde-fdff-41db-9b1d-f2e484f12535"
    }    
  ]
}
```

1. **Source**

The source specifies the object to be copied. The source object is defined as the object's type and identifier along with its top-container information and optionnally the iteration identifier if the data is contained by an iteration.

2. **Target**

The target specifies the target container in which the object will be copied. The target is defined by the target container type and identifier along with its top-container information and optionnally the iteration identifier if the data is contained by an iteration.

3. **Options**

* copyKind: (Deep|Shallow) specifies whether the whole containment hierarchy shall be copied in the target (Deep), or just the object without its containment (Shallow)
* keepValues?: (true, false) specifies whether the values shall be kept if **Parameter**, **ParameterOverride** or **ParameterSubscription** are copied 
* keepOwner?: (true|false) specifies whether the owner are kept when applicable.

4. **Active owner**

This option just specifies the identifier of the domain responsible for the operation and is used if ownership of copied object are changed when applicable

**NOTE: ** 

* Option and State-dependency of parameters are only kept when copying an object in the same iteration. They are otherwise dropped.
* Categories shall be discarded during the copy operation if the category are not available in the targetted engineering-model

