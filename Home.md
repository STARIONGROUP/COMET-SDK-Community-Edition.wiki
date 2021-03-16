## What is the COMET-SDK Community Edition

> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

COMET&reg; is the RHEA Group Concurrent Design Solution that allows a team of engineers to perform Concurrent Design. Concurrent Design is a methodology that is applied to the design of complex multidisciplinary systems. Concurrent Design is a design approach in which all design disciplines and stakeholders are brought together to create an integrated design in a collaborative way of working. COMET&reg; is used to collaboratively create a design that is shared by means of a central repository that is the single-source-of-truth. The COMET-SDK Community Edition is a software development toolkit that can be used to create Concurrent Design applications. The [COMET-WebServices-Community-Edition](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition/) and the [COMET-IME-Community-Edition](https://github.com/RHEAGROUP/COMET-IME-Community-Edition) are built on the COMET-SDK.

The COMET-SDK comprises 8 components:

  * CDP4Common
  * CDP4Rules
  * CDP4RequirementsVerification
  * CDP4JsonSerializer
  * CDP4Dal
  * CDP4JsonFileDal
  * CDP4ServicesDal
  * CDP4WspDal

### ECSS-E-TM-10-25A

The COMET-SDK is an implementation of the [[COMET Data Model]] which extends the [[ECSS-E-TM-10-25A|http://ecss.nl/hbstms/ecss-e-tm-10-25a-engineering-design-model-data-exchange-cdf-20-october-2010/]], including [[Annex A|ECSS E TM 10 25A Annex A]] and [[Annex C]]. ECSS-E-TM-10-25A is a Technical Memorandum under the E-10 System engineering branch in the [[ECSS|http://ecss.nl/]] series of standards, handbooks and technical memoranda. ECSS-E-TM-10-25 facilitates and promotes common data definitions and exchange among organisations, which are interested to collaborate on concurrent design, sharing analysis and design outputs and related reviews. This comprises a system decomposition up to equipment level and related standard lists of parameters and disciplines. Further it provides the starting point of the space system life cycle defining the parameter sets required to cover all project phases, although the present Technical Memorandum only addresses Phases 0, A and B1.

###  License

The libraries contained in the COMET-SDK Community Edition are provided to the community under the GNU Lesser General Public License. Because we make the software available with the [[LGPL|https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/master/COPYING.LESSER]], it can be used in both open source and proprietary software without being required to release the source code of your own components.

## Documentation

[[Documentation]]

## Community

  - [[COMET tag|https://stackoverflow.com/questions/tagged/COMET]] on Stack Overflow for question / answers
  - [[CDP3 Youtube introduction | https://www.youtube.com/watch?v=cV8y-H23mUQ&t=31s]] for an introduction to CDP3
  - [[Concurrent Design at ESA | https://www.youtube.com/watch?v=RkKtHclOf68]] Massimo Bandecchi speaks about the work being done in ESA's Concurrent Design Facility (CDF).

## Nuget

The SDK contains multiple libraries that are each packaged as a nuget and avaialble from [nuget.org](https://www.nuget.org/packages?q=cdp4).

Package | Link
--------|--------
CDP4Common | [![NuGet Badge](https://buildstats.info/nuget/CDP4Common-CE)](https://buildstats.info/nuget/CDP4Common-CE)
CDP4Rules | [![NuGet Badge](https://buildstats.info/nuget/CDP4Rules-CE)](https://buildstats.info/nuget/CDP4Rules-CE)
CDP4RequirementsVerification | [![NuGet Badge](https://buildstats.info/nuget/CDP4Rules-CE)](https://buildstats.info/nuget/CDP4RequirementsVerification-CE)
CDP4JsonSerializer | [![NuGet Badge](https://buildstats.info/nuget/CDP4JsonSerializer-CE)](https://buildstats.info/nuget/CDP4JsonSerializer-CE)
CDP4Dal | [![NuGet Badge](https://buildstats.info/nuget/CDP4Dal-CE)](https://buildstats.info/nuget/CDP4Dal-CE)
CDP4JsonFileDal | [![NuGet Badge](https://buildstats.info/nuget/CDP4JsonFileDal-CE)](https://buildstats.info/nuget/CDP4JsonFileDal-CE)
CDP4ServicesDal | [![NuGet Badge](https://buildstats.info/nuget/CDP4ServicesDal-CE)](https://buildstats.info/nuget/CDP4ServicesDal-CE)
CDP4WspDal | [![NuGet Badge](https://buildstats.info/nuget/CDP4WspDal-CE)](https://buildstats.info/nuget/COMETWspDal-CE)

## Build status

AppVeyor is used to build and test the C# COMET-SDK

Branch | Build Status
------- | :------------
Master |  [![Build status](https://ci.appveyor.com/api/projects/status/393r6isv68rlpr51/branch/master?svg=true)](https://ci.appveyor.com/project/rheagroup/cdp4-sdk-community-edition/branch/master)
Development |  [![Build status](https://ci.appveyor.com/api/projects/status/393r6isv68rlpr51/branch/development?svg=true)](https://ci.appveyor.com/project/rheagroup/cdp4-sdk-community-edition/branch/development)

[![Build history](https://buildstats.info/appveyor/chart/rheagroup/cdp4-sdk-community-edition)](https://ci.appveyor.com/project/rheagroup/cdp4-sdk-community-edition/history)

## SonarQube Status:
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=alert_status)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=security_rating)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)

[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=coverage)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=duplicated_lines_density)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)

[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=bugs)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=ncloc)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=sqale_index)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_CDP4-SDK-Community-Edition&metric=vulnerabilities)](https://sonarcloud.io/dashboard?id=RHEAGROUP_CDP4-SDK-Community-Edition)

## Other Links

* [[RHEA Group|https://www.rheagroup.com/cdp]]
* [[ECSS-E-TM-10-25 on Wikipedia|https://en.wikipedia.org/wiki/ECSS-E-TM-10-25A]]
* [[ESA CDF|http://www.esa.int/Our_Activities/Space_Engineering_Technology/CDF]]