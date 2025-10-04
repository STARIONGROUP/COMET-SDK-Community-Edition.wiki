## Overview

The CDP4JsonSerializer supports the deserialization of a C# object and is performance optimized for [[DTO]] objects and the [[Classless-DTO]]. The following snippet demonstrates how to deserialize a JSON `Stream` to an `IEnumerable<Thing>`.

```C#
// assume a json stream is coming from a web resource
var metadataprovider = new MetaDataProvider();
var serializer = new Cdp4JsonSerializer(this.metadataprovider, new Version(1, 1, 0));
var dtos = serializer.Deserialize(stream);
```

## CDP4-COMET Optimized Deserialization 

The [system.text.json](https://www.nuget.org/packages/System.Text.Json) library provides means to customize and control how objects are deserialized.

### ThingSerializer

The [ThingSerializer](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ThingSerializer.cs) derives from `JsonConverter<T>`. The `Read` method and and `CanConvert` are overriden to deserialize to a [[DTO]]. The static [DtoFactory](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/AutoGenDtoDeserializer/DtoFactory.cs) implements the `ToDto` extension method that _converts_ a `JsonElement` to a [[DTO]] using the any of the `*Resolver` static classes.

### ClasslessDtoSerializer

The [ClasslessDtoSerializer](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ClasslessDtoSerializer.cs) derives from `JsonConverter<T>`. The `Read` method and and `CanConvert` are overriden to deserialize to a [[Classless-DTO]].