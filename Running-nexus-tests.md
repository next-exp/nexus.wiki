Before submitting a pull request, the test suite must be run, to ensure that the new code does not introduces errors.

NEXUS has two types of tests. 

The first type of tests relies on the *Catch2* test framework. It is written in C++ and encloses tests related to specific nexus functions, which don't need to run a complete nexus simulation. During nexus compilation, the `nexus-test` executable is created, together with the main `nexus` executable. To run this type of tests, you just need to run this executable from the directory where it lives: `bin/nexus-test`.

The second type of tests uses the `pytest` python package. It runs nexus simulations and analyze the output. To run this type of tests, you need to have a python environment activated with the `pytest` and the `pytest-ordering` packages.

To run the tests, just type `pytest` from the main nexus folder.
