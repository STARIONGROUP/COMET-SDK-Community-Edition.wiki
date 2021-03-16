> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Overview

The CDP4JsonSerializer supports the deserialization of a C# object and is performance optimized for [[DTO]] objects and the [[Classless-DTO]]. The following snippet demonstrates how to deserialize a JSON `Stream` to an `IEnumerable<Thing>`.

```C#
// assume a json stream is coming from a web resource
var metadataprovider = new MetaDataProvider();
var serializer = new Cdp4JsonSerializer(this.metadataprovider, new Version(1, 1, 0));
var dtos = serializer.Deserialize(stream);
```

## COMET&reg; Optimized Deserialization 

The [Json.NET](https://www.newtonsoft.com/json) library provides means to customize and control how objects are deserialized. The [JsonSerializer](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonSerializer.htm) is used for deserialization, using the [JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm) for optimized [[DTO]] and [[Classless-DTO]] deserialization.

### ThingSerializer

The [ThingSerializer](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ThingSerializer.cs) derives from the [JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm). The `ReadJson` method and and `CanConvert` are overriden to deserialize to a [[DTO]]. The static [DtoFactory](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/AutoGenDtoDeserializer/DtoFactory.cs) implements the `ToDto` extension method that _converts_ a [JObject](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JObject.htm) to a [[DTO]] using the any of the `*MapResolver` static classes.

### ClasslessDtoSerializer

The [ClasslessDtoSerializer](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ClasslessDtoSerializer.cs) derives from the [JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm). The `ReadJson` method and and `CanConvert` are overriden to deserialize to a [[Classless-DTO]].