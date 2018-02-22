## Dependencies
* Linux/macOS server
* Java 8
* GNU Screen (*sudo apt-get install screen*)

## Introduction
TimoCloud is a standalone software. The Jar is an all-in-one jar containing multiple modules:
1. CORE: This is the core of TimoCloud. It manages everything and is the „head“ of your TimoCloud setup. You only need **1 Core**.
2. BASE: A base (a.k.a. „Wrapper“) is responsible for starting server/proxy instances. It connects to the Core, shares its current resources (CPU load, free ram) with the Core and waits to get orders from the Core to start servers/proxies. You need **1 Base on every server (machine)**.
3. CORD: When having multiple BungeeCord instances, you can use TimoCloudCord. It is a proxy, just like BungeeCord, and connects players to your BungeeCord instances - depending on algorithms you can choose. You can have as many Cords as you want. If you use multiple Cords, you‘ll probably want to add SRV records to your DNS, each pointing to one of them.

## Installation
1. Start the TimoCloud Jar. You probably want to start it in a screen, so type „screen -S core java -jar TimoCloud.jar“
2. Type „1“ or „core“ to load the core module.
3. Start the same Jar file again but type „2“ or „base“ to load the base module. It should automatically conmect to the Core.

## Creating first groups


Congratulations! Your TimoCloud is now ready!