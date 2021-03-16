> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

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

## COMET&reg; Optimized Serialization 

The [Json.NET](https://www.newtonsoft.com/json) library provides means to customize and control how objects are serialized. The [JsonSerializer](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonSerializer.htm) is used for serialization, using the [JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm) for optimized [[DTO]] and [[Classless-DTO]] serialization.

### ThingSerializer

The [ThingSerializer](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ThingSerializer.cs) derives from the [JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm). The `WriteJson` method is overriden to only serialize those classes and properties that are to be included according to the specified CDP `Version`. The static [SerializerProvider](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/AutoGenDtoSerializer/SerializerProvider.cs) implements the `ToJsonObject` extension method that _converts_ a [[DTO]] to a [JObject](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JObject.htm) using the `IThingSerializer` that corresponds to the [[DTO]] that is to be serialized.

### ClasslessDtoSerializer

The [ClasslessDtoSerializer](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/JsonConverter/ClasslessDtoSerializer.cs) derives from the [JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm). The `WriteJson` method is overriden to only serialize those classes and properties that are to be included according to the specified CDP `Version`. The static [SerializerProvider](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/AutoGenDtoSerializer/SerializerProvider.cs) implements the `ToJsonObject` extension method that _converts_ a [[Classless-DTO]] to a [JObject](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JObject.htm) using the `IThingSerializer` that corresponds to the _ClassKind_ of the content of the [[Classless-DTO]] that is to be serialized.