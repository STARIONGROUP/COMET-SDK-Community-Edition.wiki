We welcome contributions to the CDP4-SDK Codebase, Please read the [Contribution](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/blob/development/.github/CONTRIBUTING.md) Guidelines. These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used as source repository, for ticketing to report [issues](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition/issues) as well as for [[documentation|Documentation]]. The [RHEA](https://www.rheagroup.com/) core team members also make use of a RHEA internal [Phabricator](https://phacility.com/) instance. We use Phabricator pre-commit code review called [differential](https://phacility.com/phabricator/differential), but we are happy to use GitHub PR's and associated Code Reviews to collaborate with the wider community.

## IDE

The core development team of the CDP4-SDK makes use of **Visual Studio 2019**, the community edition can be downloaded [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16). We make use of [Jetbrains Resharper Ultimate](https://www.jetbrains.com/dotnet/) to make our developer lives easier.
The solution contains a .DotSettings file that contains the core developer team's preferred Resharper code styles and formats.

In order to get started with CDP4-SDK development, [download VS2019](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16) and open the .sln file to load all the projects.

## Continous Integration

[AppVeyor](https://www.appveyor.com/) is used to build and test the solution. A build is started for every commit to the Development and Master branch, but also for every new branch that is pushed to origin.

Branch | Build Status
------- | :------------
Master |  [![Build Status](https://ci.appveyor.com/api/projects/status/0u3qa0lt0l3phwn6/branch/master?svg=true)](https://ci.appveyor.com/api/projects/status/0u3qa0lt0l3phwn6)
Development |  [![Build Status](https://ci.appveyor.com/api/projects/status/0u3qa0lt0l3phwn6/branch/development?svg=true)](https://ci.appveyor.com/api/projects/status/0u3qa0lt0l3phwn6)

[![Build history](https://buildstats.info/appveyor/chart/samatrhea/cdp4-sdk-community-edition)](https://ci.appveyor.com/project/samatrhea/cdp4-sdk-community-edition/history)