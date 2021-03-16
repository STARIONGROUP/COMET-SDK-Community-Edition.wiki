> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The **CDP4WspDal** library is a C# library that provides an implementation of [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]], the JSON REST API. The purpose of the **CDP4WspDal** is to communicate with any implementation of the [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]]. This includes the the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) and the [ESA OCDT WSP](https://ocdt.esa.int). The JSON REST API is based on HTTP and makes use of GET and POST requests. 

> The ESA OCDT WSP is so-called ESA Community Software and is only available to organizations that reside in ESA member states.

The **CDP4WspDal** library is a very light weight library, it exposes only one class:
  - [CDP4WspDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4WspDal/WSPDal.cs): The class used to perform GET and POST requests on the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). It implements the IDal interface and extends the abstract [[Dal]] super class.
  - **CDP4WspDal** library does **NOT** support the [[COMET-Data-Model#ECSS-E-TM-10-25A-Annex-A-Extensions|E-TM-10-25 Annex A Extensions] and [[E-TM-10-25 Annex C Extensions|Annex-C-Extensions]].

## DalExport

The [CDP4WspDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4WspDal/WSPDal.cs) class is decorated with the [[DalExportAttribute]].  This allows it to be dynamicaly loaded using the [Managed Extensibility Framework](https://docs.microsoft.com/en-us/dotnet/framework/mef/) (MEF).

## HttpClient

The [CDP4WspDal](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4WspDal/WSPDal.cs) is a wrapper around the the C# [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.110).aspx). It takes care of all the nitty gritty details of the [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-rest-api]]. It uses the [Cdp4JsonSerializer](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/CDP4JsonSerializer/Cdp4JsonSerializer.cs) to handle the deserialization of the [[DTO]] objects that are returned from the [COMET&reg; Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) and the serialization of [[Classless DTO|Classless-DTO]].

For each GET or POST request a `Token` is generated. This token is used to identify the request and responses that are being sent to the [COMET&reg;Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). The `Token` is used in [NLog](http://nlog-project.org/) statements in order to be able to use these logs for debugging purposes.