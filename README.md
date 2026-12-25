# RequirementsDrivenModelBasedDesign_reqs

This repository holds **only the requirements and test documents** for the DEVKIT-MPC5744P FreeRTOS I/O and XCP benchmark. It does not contain firmware, Simulink models, or a board build.

The development project will check this repository out as `reqs/`.

## Purpose of the project

The design specification defines a concurrent I/O, measurement, calibration, and real-time benchmark on NXP DEVKIT-MPC5744P Rev E.

The intended application:

- Runs FreeRTOS on a single logical e200 execution core
- Exposes external signals on the board J headers, with onboard potentiometer, RGB LED, and switches as the exceptions
- Uses a TLC / C MEX S-Function Simulink backend
- Provides XCP measurement and calibration over FlexCAN0, plus a 100 ms heartbeat
- Exercises PWM, GPIO, ADC, capture, compare, CAN, and UART
- Reports real-time timing, jitter, and deadline misses, with optional GPIO tracing
- Produces `.elf`, `.hex`, `.a2l`, and `.dbc` as accepted build deliverables

The design is a proposed specification. It is not validated firmware and it makes no safety-certification claim. Development is QM under ISO 26262 process work products.

## Requirements

Published StrictDoc HTML:

- [Requirements index](docs/index.html)

Source documents:

- [OCD001 item definition](ocd/OCD001.sdoc)
- [SRS001 system requirements](srs/SRS001.sdoc)
- [IRS001 interfaces](irs/IRS001.sdoc)
- [SSS001 software requirements](sss/SSS001.sdoc)
- [SDD001 software design allocation](sdd/SDD001.sdoc)
- [TP001 verification plan](tp/TP001.sdoc)
- [TD001 host and unit tests](td/TD001.sdoc)
- [TD002 integration tests](td/TD002.sdoc)
- [TD003 target bring-up tests](td/TD003.sdoc)
- [TD004 deliverable acceptance](td/TD004.sdoc)

## Design

The design archive is the source for the item purpose, I/O, scheduling, XCP, and bring-up tests:

- [Design specification Rev 0.2](docs/design/index.html)
- [Design archive notes](docs/design/README.txt)
- [Provisional pin allocation](docs/design/pins.csv)

Open [docs/design/index.html](docs/design/index.html) in a browser. The pin table is provisional until schematic review.
