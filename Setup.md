# Setup

## Dependencies
* Linux/macOS server
* Java 8
* GNU Screen (*sudo apt-get install screen*)

## Introduction
TimoCloud is a standalone software. The Jar is an all-in-one jar containing multiple modules:
1. CORE: This is the core of TimoCloud. It manages everything and is the „head“ of your TimoCloud setup. You only need **1 Core**.
2. BASE: A base (a.k.a. „Wrapper“) is responsible for starting server/proxy instances. It connects to the Core, shares its current resources (CPU load, free ram) with the Core