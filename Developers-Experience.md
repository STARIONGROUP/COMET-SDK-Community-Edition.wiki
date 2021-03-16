> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

We welcome contributions to the COMET-SDK Codebase, Please read the [Contribution](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/blob/development/.github/CONTRIBUTING.md) Guidelines. These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used as source repository, for ticketing to report [issues](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/issues) as well as for [[documentation|Documentation]], to plan work in sprints and to perform Code Reviews using GitHub PR's.

## IDE

The core development team of the COMET-SDK makes use of **Visual Studio 2019**, the community edition can be downloaded [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16). We make use of [Jetbrains Resharper Ultimate](https://www.jetbrains.com/dotnet/) to make our developer lives easier.
The solution contains a .DotSettings file that contains the core developer team's preferred Resharper code styles and formats.

In order to get started with COMET-SDK development, [download VS2019](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16) and open the .sln file to load all the projects.

## Continous Integration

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