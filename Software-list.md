A list of third-party libraries and clients for the Signal messenger.


## Libraries

Software that is intended to be used as a base for clients.

### Official 

#### libsignal-protocol 
- https://github.com/signalapp/libsignal-protocol-c
- https://github.com/signalapp/libsignal-protocol-java
- https://github.com/signalapp/libsignal-protocol-javascript

#### libsignal-service 
https://github.com/signalapp/libsignal-service-java

#### libsignal-client
https://github.com/signalapp/libsignal-client    
"Platform-agnostic APIs useful for Signal client apps"  
"This repository is used by the Signal client apps (Android, iOS, and Desktop). Use outside of Signal is unsupported."  

#### Notes on the official libraries
"Protocol" libraries implement only the signal protocol, including the double-ratchet encryption algorithm. They are more low-level than the "service" libraries, which have additional functionality and can communicate with actual [signal servers](https://github.com/signalapp/Signal-Server).  
See also: [official documentation](https://signal.org/docs/) for the description of the protocol.

Currently the official libraries are being consolidated in [libsignal-client](#libsignal-client), see https://github.com/signalapp/libsignal-client/issues/152#issuecomment-767799313.

Some discussion of the new libraries architecture:
> ".. we went with a three-layer system for libsignal-client, where the “top” layer is the Java, Swift, and TypeScript interfaces; the “bottom” layer is the Rust implementation; and the “middle” layer defines “bridge” functions in Rust that can be called from the top layer."  
	https://community.signalusers.org/t/libsignal-client/28889/6

### libsignal-service-java (fork)
https://github.com/Turasa/libsignal-service-java  
"This fork allows using the Signal servers without GCM and provides provisioning, i.e. linking devices, and some bugfixes."  
Used by: [signal-cli](#signal-cli), [signald](#signald).  

### signal-cli
https://github.com/AsamK/signal-cli/  
"signal-cli provides a commandline and dbus interface for signalapp/libsignal-service-java"  
Uses [libsignal-service-java (fork)](#libsignal-service-java-fork).  
[Feature matrix](https://github.com/AsamK/signal-cli/wiki/Feature-Matrix) (wiki, WIP)   
#### Clients and bindings
Partial list of tools using signal-cli is on [its wiki](https://github.com/AsamK/signal-cli/wiki).   
Some others:  
- https://github.com/kbin76/signal-cli-python-api
- https://github.com/bbernhard/signal-cli-rest-api

### signald
https://gitlab.com/signald/signald  
"signald is a daemon that facilitates communication over Signal"  
Uses [libsignal-service-java (fork)](#libsignal-service-java-fork).  
Uses unix sockets to communicate with the daemon, rather than dbus like [signal-cli](#signal-cli).   
Author's post about starting the project: https://finn.io/2018/09/27/Signald/  
#### Language bindings 
- pysignald  
	https://pypi.org/project/pysignald/  
	Third-party library, python bindings for signald.  
- signald-go  
	https://gitlab.com/signald/signald-go  
	Go library for signald  
#### CLI
https://signald.org/signaldctl/
#### Clients
See project's [README](https://gitlab.com/signald/signald/-/blob/main/README.md#Clients)

### signal-golang/textsecure
https://github.com/signal-golang/textsecure  
"TextSecure library and command line test client for Go"  
A rewrite of signal protocol and service libraries in Go.  
Used by: [axolotl](#axolotl)  

### libsignal-rs
https://github.com/Michael-F-Bryan/libsignal-protocol-rs  
"A Rust interface to the Signal Protocol."  

https://github.com/Michael-F-Bryan/libsignal-service-rs  
"A Rust version of the libsignal-service-java library for communicating with Signal servers."  

https://github.com/whisperfish/presage  
"A high-level library to write a client for the Signal Messenger written in Rust. Comes with a CLI to test everything."  
"This intends to be a high-level library to build bot and clients for Signal using libsignal-service-rs and libsignal-protocol-rs."  

These libraries now mostly duplicate the official [libsignal-client](#libsignal-client) (see [discussion](https://community.signalusers.org/t/lets-join-forces-deduplicating-ios-android-node-code-into-libsignal-client/31667)):  
> "libsignal-protocol-rs was finished a few weeks before Signal launched their signal-client replacement."   
	https://github.com/Michael-F-Bryan/libsignal-service-rs/issues/72#issuecomment-817810483  

### axc
https://github.com/gkdr/axc  
"Client lib for libsignal-protocol-c. Implements the necessary interfaces using gcrypt and SQLite."  


### Others

#### libsignal-service-dotnet
https://github.com/signal-csharp/libsignal-service-dotnet  
"An unofficial .NET Standard library for communicating via Signal."  
Used by: [Signal-Windows](#signal-csharpsignal-windows).  

#### libsignal-node
https://github.com/ForstaLabs/libsignal-node  
"Signal protocol implementation for Node.js based on libsignal-protocol-javascript."  

#### libsignal-service-javascript
https://github.com/throneless-tech/libsignal-service-javascript  
"A javascript library for basic interaction with the Signal messaging service, adapted from Signal-Desktop."  

#### libsignal-protocol-javascript (fork) [deprecated]
https://github.com/elsehow/signal-protocol  
"This repository is forked from WhisperSystem's own libsignal-protocol-javascript by @liliakai, modified to support node and the browser."  
"THIS MODULE IS DEPRICATED"  

#### signal4j
https://github.com/Turakar/signal4j  
"A facade to make using the libsignal-service easy "  



## Dedicated clients 
End-user interfaces for signal. 

### Signal-Android
https://github.com/signalapp/Signal-Android  
Uses: [libsignal-service-java](#libsignal-service), [libsignal-client](#libsignal-client)  

### Signal-iOS
https://github.com/signalapp/Signal-iOS  
Uses: [libsignal-client](#libsignal-client) and (used to?) [libsignal-protocol-c](#libsignal-protocol)  

### Signal-Desktop
https://github.com/signalapp/Signal-Desktop/  
"Signal Desktop is an Electron application that links with Signal on Android or iOS."  
Uses: [libsignal-client](#libsignal-client) and (used to?) [libsignal-protocol-javascript](#libsignal-protocol)  
Official builds provided for: Windows, Mac and debian-based Linux (x64 processor).   
"To use the Signal desktop app, Signal must first be installed on your phone."  


### axolotl
https://github.com/nanu-c/axolotl  
"Axolotl is a complete cross-platform Signal client, compatible with the Ubuntu Phone and more."  
"It is built upon the go [textsecure package](#signal-golangtextsecure) and a Vue frontend that runs in an electron/qml WebEngineView container."  

### whisperfish 
https://gitlab.com/whisperfish/whisperfish  
"Signal client for Sailfish OS"  
[Features](https://gitlab.com/whisperfish/whisperfish/-/wikis/home#notably-unimplemented-features)  

### signal-csharp/Signal-Windows
https://github.com/signal-csharp/Signal-Windows/  
"Unofficial Signal client for the Universal Windows Platform"  

### Pyre-Qt
https://git.callpipe.com/pyre/pyre-qt  
"Pyre-Qt is a desktop GUI for signald, an unofficial Signal daemon."  
Uses: [signald](#signald)  

### TUI / terminal clients

#### scli
https://github.com/isamert/scli  
"scli is a simple terminal user interface for Signal. It uses [signal-cli](#signal-cli) and urwid."  

#### siggo
https://github.com/derricw/siggo  
"A terminal gui for signal-cli, written in Go."  
Uses: [signal-cli](#signal-cli)  

#### gurk
https://github.com/boxdot/gurk-rs  
"Signal Messenger client for terminal"  
Uses: ~~[signal-cli](#signal-cli)~~ → [presage](#libsignal-rs)  

#### signal-curses
https://github.com/jwoglom/signal-curses  
Uses: [signal-cli](#signal-cli)  

## Bridges
Connections to multi-protocol interfaces (aka "gateways") that can be used in many clients / front-ends / chat programs.

### matrix
#### mautrix-signal
https://github.com/tulir/mautrix-signal/  
"A Matrix-Signal puppeting bridge"   
Uses: [signald](#signald)  
[Features & roadmap](https://github.com/tulir/mautrix-signal/blob/master/ROADMAP.md)  
#### older projects
- https://github.com/turt2live/matrix-wishlist
- https://github.com/matrix-hacks/matrix-puppet-signal
- through [matrix `libpurple` plugin](https://github.com/matrix-org/purple-matrix) 

### libpurple
#### libpurple-signald
https://github.com/hoehermann/libpurple-signald  
"A libpurple/Pidgin plugin for signald (signal, formerly textsecure)."  
Uses: [signald](#signald)  
#### purple-signal
https://github.com/hoehermann/purple-signal  
"A libpurple/Pidgin plugin for signal (formerly textsecure). Using modified parts of [signal-cli](#signal-cli)"  

### XMPP / jabber
#### slidge
https://gitlab.com/nicocool84/slidge/  
"Pythonic XMPP gateways"  
#### spectrum2_signald
https://gitlab.com/nicocool84/spectrum2_signald/  
"An XMPP/signal gateway."  
"WARNING: I have stopped working on this project and instead concentrated my efforts on [slidge](#slidge)"  
#### Protocol only
The signal _protocol_ is implemented in the official [XMPP extension (OMEMO)](#xmpp-extension-for-axolotl-protocol-omemo). It does not talk to the signal network.
#### See also
- [Feature request](https://github.com/AsamK/signal-cli/issues/42) for [signal-cli](#signal-cli).

### IRC
- [Feature request](https://github.com/signalapp/Signal-Desktop/issues/3456) on [signal-desktop](#signal-desktop) issue tracker.
#### Bitlbee
[BitlBee](https://www.bitlbee.org) gateway allows to connect any pidgin / libpurple plugin to IRC.  
Bridging with signal is possible through the [libpurple-signald](#libpurple-signald).  
See [this blog post](https://blog.b-ark.ca/2020/06/21/taking-control-of-chat.html#signal) for an example of usage.  
#### Others
- https://github.com/asafonov/signal-irc
	"IRC to Signal gateway"
- https://github.com/poppyschmo/znc-signal
	"An experimental ZNC module bringing Signal to IRC"
	Repository archived.
	Uses: [signal-cli](#signal-cli)

#### SMS
- https://github.com/Craeckie/SMSGateway  
	"Forwards messages via SMS from and to instant messengers (Telegram, Signal,..) "  
	Uses: [signal-cli](#signal-cli)  


## Plugins 
Plugins for specific chat programs.

### WeeChat
- https://github.com/thefinn93/signal-weechat  
	Uses: ~~[signal-cli](#signal-cli)~~ → [signald](#signald)  


## Other

### Non-client
Software that is not intended to be used as end-user clients (bots, etc).
- A list on [signal-cli's wiki](https://github.com/AsamK/signal-cli/wiki)

#### Bots 
Many..
- https://github.com/aaronetz/signal-bot
- https://github.com/meribold/signal-cli.bash
- ...

### Protocol only
Software that makes use of the signal protocol, but does not use signal network. 
#### XMPP extension for axolotl protocol (OMEMO)
https://xmpp.org/extensions/xep-0114.html  
Official specs for 'communication between servers and "external" components over the Jabber network'  
#### Silence
https://github.com/SilenceIM/Silence  
"A fork of Signal with only SMS/MMS encryption."  
#### MaladaN
https://github.com/MaladaN/MaladaN-Messenger-Client  
"An end to end encrypted Messenger that uses the signal protocol over the I2P network"  
