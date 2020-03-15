## Introduction

The **CDP4ServicesDal** library is a C# library that provides an implementation of [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]], the JSON REST API. The purpose of the **CDP4ServicesDal** is to communicate with the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). The JSON REST API is based on HTTP and makes use of GET and POST requests. 

The [[CDP4 Data Model]] includes more classes than the [[ECSS-E-TM-10-25A|ECSS-E-TM-10-25A-Annex-A]] meta model. These extra concepts can be included in the communication with the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition), this is facilitated by the **CDP4ServicesDal**. The **CDP4ServicesDal** is only compatible with the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) and not with a standard implementation of [[ECSS-E-TM-10-25A|ECSS-E-TM-10-25A-Annex-A]] and [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]].

The **CDP4ServicesDal** library is a very light weight library, it exposes only one class:
  - [CdpServicesDal](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4ServicesDal/CdpServicesDal.cs): The class used to perform GET and POST requests on the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). It implements the IDal interface and extends the abstract [[Dal]] super class.

## CDP Version and HTTP Headers

### HTTP Headers

The [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) are able to include or exclude the [[CDP4 Data Model]] classes in the response of a GET or POST request. HTTTP headers are used to communicate to the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) that the client supports CDP4&reg; concepts and what [[version|Meta-Data#cdp-version]] is supported. The `Accept-CDP` HTTP header is used to let the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) know that CDP4&reg; extensions are accepted by the client that is making the GET or POST requests.

A response from the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) will always contain the following HTTP Headers:

  - CDP4-Server: The header that is used to communicate the version of the server that is being used
  - CDP4-Common: The header that specifies the version of the CDP4Common library that is being used
  - Content-Type: The header that specifies the ECCS-E-TM-10-25 protocol and it's version

> The CDP4&reg; HTTP headers must be present in the response, if they are not present this means the **CDP4ServicesDal** is used to communicate with a server that is not an instance of the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). If that is the case, the **CDP4ServicesDal** should not be used. Use the [[CDP4WspDal|CDP4WspDal Overview]] instead. A [HeaderException](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4ServicesDal/Headers.cs) will be thrown if the expected HTTP Headers are missing from the response.

### DalExport

The [CdpServicesDal](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4ServicesDal/CdpServicesDal.cs) class is decorated with the [[DalExportAttribute]].  This allows it to be dynamicaly loaded using the [Managed Extensibility Framework](https://docs.microsoft.com/en-us/dotnet/framework/mef/) (MEF).

## HttpClient

The [CdpServicesDal](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4ServicesDal/CdpServicesDal.cs) is a wrapper around the the C# [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.110).aspx). It takes care of all the nitty gritty details of the [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]]. It uses the [Cdp4JsonSerializer](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/master/CDP4JsonSerializer/Cdp4JsonSerializer.cs) to handle the deserialization of the [[DTO]] objects that are returned from the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition) and the serialization of [[Classless DTO|Classless-DTO]].

For each GET or POST request a `Token` is generated. This token is used to identify the request and responses that are being sent to the [CDP4&reg; Web Services](https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition). The `Token` is used in [NLog](http://nlog-project.org/) statements in order to be able to use these logs for debugging purposes.