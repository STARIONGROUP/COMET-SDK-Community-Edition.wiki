## Overview

The CDP4JsonSerializer supports the serialization of a C# object and is performance optimized for [[DTO]] objects and the [[Classless-DTO]]. The CDP4JsonSerializer supports both serialization to a `stream` and a to `string`.

The following snippet demonstrates how to serialize a [[POCO]] to a `Stream`

```C#
var metadataprovider = new MetaDataProvider();
var serializer = new Cdp4JsonSerializer(this.metadataprovider, new Version(1, 1, 0));

var siteDirectory = new CDP4Common.SiteDirectoryData.SiteDirectory();
var person = new CDP4Common.SiteDirectoryData.Person();
siteDirectory.person.Add(person);

using (var stream = new MemoryStream())
{
    serializer.SerializeToStream(siteDirectory, stream, true);
}
```

The following code snippet demonstrates how to serialize a [[DTO]] to a `Stream`

```C#
var metadataprovider = new MetaDataProvider();
var serializer = new Cdp4JsonSerializer(this.metadataprovider, new Version(1, 1, 0));

var siteDirectory = new CDP4Common.DTO.SiteDirectory();
using (var stream = new MemoryStream())
{
    serializer.SerializeToStream(siteDirectory, stream);
}
```

The following snippet demonstrates how to serialize a [[POCO]] to a `string`

```C#
var metadataprovider = new MetaDataProvider();
var serializer = new Cdp4JsonSerializer(this.metadataprovider, new Version(1, 1, 0));

var siteDirectory = new CDP4Common.SiteDirectoryData.SiteDirectory();
var person = new CDP4Common.SiteDirectoryData.Person();
siteDirectory.person.Add(person);

var json = serializer.SerializeToStream(siteDirectory, true);
```

## CDP4-COMET Optimized Serialization 

The [system.text.json](https://www.nuget.org/packages/System.Text.Json) library provides means to customize and control how objects are serialized. The `JsonSerializer` is used for serialization, where dedicated `JsonConverter<T>` implementations are used for serializing [[DTO]], [[Enumeration]] and the [[Classless-DTO]] instances.

### ThingSerializer

The [ThingSerializer](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ThingSerializer.cs) derives from the `JsonConverter<T>`. The `Write` method is overriden to only serialize those classes and properties that are to be included according to the specified CDP `Version`. The static [SerializerProvider](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/AutoGenDtoSerializer/SerializerProvider.cs) implements the `SerializeThing` extension method that writes a DTO to the `Utf8JsonWriter` using the `IThingSerializer` that corresponds to the [[DTO]] that is to be serialized.

### ClasslessDtoSerializer

The [ClasslessDtoSerializer](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ClasslessDtoSerializer.cs) derives from the `JsonConverter<T>`. The `Write` method is overriden to only serialize those classes and properties that are to be included according to the specified CDP `Version`. The static [SerializerProvider](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/AutoGenDtoSerializer/SerializerProvider.cs) implements the `SerializeThing` extension method writes a [[Classless-DTO]] to the `Utf8JsonWriter` using the `IThingSerializer` that corresponds to the _ClassKind_ of the content of the [[Classless-DTO]] that is to be serialized.