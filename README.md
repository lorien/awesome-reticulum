# Awesome Reticulum

This is a curated list of projects related to the Reticulum network.  
The source code of the list is hosted at [github.com/lorien/awesome-reticulum](https://github.com/lorien/awesome-reticulum)  
Also available at [awesome-reticulum.net](https://awesome-reticulum.net)

## Contents

* [Network Stack](#network-stack)
* [Application Protocols](#application-protocols)
* [Hardware and Firmware](#hardware-and-firmware)
* [Gateways, Nodes and Deployments](#gateways-nodes-and-deployments)
* [Messengers and Voice Clients](#messengers-and-voice-clients)
* [NomadNet Clients and Browsers](#nomadnet-clients-and-browsers)
* [NomadNet Applications and Page Servers](#nomadnet-applications-and-page-servers)
* [Micron Tools and Publishing](#micron-tools-and-publishing)
* [Transports and Network Interfaces](#transports-and-network-interfaces)
* [LXMF Bots and Automation](#lxmf-bots-and-automation)
* [LoRa Tools](#lora-tools)
* [Tools and Utilities](#tools-and-utilities)
* [Guides and Examples](#guides-and-examples)
* [Community Discussions](#community-discussions)

## Network Stack

* [markqvist / Reticulum](https://github.com/markqvist/Reticulum) - The cryptography-based networking stack for building unstoppable networks with LoRa, Packet Radio, WiFi and everything in between.
* [ion232 / reticulum-zig](https://github.com/ion232/reticulum-zig) - An implementation of Reticulum in Zig targeting operating systems and embedded devices.
* [attermann / microReticulum](https://github.com/attermann/microReticulum) - Port of Reticulum Network Stack to C++ specifically but not exclusively targeting 32-bit and better MCUs.
* [BeechatNetworkSystemsLtd / Reticulum-rs](https://github.com/BeechatNetworkSystemsLtd/Reticulum-rs) - Reticulum Networking Stack implementation written in Rust.
* [Quad4-Software / Reticulum-Go](https://github.com/Quad4-Software/Reticulum-Go) - A high-performance and secure Go implementation of the Reticulum Network Stack.
* [sergst83 / reticulum-network-stack](https://github.com/sergst83/reticulum-network-stack) - An implementation of Reticulum network stack in Java.
* [int32 / reticulum_ex](https://codeberg.org/int32/reticulum_ex) - An implementation of the Reticulum Network Stack in elixir. This implementation is a work in progress and is definitely not ready for day to day use.
* [0xSeren / RTReticulum](https://github.com/0xSeren/RTReticulum) - Port of Reticulum Network Stack specifically for embedded microcontrollers.
* [reticulaLabs / reticulum-sdk](https://github.com/ReticulaLabs/reticulum-sdk) - An extremely stable and high-performance of Reticulum in Rust.  Shown functional on high-bandwidth transport nodes as well as low-resource ESP32 devices. Supports a wide range of interface hardware.
* [reticulaLabs / reticulum-router](https://github.com/ReticulaLabs/reticulum-router) - A Reticulum transport and tools based on the Rust reticulum-sdk which are well tested and running multiple public Reticulum transport nodes on the network today.
* [bergie / reticulum-js](https://github.com/bergie/reticulum-js) - A dependency-free JavaScript implementation of the Reticulum Network Stack for browsers, Node.js, and Deno, with LXMF, RFed, rngit, and WebSocket/WebRTC packages.
* [GlassHaven / Prns](https://github.com/GlassHaven/Prns) - A high-performance Rust implementation of Reticulum built around a `no_std` core for running from microcontrollers to servers, with Rust and TypeScript/JavaScript SDKs.
* [FreeTAKTeam / LXMF-rs](https://github.com/FreeTAKTeam/LXMF-rs) - A native Rust implementation of the Reticulum Network Stack and LXMF, including an SDK, daemons, CLI tools, and embedded/FFI surfaces.
* [ratspeak / rsReticulum](https://github.com/ratspeak/rsReticulum) - A Rust port of Reticulum tracking the Python reference, with a suite of tools including rnsd-rs, rnstatus-rs, rnpath-rs, rnid-rs, rncp-rs, and rnodeconf-rs.
* [lelloman / rns-rs](https://github.com/lelloman/rns-rs) - A Rust implementation of Reticulum with `no_std` protocol and transport crates, conformance and Python interop tests, and support from servers to Android and ESP32 LoRa nodes.
* [torlando-tech / reticulum-kt](https://github.com/torlando-tech/reticulum-kt) - Kotlin implementation of the Reticulum protocol for Android and JVM, with support for TCP, UDP, BLE Mesh, RNode, I2P, Nearby Connections, and other interfaces.
* [Reticulum-Community / Reticulum_CE](https://github.com/Reticulum-Community/Reticulum_CE) - Community-maintained fork of the Reticulum Network Stack intended as a public forum for discussion and issue reporting, and a repository for community enhancements to RNS.
* [varna9000 / micropython-reticulum](https://github.com/varna9000/micropython-reticulum) - A MicroPython implementation of Reticulum targeting ESP32-S3 and RP2040/Pico W boards, interoperable with reference RNS for LXMF and resource transfers.
* [svanichkin / go-reticulum](https://github.com/svanichkin/go-reticulum) - A Go implementation of Reticulum ported from the Python reference.
* [torlando-tech / reticulum-swift](https://github.com/torlando-tech/reticulum-swift) - A Swift implementation of the Reticulum Network Stack for Apple platforms, with TCP, AutoInterface, BLE Mesh, RNode, and Multipeer Connectivity interfaces.
* [jrl290 / Reticulum-rust](https://github.com/jrl290/Reticulum-rust) - A Rust implementation of the Reticulum Network Stack with core protocol support and C-compatible FFI bindings for Android/JNI and other integrations.

## Application Protocols

* [markqvist / LXMF](https://github.com/markqvist/LXMF) - A simple and flexible messaging format and delivery protocol that allows a wide variety of implementations, while using as little bandwidth as possible.
* [markqvist / LXST](https://github.com/markqvist/LXST) - LXST is a simple and flexible real-time streaming format and delivery protocol that allows a wide variety of implementations, while using as little bandwidth as possible.
* [KC1AV / RRCd](https://github.com/kc1awv/rrcd) - Reticulum Relay Chat (RRC) is a live chat system built on top of the Reticulum Network, similar to IRC.

## Hardware and Firmware

* [liberatedsystems / RNode_Firmware_CE](https://github.com/liberatedsystems/RNode_Firmware_CE) - An RNode is an open, free and unrestricted digital radio transceiver. It enables anyone to send and receive any kind of data over both short and very long distances. RNodes can be used with many different kinds of programs and systems, but they are especially well suited for use with Reticulum. The maintained firmware is a fork of the reference firmware: [markqvist / RNode_Firmware](https://github.com/markqvist/RNode_Firmware).
* [sergds / RP_RNode_Firmware_CE](https://github.com/sergds/RP_RNode_Firmware_CE) - A slightly opinionated fork of RNode Community Edition aiming to add support for boards based on Raspberry Pi MCUs.
* [liamcottle / rnode-flasher](https://github.com/liamcottle/rnode-flasher) - A web based firmware flasher for Reticulum / RNode_Firmware.
* [weltamdraht / ReticulumRasPiRelaySwitch](https://github.com/weltamdraht/ReticulumRasPiRelaySwitch) - This project switches on or off some electrical stuff if an according command is received through Reticulum's lxmf.
* [attermann / microReticulum_Firmware](https://github.com/attermann/microReticulum_Firmware) - Fork of RNode_Firmware integrating microReticulum to implement a complete, self-contained standalone Reticulum node, with ESP32/nRF52 and native Linux targets.
* [jrl290 / RTNode-HeltecV4](https://github.com/jrl290/RTNode-HeltecV4) - Standalone Reticulum transport node firmware for the Heltec WiFi LoRa 32 V4 (with V3 support), featuring a configuration portal and BLE support.
* [dobrevit / RetiMesh_Node](https://github.com/dobrevit/RetiMesh_Node) - Standalone Reticulum LoRa gateway firmware for ESP32-S3 boards, embedding microReticulum with Wi-Fi onboarding and an RNode-compatible TCP bridge.
* [thatSFguy / reticulum-lora-mesh](https://github.com/thatSFguy/reticulum-lora-mesh) - LoRa mesh network for Reticulum exposing nodes as RNodes over USB or Bluetooth, with measured-link routing, per-hop acknowledgements, computer-free repeaters, and over-the-air updates.
* [buildwithparallel / reticulum-rnodes](https://github.com/buildwithparallel/reticulum-rnodes) - Hardware-agnostic RNode builds, firmware modifications, and bridge scripts for multi-interface Reticulum networking.
* [I-AM-ENGINEER / RNode_Halow_Firmware](https://github.com/I-AM-ENGINEER/RNode_Halow_Firmware) - An RNode implementation for Taixin TXW8301 Wi-Fi HaLow bridge devices, using the 802.11ah LMAC layer as a Reticulum-compatible radio transport.
* [torlando-tech / pyxis](https://github.com/torlando-tech/pyxis) - A T-Deck firmware for LXMF built on microReticulum, supporting RNode LoRa, AutoInterface, TCP, propagation-node sync, and LXST voice calls.
* [idan2025 / Rnode_Firmware](https://github.com/idan2025/Rnode_Firmware) - RNode firmware for the Seeed Studio SenseCAP T1000-E, based on the nRF52840 and Semtech LR1110.
* [strijar / RNode-linux](https://github.com/strijar/RNode-linux) - An implementation of RNode functionality for Linux using SX126x LoRa modules over SPI.

## Gateways, Nodes and Deployments

* [DanBeard / RETCON](https://github.com/DanBeard/RETCON) - RETCON enables quick creation of pre-configured Raspberry Pi images that automatically form resilient mesh networks once deployed.
* [strijar / RNS-Gate](https://github.com/strijar/RNS-Gate) - Standalone device for access and routing within the Reticulum Network Stack
* [gretel / reticulum-openwrt](https://github.com/gretel/reticulum-openwrt) - GitHub workflow for cross-compiling Reticulum Network Stack (RNS) packages for OpenWrt.
* [e2ret / NOEMA-RNSGate-Lite](https://github.com/e2ret/NOEMA-RNSGate-Lite) - A Reticulum mesh gateway combining LoRa (RNode), an LXMF↔MQTT bridge for Home Assistant, I2P tunneling, and a NomadNet node, all managed through a web dashboard without SSH.
* [e2ret / NOEMA-RNSGate-FULL](https://github.com/e2ret/NOEMA-RNSGate-FULL) - A full-featured Reticulum mesh gateway with an integrated RNS stack, LoRa (RNode), LXMF↔MQTT bridge for Home Assistant, I2P tunneling, NomadNet node, built-in P2P chat, and a web dashboard with a terminal, node tracker, and live interface management.
* [meshsat / MeshSat](https://github.com/meshsat/meshsat) - Gateway that carries Reticulum over bearers that cannot normally reach each other, including Meshtastic LoRa, Iridium satellite (RockBLOCK 9603 SBD and 9704 IMT), cellular SMS, AX.25, ZigBee and BLE, with cost-aware path selection so traffic prefers the free bearers. Interoperates with Python RNS. Runs as a Docker container on a Raspberry Pi.
* [Resilum / resilum-core](https://github.com/Resilum/resilum-core) - A multi-transport Reticulum node in Rust, fully backwards compatible with the Python implementation. One peer identity across every interface the node carries — TCP/IP, UDP, Tor, I2P, Yggdrasil, QUIC, BLE and ICMP echo among them, with more added over time. A link follows whichever interface can reach the peer right now, and the destination hash does not change when one of them dies. Carries LXMF messaging and a SOCKS5 egress, and ships as a Docker image.
* [FreeTAKTeam / Reticulum-Community-Hub](https://github.com/FreeTAKTeam/Reticulum-Community-Hub) - A community hub for groups, mission data, and emergency-management interoperability, with a Rust rewrite, LXMF transport adapter, web/desktop app, and TAK connector.
* [buildwithparallel / haven-manet-ip-mesh-radio](https://github.com/buildwithparallel/haven-manet-ip-mesh-radio) - A MANET IP mesh radio toolkit for OpenWrt/HaLow nodes with Reticulum encrypted overlay integration and ATAK support.
* [RelayFabric / RelayFabric](https://github.com/RelayFabric/RelayFabric) - A privacy-first, protocol-pluggable gateway bridging Reticulum/LXMF with Signal, Meshtastic, MeshCore, Bitchat, Nostr, XMPP, and other networks.
* [fotografm / pi-mesh-node-full](https://github.com/fotografm/pi-mesh-node-full) - A Raspberry Pi Zero 2W mesh node with Reticulum/LXMF chat, RTL-SDR waterfall, live dartboard node map, noise-floor monitor, PTY terminal, and Wi-Fi hotspot.
* [torlando-tech / reticulum-android](https://github.com/torlando-tech/reticulum-android) - A native Android app wrapping the reference Reticulum implementation as a shared instance and standalone transport node, with interface configuration and traffic monitoring.

## Messengers and Voice Clients

* [markqvist / Sideband](https://github.com/markqvist/Sideband) - Sideband is an extensible LXMF messaging and LXST telephony client, situational awareness tracker and remote control and monitoring system for Android, Linux, macOS and Windows.
* [liamcottle / reticulum-meshchat](https://github.com/liamcottle/reticulum-meshchat) - A simple mesh network communications app powered by the Reticulum Network Stack.
* [torlando-tech / columba](https://github.com/torlando-tech/columba) - A simple messaging app for the Reticulum network on Android using Bluetooth LE over Reticulum.
* [kc1awv/ lxst_phone](https://github.com/kc1awv/lxst_phone) - A peer-to-peer voice calling application built on the Reticulum Network Stack.
* [Quad4-Software / MeshChatX](https://github.com/Quad4-Software/MeshChatX) - All-in-one Reticulum client. An extensively modified and feature-rich fork of Reticulum MeshChat.
* [fr33n0w / lxmf-cli](https://github.com/fr33n0w/lxmf-cli) - Feature-Rich Terminal-based LXMF Messaging Client for Reticulum.
* [anonmesh / mobile_app](https://github.com/anonmesh/mobile_app/) - anonmesh is a messaging and off-grid transactions over Solana mobile app supported on : iOS / Android.
* [Colorado-Mesh / mesh-client](https://github.com/Colorado-Mesh/mesh-client) - Cross-platform desktop client for Reticulum (LXMF), Meshtastic, and MeshCore on macOS, Linux, and Windows.
* [jardous / meshchat](https://github.com/jardous/meshchat) - Two chat console applications. One very simple p2p chat console application over Reticulum. The second can communicate with other LXMF clients (Reticulum MeshChat, Sideband)
* [torlando-tech / eridanus](https://github.com/torlando-tech/eridanus) - A native Android group chat app for Reticulum Relay Chat (RRC), providing IRC-style chatrooms over Reticulum.
* [ratspeak / Ratspeak](https://github.com/ratspeak/Ratspeak) - Native desktop and mobile LXMF client built on rsReticulum and rsLXMF, with file and image sharing, experimental voice calls, shared Channels, and LoRa/Bluetooth support.
* [thatSFguy / reticulum-webclient](https://github.com/thatSFguy/reticulum-webclient) - Browser-based LXMF messaging and NomadNet client that connects through an RNode over Web Bluetooth/Web Serial or an rnsd daemon over WebSocket/TCP.
* [RFnexus / partyline](https://github.com/RFnexus/partyline) - Encrypted realtime group voice rooms over Reticulum built on LXST, with room access controls, Codec2/Opus codecs, and GUI/TUI clients.
* [thatSFguy / reticulum-mobile-app](https://github.com/thatSFguy/reticulum-mobile-app) - A native Android and iOS client for Reticulum with encrypted LXMF messaging and NomadNet browsing, without servers or accounts.
* [kc1awv / RetiBBS](https://github.com/kc1awv/RetiBBS) - An alpha bulletin board system for Reticulum networks with Reticulum-authenticated users, multiple message boards, and ephemeral chat rooms.
* [vicliu624 / trail-mate](https://github.com/vicliu624/trail-mate) - An offline-first handheld system with GPS navigation, LoRa communication, and team situational awareness, including an on-device Reticulum/LXMF runtime.
* [torlando-tech / Columba-iOS](https://github.com/torlando-tech/Columba-iOS) - The iOS version of Columba, providing native LXMF messaging over Reticulum networks.
* [fr33n0w / radio-lxst](https://github.com/fr33n0w/radio-lxst) - Internet radio broadcast over Reticulum LXST with server and client support, compatible with Sideband, Columba, rnphone, and other LXST clients.
* [thatSFguy / reticulum-group-chat](https://github.com/thatSFguy/reticulum-group-chat) - A pure-Go LXMF group-chat hub that relays encrypted many-to-many text chat over LoRa, TCP, and mixed meshes as a single static binary.
* [jrl290 / Retichat-ios](https://github.com/jrl290/Retichat-ios) - A decentralized encrypted iOS messenger built on Reticulum and LXMF.
* [psharma04 / inertia](https://github.com/psharma04/inertia) - A pure Swift Reticulum, LXMF, and NomadNet client for iOS.

## NomadNet Clients and Browsers

* [markqvist / NomadNet](https://github.com/markqvist/NomadNet) - Off-grid, resilient mesh communication with strong encryption, forward secrecy and extreme privacy.
* [Quad4-Software / Ren-Browser](https://github.com/Quad4-Software/Ren-Browser) - A modern browser for the Reticulum Network using Reticulum-Go and Micron-Parser-Go.
* [fr33n0w / rBrowser](https://github.com/fr33n0w/rBrowser) - A modern, web-based UI for exploring NomadNet nodes and pages over the Reticulum network.
* [fr33n0w / rBrowser2](https://github.com/fr33n0w/rBrowser2) - Standalone web-based NomadNet browser with an LXMF messenger, RRC client, BBS client, and RMAP node discovery.
* [rek2 / Micron-Navigator](https://git.sr.ht/~rek2/Micron-Navigator) - Terminal TUI browser for NomadNet over Reticulum with vim keybinds.
* [ReticulaLabs / reticula](https://github.com/ReticulaLabs/reticula) - A Rust-based Reticulum messenger and NomadNet browser for the ESP32-based LilyGo TDeck.  Uses the reticulum-sdk.
* [JamesM92 / NomadPortal](https://github.com/JamesM92/NomadPortal) - A web-based browser for NomadNet nodes with built-in LXMF messaging and optional node hosting.
* [Quad4-Software / Ren-TUI](https://github.com/Quad4-Software/Ren-TUI) - A terminal LXMF and NomadNet client written in Odin on top of Reticulum-Go librns.

## NomadNet Applications and Page Servers

* [Quad4-Software / rns-page-node](https://github.com/Quad4-Software/rns-page-node) - Serve NomadNet pages and files over the Reticulum network.
* [fr33n0w / thechatroom](https://github.com/fr33n0w/thechatroom) - An IRC-style chat room built for Reticulum NomadNet, optimized for MeshChat v2.1+. Made By F.
* [gralexey / lxmf-quick-chat](https://github.com/gralexey/lxmf-quick-chat) - A lightweight chat script for NomadNet nodes.
* [AutumnSpark1226 / nomadForum](https://github.com/AutumnSpark1226/nomadForum) - A forum application for the NomadNetwork.
* [voidw0rks/nomad-pages](https://codeberg.org/voidw0rks/nomad-pages) - A very simple page server for nomadnet, nomadnet-node compatible.
* [iz0kew / camera-ascii-nomadnet](https://github.com/iz0kew/camera-ascii-nomadnet) - Serves an ONVIF/RTSP camera snapshot as ASCII art on a NomadNet page, with a low-bandwidth mono mode for LoRa interfaces and a Flask web UI for live preview/configuration.
* [RFnexus / Retipedia](https://github.com/RFnexus/Retipedia) - A searchable, offline `.zim` wiki for NomadNet.
* [Nezugi / nomadNews](https://github.com/Nezugi/nomadNews) - A community news portal for NomadNet nodes with categories, editorial workflow, comments, breaking news, and an LXMF bot for submissions and subscriptions.
* [fr33n0w / nomad-server](https://github.com/fr33n0w/nomad-server) - A standalone NomadNet server WebUI with multi-node support, node stats, and crawler blocking.

## Micron Tools and Publishing

* [randogoth / micron-blog](https://code.randogoth.com/randogoth/micron-blog) - Pelican Plug-In and Theme for publishing a site in Micron markup format for Nomad Network Nodes.
* [randogoth / md2txt](https://code.randogoth.com/randogoth/md2txt) - Transform Markdown into arcane text formats (including NomadNet format).
* [RFnexus / micron-parser-js](https://github.com/RFnexus/micron-parser-js) - A JavaScript parser for Micron, a lightweight, terminal-friendly markdown format used in NomadNet and MeshChat.
* [fr33n0w / micron-composer](https://github.com/fr33n0w/micron-composer) - A powerful WYSIWYG editor for creating NomadNet-ready .mu pages using the Micron markup language.
* [Quad4-Software / Micron-Parser-Go](https://github.com/Quad4-Software/Micron-Parser-Go) - A Micron parser and HTML renderer for Go and WebAssembly, with ANSI rendering, diagnostics, linting, forms, and NomadNet-compatible parsing.
* [cyypherus / micronaut](https://github.com/cyypherus/micronaut) - A rendering-agnostic NomadNet Micron parser and minimal browser with optional ratatui TUI rendering.

## Transports and Network Interfaces

* [LFManifesto / ReticulumHF](https://github.com/LFManifesto/ReticulumHF) - Encrypted communication over HF radio using the Reticulum Network Stack and FreeDV digital modes.
* [torlando-tech /  ble-reticulum](https://github.com/torlando-tech/ble-reticulum) - A Bluetooth Low Energy (BLE) interface for Reticulum Network Stack, enabling mesh networking over BLE without additional hardware on Linux devices.
* [Quad4-Software / RNS-over-HTTP](https://github.com/Quad4-Software/RNS-over-HTTP) - HTTP interface for RNS that tunnels traffic over HTTP/S POST requests.
* [BeechatNetworkSystemsLtd / rns-tun-rs](https://github.com/BeechatNetworkSystemsLtd/rns-tun-rs) - Reticulum TUN adapter
* [BeechatNetworkSystemsLtd / rns-vpn-rs](https://github.com/BeechatNetworkSystemsLtd/rns-vpn-rs) - Library and application for VPN client over Reticulum mesh network.
* [BeechatNetworkSystemsLtd / rns-mavlink-rs](https://github.com/BeechatNetworkSystemsLtd/rns-mavlink-rs) - Bridges a flight controller connectd via serial port to a QGroundControl ground station over Reticulum mesh network.
* [RFnexus / FreeDVInterface](https://github.com/RFnexus/FreeDVInterface) - A CustomInterface for Reticulum that provides a plug and play, cross-platform sound modem interface for HF radios using the FreeDV API. It supports VOX, serial, and Hamilb PTT.
* [R2AirVlad / Reticulum-Network-Over-Icom-D-star-Transceivers](https://github.com/R2AirVlad/Reticulum-Network-Over-Icom-D-star-Transceivers) - This custom RNS (reticulum.network) interface script enables transmission and reception of LXMF packets (MTU 500 bytes) through GMSK modems in Icom transceivers compatible with the D-star standard.
* [matvik22000 / rns-over-icmp](https://github.com/matvik22000/rns-over-icmp) - This small script allows using ICMP PING packets as a transport layer for Reticulum. It consists of two parts: a client and a server. The server must have a public IP address (or any other way for the client to ping it).
* [RFnexus / modem73](https://github.com/RFnexus/modem73) - A high-speed HF/VHF/UHF software modem providing KISS over TCP, with Reticulum integration through the modem73interface.
* [landandair / RNS_Over_Meshtastic](https://github.com/landandair/RNS_Over_Meshtastic) - A Reticulum interface that runs RNS over Meshtastic as the underlying networking layer using existing Meshtastic hardware.
* [afit21 / Reticulum-Smart-MeshCore-Interface](https://github.com/afit21/Reticulum-Smart-MeshCore-Interface) - A Reticulum interface that routes RNS traffic over MeshCore while preserving the local MeshCore network.
* [mytecor / rns-proxy](https://github.com/mytecor/rns-proxy) - A SOCKS5 proxy that tunnels TCP connections and UDP datagrams over Reticulum.

## LXMF Bots and Automation

* [randogoth / lxmf-bot](https://code.randogoth.com/randogoth/lxmf-bot) - Python class to easily develop a simple Telethon style chatbot for the LXMF protocol.
* [Quad4-Software / LXMFy](https://github.com/Quad4-Software/LXMFy) - Extensible LXMF bot framework for the Reticulum Network with CLI, scheduling, cogs, spam protection, and offline NLP.
* [lxmfy / ollama-bot](https://lavaforge.org/lxmfy/ollama-bot) - Interact with Ollama LLMs using LXMFy bot framework.
* [apolosan / rns_hermes_endpoint](https://github.com/apolosan/rns_hermes_endpoint) - LXMF bridge forwarding Reticulum mesh messages to Hermes Agent for off-grid AI access.
* [LFManifesto / LXMFMonero](https://github.com/LFManifesto/LXMFMonero) - Monero wallet operations over LXMF and Reticulum, with a view-only hub connected to monerod and a client that signs transactions locally.

## LoRa Tools

* [markqvist / LoRaMon](https://github.com/markqvist/LoRaMon) - This utility allows you to sniff LoRa networks with an RNode, and dump captured packets to the console or files.
* [randogoth / lora-transmit](https://code.randogoth.com/randogoth/lora-transmit) - Simple commandline raw LoRa packet transmitter for RNode hardware.
* [0xSeren / Reticulum-Network-Planner](https://github.com/0xSeren/Reticulum-Network-Planner) - Application that computes, based on geographical data, ideal locations for a predefined number of LoRa nodes within a predefined area.

## Tools and Utilities

* [acehoss / rnsh](https://github.com/acehoss/rnsh) - An utility written in Python that facilitates shell sessions over Reticulum networks. It is based on the rnx utility that ships with Reticulum and aims to provide a similar experience to SSH.
* [antlas0 / rns_tools](https://github.com/antlas0/rns_tools) - This package provides a small range of RNS tools, driven by my curiosity about Reticulum stack.
* [SebastianObi / RNS-Tools](https://github.com/SebastianObi/RNS-Tools) - Various small programs and tools which use the Reticulum Network Stack RNS
* [SebastianObi / LXMF-Tools](https://github.com/SebastianObi/LXMF-Tools) - Various small programs and tools which use the message protocol LXMF.
* [CyberKiska / lxmf-vanity-address-generator-py](https://github.com/CyberKiska/lxmf-vanity-address-generator-py) - A simple CLI tool to generate LXMF vanity addresses in Reticulum network.
* [attermann / ReticulumAPI](https://github.com/attermann/ReticulumAPI) - REST and WebSocket API daemon that exposes Reticulum identities, destinations, announces, paths, packets, and links over HTTP(S) and WS(S).
* [RFnexus / Reticulated](https://github.com/RFnexus/Reticulated) - Reticulum network simulator that spawns live, interactive instances controllable from a node-based web UI, with configurable topology, bitrate, MTU, and path loss.
* [vooteleaer / Reticulum-web](https://github.com/vooteleaer/Reticulum-web) - A FastAPI and React web dashboard for monitoring Reticulum interfaces, paths, announces, and network topology.
* [fotografm / rns-map](https://github.com/fotografm/rns-map) - A live Reticulum network visualiser showing LXMF, NomadNet, propagation, and audio nodes on a dartboard-style map.
* [afit21 / rnfs](https://github.com/afit21/rnfs) - A distributed file system for Reticulum using IPFS/Kademlia-style lookup to discover seeders automatically, with CLI and NomadNet gateway support.
* [roogle-dev / reticulum-phantom](https://github.com/roogle-dev/reticulum-phantom) - Decentralized, end-to-end encrypted P2P file sharing over Reticulum with a torrent-like ghost-file and seeding model.
* [l5yth / potato-mesh](https://github.com/l5yth/potato-mesh) - A federated node dashboard for local LoRa communities with Meshtastic, MeshCore, and experimental announce-only Reticulum support, live map, messages, telemetry, and federation.
* [argo79 / RNS-Manager](https://github.com/argo79/RNS-Manager) - A web platform combining a Reticulum identity manager with a real-time announce monitor, filtering, search, and rnpath/rnprobe tools.

## Guides and Examples

* [RFnexus / reticulum-over-hf](https://github.com/RFnexus/reticulum-over-hf) - Resources on how to configure Reticulum to work over HF radio.
* [github.com/markqvist/Reticulum/discussions/1002](https://github.com/markqvist/Reticulum/discussions/1002) - Guide how to run Reticulum over DNS tunnel using Iodine server.
* [SebastianObi / NomadNet-Pages](https://github.com/SebastianObi/NomadNet-Pages) - Various small example pages/programs for usage with the NomadNet node server or rns_server_page.
* [reticulum.network/manual/examples.html](https://reticulum.network/manual/examples.html) - Examples of using RNS in official documentation.
* [thatSFguy / reticulum-specifications](https://github.com/thatSFguy/reticulum-specifications) - Byte-level interoperability specifications for RNS and LXMF, covering wire formats, signing inputs, protocol flows, and implementation gotchas.
* [kirillz / reticulum-docs](https://github.com/kirillz/reticulum-docs) - Russian-language documentation for the Reticulum Network Stack built with MkDocs and Material.

## Community Discussions

* [rns.recipes](https://rns.recipes/) - Official forum for Reticulum related discussions. Also reachable via NomadNet: `9ce92808be498e9e05590ff27cbfdfe4`.
* [reticulum.zulipchat.com](https://reticulum.zulipchat.com) - Reticulum discussion on Zulipchat platform
* [#rns-space:matrix.org](https://matrix.to/#/#rns-space:yatrix.org) - Matrix platform space collecting Reticulum topical discussions
* [reddit.com/r/reticulum](https://www.reddit.com/r/reticulum/) - Reddit forum about Reticulum network
