# Tests

This page explain how to test your **loadbalancing-worker**.

All the test code is placed under the `tests/` directory.

There are 2 kind of tests : *specification tests* and *integration tests*.
The first ones should be used to ensure that your worker implementation is compliant
with the specification while the latter are intended to check that your load balancing
algorithm lead to the desired behavior.


## Worker implementations

The `tests/workers/` directory contains loadbalancing-worker implementations to test.
You should put your worker implementation here in order to test it.
The name of your worker file doesn't matter as you will be able to specify it when
launching tests.


## Specification Tests

Specification tests are used to test your worker implementation against the specification.
Their primary goal is to verify that the worker is able to handle each message correctly
and give back an appropriate response as described in the specification.

Specification tests can be found under the `tests/specification/` directory.

Use the `run-spec-tests.sh` script to launch specification tests.
This script will open a test page in Chromium browser (this is currently the only browser
that can handle tests because the test runner use dynamic imports feature which is only
supported in Chromium/Chrome browser).

[[/images/test-screenshot-1.png | Screenshot 1]]

To run specification tests against your worker implementation you have to enter your
worker file name and click 'Initialize'. You should then see something like image below.

[[/images/test-screenshot-2.png | Screenshot 2]]

You can now run either all tests or a set of tests specific to a part of the specification.

[[/images/test-screenshot-3.png | Screenshot 3]]

You can also re-initialize the test page with a new worker implementation at any time.
Re-initialization is currently needed if you changed your worker implementation and want
your modifications to be taken into account for subsequent tests.


## Integration Tests
