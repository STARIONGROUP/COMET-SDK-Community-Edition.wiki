> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The **CDP4JsonFileDal** library is a C# library that provides an implementation of [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-exchange-file-format]], the JSON Exchange File Format. The purpose of the **CDP4JsonFileDal** is to read the content of a JSON Exchange File, or write a _complete_ instance of the [[COMET Data Model]] to such a JSON Exchange File.

The **CDP4JsonFileDal** library is a very light weight library, it exposes only one class:
  - [JsonFileDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonFileDal/JsonFileDal.cs): The class is used to read from and export to a JSON Exchange File.

## DalExport

The [JsonFileDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonFileDal/JsonFileDal.cs) class is decorated with the [[DalExportAttribute]]. This allows it to be dynamicaly loaded using the [Managed Extensibility Framework](https://docs.microsoft.com/en-us/dotnet/framework/mef/) (MEF).

## Open, Read and Write

The [JsonFileDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonFileDal/JsonFileDal.cs) can be used to export a multiple Engineering Models, including the required reference data and SiteDirectory data that is required to load these EngineeringModels using either the [COMET-IME](https://ocdt.esa.int/projects/ocdt/issues) or the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). Equally, it can be used to read the content of a JSON Exchange File. However, it cannot be used as a stand-alone _server_ to update the content. It's primary purpose is to facility the exchange of models between organizations based on a file format.