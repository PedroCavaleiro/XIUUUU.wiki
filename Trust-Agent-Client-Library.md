A simple library that contains all the methods to connect to the Trust Agent.
All the complex operations are handled by this library so there's no need to perform nothing complicated on the program.

## Table of Contents

* [TAClientLib Initialization](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Initialization)
* [TAClientLib - Handle all Events](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Handle-all-Events)
* [Connecting to the Trust Agent Server](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Connecting-to-the-Trust-Agent-Server)
* [Requesting the entities connected to the Trust Agent](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Requesting-the-entities-connected-to-the-Trust-Agent)
* [Initializing a Key Negotiation](https://github.com/PedroCavaleiro/XIUUUU/wiki/TAClientLib---Initializing-a-Key-Negotiation)

## Requirements

* .NET Core 2
* Network Connection (to communicate with the server

## Known bugs

There are currently no known bugs, but the library wasn't fully tested.
The entity retrieval and the key negotiation are working properly as are the events.
All the exceptions have been tested and none was thrown unintentionally.

Any bugs found please report them in the issues section of this repository.

## Testing

* This library was tested using the fully functional Trust Agent Server
* This library was implemented to run a small program that did not handle all events nor exceptions, only handled the `Connected`, `Kicked`, `Entity`, `EntityListReceived` and `KeyReceived` events. The methods `AttemptConnect`, `RequestConnectedEntities`, `RequestKey` were tested
* The Trust Agent Server was running on a macOS Mojave (10.14.1)
* The library was tested on macOS Mojave (10.14.1) and Windows 10 (b1809)