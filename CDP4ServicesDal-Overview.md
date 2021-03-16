> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The **CDP4ServicesDal** library is a C# library that provides an implementation of [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]], the JSON REST API. The purpose of the **CDP4ServicesDal** is to communicate with the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). The JSON REST API is based on HTTP and makes use of GET and POST requests. 

The [[COMET Data Model]] includes more classes than the [[ECSS-E-TM-10-25A|ECSS-E-TM-10-25A-Annex-A]] meta model. These extra concepts can be included in the communication with the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition), this is facilitated by the **CDP4ServicesDal**. The **CDP4ServicesDal** is only compatible with the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) and not with a standard implementation of [[ECSS-E-TM-10-25A|ECSS-E-TM-10-25A-Annex-A]] and [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]].

The **CDP4ServicesDal** library is a very light weight library, it exposes only one class:
  - [CdpServicesDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4ServicesDal/CdpServicesDal.cs): The class used to perform GET and POST requests on the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). It implements the IDal interface and extends the abstract [[Dal]] super class.
  - **CDP4ServicesDal** library supports the [[COMET-Data-Model#ECSS-E-TM-10-25A-Annex-A-Extensions|E-TM-10-25 Annex A Extensions] and [[E-TM-10-25 Annex C Extensions|Annex-C-Extensions]]

## CDP Version and HTTP Headers

### HTTP Headers

The **CDP4ServicesDal** should only be used to communicate with an instance of the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). The COMET&reg; Web Services always include COMET&reg; specific [[HTTP headers|Annex-C-Extensions#HTTP-Headers]]. If these headers are missing, then the DAL is used to communicate with a plain E-TM-10-25 data source. If that is the case, the **CDP4ServicesDal** should not be used. Use the [[CDP4WspDal|CDP4WspDal Overview]] instead. A [HeaderException](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4ServicesDal/Headers.cs) will be thrown if the expected HTTP Headers are missing from the response.

### DalExport

The [CdpServicesDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4ServicesDal/CdpServicesDal.cs) class is decorated with the [[DalExportAttribute]].  This allows it to be dynamicaly loaded using the [Managed Extensibility Framework](https://docs.microsoft.com/en-us/dotnet/framework/mef/) (MEF).

## HttpClient

The [CdpServicesDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4ServicesDal/CdpServicesDal.cs) is a wrapper around the the C# [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.110).aspx). It takes care of all the nitty gritty details of the [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]]. It uses the [Cdp4JsonSerializer](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/Cdp4JsonSerializer.cs) to handle the deserialization of the [[DTO]] objects that are returned from the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) and the serialization of [[Classless DTO|Classless-DTO]].

For each GET or POST request a `Token` is generated. This token is used to identify the request and responses that are being sent to the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). The `Token` is used in [NLog](http://nlog-project.org/) statements in order to be able to use these logs for debugging purposes.