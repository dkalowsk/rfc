# RFC: Enabling Hardware In the Loop Labs

## Problem Description

Any Hardware In the Loop (HIL) service requires access to the hardware on which
to run the tests. Access to the hardware comes with challenges on where those
devices shall exist to include in testing. How the boards are shared and
exposed to the Zephyr project for use in the CI/CD system is an essential step
for adding HIL support.

## Proposed Change (Summary)

At a high level, enabling the HIL service is going to require standardizing
upon the location of test rigs (boards plus any fixtures), a means to
administer them, and a means to enable/disable from the Zephyr CI.

### Definition(s)

- Test Rig - In this discussion, a test rig is the combination of a Zephyr
  supported board, any external tools needed to flash the board, any external
  reworks needed to automate flashing of the board, and any fixtures necessary
  for the board to be tested with.

## Proposed Change (Detail)

At the time of writing, there are three options available to the project, each
with their advantages and disadvantages. The next few sections will go into
detail of these options.

Each case shares similar concerns about the boards.

- The test rigs must be made available by the project contributor(s) for
  exlusive use to the Zephyr project.  The Zephyr project will not be able to
  purchase the boards needed and will not be able to time share the boards.
- Any additional equipment needed for flashing or testing the boards must be
  provided by the board submitter(s).
- All test rigs must be funcitonal and able to flash unattended, without a need
  for additional rework.
- Boards will fail. Reasons can vary and include electrical failures to hitting
  MTBF values. Replacement of those failing test rigs will be required by the
  project contributor(s), otherwise the failed test rigs will be removed from
  the HIL support.

Any lab space utilized will also have the same requirements:

- Reliable and consistent high speed network connectivity
- Reliable and consistent power
- Temperature and humidity control
- Optimally on premise support 24-hours a day for network and board support
- Each lab will host additional supporting infrastructure as needed. For
  example a lab may be needed to host a board orchestrator that exposes the
  test rig to the Zephyr CI/CD for use.

### Self-Hosted Lab

In this scenario, the Zephyr project would look to acquire secure lab space
to host the infrastructure needed for HIL support. Contributors with boards
and/or test rigs to include in the HIL test will be required to physically send
their boards to the project for inclusion. The Zephyr project will host the
test rig orchestrator and be responsible for ensuring the infrastructure to
connect all the test rigs to the coordinator is correct. The Zephyr project
will also be responsible for building and distributing all test binaries for
use on the devices.

When test rigs are slow or malfunctioning, a member of the Zephyr project will
be required to remove the board from the device queue.  If the board requires
replacement, it will not be re-added until a physical replacement can be
aquired. If a project contributor sends multiple boards ready for a backup, the
Zephyr project will need to include space to store these backup boards.

The Self-Hosted lab puts the cost of space, electrical, thermal, and support on
to the Zephyr project.

### 3rd Party Hosted Lab

In a 3rd Party hosted lab, the Zephyr project would contract with an independent
3rd party to provide the functionality described in the self-hosted. The 3rd
Party lab puts the cost of space, electrical, thermal and support into a
contract that the Zephyr project will agree to.

### Decentralized Hosted Labs

In this scenario, the Zephyr project will provide a notification mechanism that
signals a unified point in time (i.e. a git SHA) for all project contributors to
begin running their own testing. The Zephyr project will host a service for all
test results to be submitted.

The project contributors are responsible for providing all pieces needed for
the lab infrastructure. Additional requirements will include deciding which
test rigs and Zephyr unit tests to run, the building and distribution of all
test binaries, and the submission of the results to the Zephyr project. As well
as the need to provide register either a push notification from the Zephyr
project to start testing, or a constant polling to see when to start a new test
cycle will be necessary.

See the [decentralized lab](05-rfc-decentralized-lab.md) for implementation
details.

### Distributed Hosted Labs

A distributed lab scenario follows a more traditional spoke-and-wheel design.
The Zephyr project hosts only the test rig orchestrator that exposes various boards
available and schedules the boards for HIL tests.

The test rigs themselves are located at various project contributors sites. The
contributor(s) agree to provide the support necessary. The test rigs will be
connected to a local "worker" that shares the supported test rigs with Zephyr
Project's hosted orchestrator in a secure manner. Each worker may have one
to many test rigs connected to it that will be exposed for project to utilize. It
is at project contributor's discretion for the quantity to share.

This design will likely require project contributors to have an isolated network
for the Zephyr HIL testing. Any workers will need to be co-administered by the
Zephyr orchestration system.

The Zephyr project maintains the ability to disable test rigs that are too slow
or not functioning correctly. Re-enabling these test rigs can also be handled
by the Zephyr project when coorections from the project contributor(s) is made.

See the [distributed lab](05-rfc-distributed-lab.md) for implementation
details.


