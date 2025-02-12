# Welcome to the TAOS wiki. 

This page provides overviews of other pages within this wiki, and to provide a basic lexicon for the terminology utilized within this documentation.

## Overview

As a single-host operating system, TAOS mimics Linux-like semantics from the users perspective. This simulation is built atop a micro-kernel architecture described more details [here](https://github.com/pgosar/TAOS/wiki/TAOS-Kernel-Architecture).

As a multi-host operating system, TAOS maintains [TAOSFS](https://github.com/pgosar/TAOS/wiki/TAOSFS-Architecture), a distributed filesystem, and accesses remote memory via memory mapping and [a system for distributed memory](https://github.com/pgosar/TAOS/wiki/TAOS-Distributed-Memory-System).

TAOS currently supports a limited set of device drivers. A comprehensive documentation of these drivers can be found [here](https://github.com/pgosar/TAOS/wiki/TAOS-Supported-Drivers).

TAOS is currently in development, the development team is described [here](https://github.com/pgosar/TAOS/wiki/The-TAOS-Team), and the roadmap summarized [here](https://github.com/pgosar/TAOS/wiki/Roadmap). 

To run TAOS, see the instructions [here](https://github.com/pgosar/TAOS/wiki/Running-TAOS), which have instructions for both local simulation via QEMU and for installing TAOS onto supported physical hardware. The testing infrastructure and ideology of TAOS is described in more detail in [this wiki page](https://github.com/pgosar/TAOS/wiki/Testing-TAOS).

## Basic Lexicon

The following lexicon entries are formatted as follows: "full term (term shorthand): definition". While this brief lexicon provides definitions for the most important terms in this documentation, a full lexicon (including duplicates of terms specified here) can be found [here](https://github.com/pgosar/TAOS/wiki/TAOS-Lexicon).


* TAOS host (host): a physical machine running TAOS multiple TAOS hosts can be connected and can share resources