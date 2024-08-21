## Overview

The CDP4Dal library is a library that provides the basis to implement the user side of the ECSS-E-TM-10-25A Annex C interface. The CDP4Dal library contains the [[Assembler|https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Dal/Assembler.cs]] that is used to create a fully dereferenced object graph, a [[message bus|https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Dal/CDPMessageBus.cs]] to send messages for consumption in applications that implement the MVVM design pattern as well as the [[Session|https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/CDP4Dal/Session.cs]] class that manages a connection to a datasource.

The following concepts are the core of the CDP4Dal library

1. [[Session]]
1. [[Transactions and Operations]]
1. [[Assembler]]
1. [[CDPMessageBus]]
1. [[Dal]]
1. [[DalExportAttribute]]