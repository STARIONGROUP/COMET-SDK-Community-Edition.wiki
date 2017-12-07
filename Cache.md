## Introduction

Caching enables storage data in memory for rapid access. When the data is accessed again, applications can get the data from the cache instead retrieving it from the original source. This improves performance and scalability. The CDP4-SDK provides a caching mechanism for the [[POCO]]s. The cache may contains the contents of the `SiteDirectory` and multiple `EngineeringModel`s and `Iteration`s. One cache is corresponds to one data-source, e.g. the [CDP4 Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) or an [[Exchange File|Annex-C#json-exchange-file-format]].

## CDP4 Caching

The CDP4 cache is implemented using the [ConcurrentDictionary](https://docs.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentdictionary-2?view=netframework-4.7). The `ConcurrentDictionary` represents a thread-safe collection of key/value pairs that can be accessed by multiple threads concurrently.

```C#
ConcurrentDictionary<Tuple<Guid, Guid?>, Lazy<Thing>> cache
```
 
The `Key` of ConcurrentDictionary is a Tuple of `Guid`, the `Value` is a `Lazy<Thing>`.

## Notes on using the ConcurrentDictionary

To maintain performance of the `ConcurrentDictionary` it is important to limit the use of methods that **acquire** all locks on the `ConcurrentDictionary`. The following operations in the dictionary cause it to acquire **all the locks** and should be avoided:

* Count, IsEmpty properties
* Keys, Values properties (which create a snapshot of the dictionary keys/values)
* CopyTo (explicit ICollection implementation)
* Clear
* ToArray

These functionality provided by these methods can be implemented using alternative strategies: 

* Instead of `dictionary.Count()` use `dictionary.Skip(0).Count()`
* Instead of `Keys` and `Values` properties use a LINQ select like this: `dictionary.Select(item => item.Key)`