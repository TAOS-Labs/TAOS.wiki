## Running TAOS

With a clone of the TAOS repository and the tools and packages listed on the [TAOS dependencies page](https://github.com/pgosar/TAOS/wiki/TAOS-Simulation-and-Development-Dependencies) TAOS can be easily run with targets from the Makefile. The targets of interest (also listed in this repository's README) are:
* `make run` to run TAOS in QEMU with graphics
* `make run-term` to run TAOS in QEMU without graphics
* `make test` to run TAOS unit tests (described in more detail below)

All of these targets are shorthand for passing certain arguments into `cargo` to compile then launch TAOS in QEMU. The only difference between `run` and `run-term` is that `run-term` will always boot into a TAOS system that is only capable of displaying a singular terminal to the user.

## Testing TAOS

The TAOS repository will include the resources required for both process integration tests and unit testing of system elements, the details of which are below.

### Unit Tests

_more details to be added soon_

### Integration Tests

_more details on these resources will be added when they are implemented_