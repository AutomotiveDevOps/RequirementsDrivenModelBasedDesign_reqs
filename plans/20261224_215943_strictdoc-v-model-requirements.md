# StrictDoc V-model requirements from the DEVKIT design

## Rule compliance before Build

Follow every rule under `.cursor/rules/`. Build does not start until the approved plan is on disk.

- Save this plan at the project root as `plans/<YYYYMMDD_HHMMSS>_strictdoc-v-model-requirements.md`. The timestamp is local time when the file is first saved. Later edits and TODO checkoffs stay in that same file.
- Convert the saved plan 1:1 to `docs/plans/<same-stem>.html` and add or refresh the entry in `docs/plans/index.html`. Regenerate that HTML after every later plan edit, including TODO checkoffs. Do not hand-edit the HTML.
- Commit the new plan file alone, before any implementation commit. Track `plans/` in git. Do not add `plans/` to `.gitignore`.
- After each later edit, stage and commit that file before the next edit. One file per commit unless `git/commit-atomicity.mdc` names an exception. A TODO checkoff goes in the same commit as the change that completes that TODO.
- Commit messages use the ISO 26262 template in `commit-template.mdc`. This repository is the requirements tree, so include `Requirements:` on every commit. Use `Requirements: N/A` until a commit specifies, implements, or verifies a requirement ID.
- Configure git `user.name` as `"$(whoami) | Cursor.sh | Grok 4.7"` and `user.email` as `"$(whoami)@$(hostname).local"` before committing.
- Push after each commit because remote `origin` exists.
- This repository is the requirements set. It will be checked out as a submodule at `reqs/` in the development project. StrictDoc sources therefore live at this repo root (`srs/`, `sss/`, `sdd/`, `irs/`, `tp/`, `td/`, `ocd/`), not under a nested `reqs/` folder. Generated StrictDoc HTML goes under this repo's `docs/`. Requirement UIDs use MIL-STD-498 series IDs. Titles stay English. Body fields contain English then German.
- Use strictdoc-mcp for StrictDoc operations when the server is available.
- Do not modify `third-party/simulink_DEVKIT-MPC5744P`. Leave the already staged submodule addition for the user unless a later instruction says to commit it.

## Decisions already taken

- Safety: **QM**. ISO 26262 process and V-model work products, no ASIL claim. Matches [docs/design/index.html](docs/design/index.html) Rev 0.2.
- Behavior: design-spec I/O, XCP, FreeRTOS, RGB, and bring-up tests stay normative.
- Blocks: every Simulink hardware/board block shall come from the Path A library in the submodule [third-party/simulink_DEVKIT-MPC5744P](third-party/simulink_DEVKIT-MPC5744P) (`devkit_MPC5744P_tlc`). Path B (`devkit_MPC5744P_coder`) is out of scope.
- Target: accept the library **GRT** system target `devkit_MPC5744P_tlc.tlc`. Do not require ERT or Simulink PIL.
- Exclusions stay: SPI, I2C, DMA, DMAMUX, destructive flash, fault injection. Library SPI/eDMA/SENT/LIN blocks shall not be used unless a later requirement needs them.
- Deliverables: each accepted build shall produce `.elf`, `.hex`, `.a2l`, and `.dbc`.
- This Build writes requirements and test documents only. It does not implement firmware.
- Layout: document-type folders at the repository root so the parent development project sees `reqs/srs/SRS001.sdoc`, not `reqs/reqs/srs/SRS001.sdoc`.

## Source facts that shape the set

Design spec section 2 lists ARCH/IO/XCP/RT/ALG/RGB/SAFE items. Project rules require MIL-STD-498 IDs (`SRS001`, `SSS001`, …) for system-level requirements. Design IDs stay as source tags in comments, not as UIDs.

Conflicts to record as derived requirements, not silent rewrites:

- Spec ARCH-002 says ERT; library target is GRT. Hybrid decision: GRT.
- Spec asks for MIL/SIL/PIL; library dropped Embedded Coder PIL/SIL. Verify with host simulation, generated-code host checks, and target tests.
- Spec names eight application tasks. Library FreeRTOS runtime is one task per model rate. Requirements shall keep the spec periods, priorities intent, absolute release, and deadline reporting, and shall allocate them onto the library runtime plus any extra application tasks the spec still needs (XCP event task, diagnostics).
- Spec compare outputs: library has `etimer_pwm` and `etimer_capture`, no dedicated compare block. SDD shall map COMPARE0/COMPARE1 onto library eTimer PWM/output capability after pin review.
- Spec four trace GPIOs: library has `digital_output`. Trace shall use those blocks or a documented HAL hook that still uses library GPIO, with disabled/application/scheduler modes.
- Spec XCP IDs CRO `0x555` / CRM `0x556` and heartbeat `0x100`. Library examples often use `0x7E0`/`0x7E1`. This project shall require the design IDs.
- [docs/design/pins.csv](docs/design/pins.csv) is provisional. Pin requirements shall require schematic verification before wiring tests.
- Quantitative PWM/ADC/timing tolerances are TBD in the spec. Test descriptions shall name the measurement and leave the numeric budget as an open verification parameter until clock and ADC data are recorded.

## Document set

This repository is the requirements submodule. Document-type folders sit at the repository root. When the development project checks this repo out at `reqs/`, sources appear as `reqs/srs/SRS001.sdoc`. Do not create a nested `reqs/` directory in this repo.

StrictDoc HTML for this standalone repo goes under `docs/`. Keep [docs/design/](docs/design/) unchanged. Add `strictdoc.toml` with `html_root = "docs"`. The parent development project may later publish the same sources under its own `docs/reqs/`.

```mermaid
flowchart TB
  designSpec[docs/design Rev 0.2]
  ocd[OCD001 Item definition]
  srs[SRS001 System requirements]
  irs[IRS001 Interfaces]
  sss[SSS001 Software requirements]
  sdd[SDD001 Software design]
  tp[TP001 Verification plan]
  tdUnit[TD001 Host and unit tests]
  tdInt[TD002 Integration tests]
  tdTgt[TD003 Target bring-up tests]
  tdAcc[TD004 Deliverable acceptance]
  designSpec --> ocd --> srs
  srs --> irs
  srs --> sss --> sdd
  srs --> tp
  sss --> tp
  tp --> tdUnit --> tdInt --> tdTgt --> tdAcc
```

Files to add at the repository root:

- `ocd/OCD001.sdoc` — QM item definition: DEVKIT-MPC5744P Rev E, single e200 core, J-header I/O, XCP host, no vehicle item, no ASIL.
- `srs/SRS001.sdoc` — system requirements covering ARCH, IO, XCP, RT, ALG, RGB, SAFE, deliverables, TLC-library-only blocks, GRT target, SPI/DMA exclusions.
- `irs/IRS001.sdoc` — pin table from `pins.csv`, CAN0/CAN1, UART, XCP CRO/CRM, A2L, DBC, OpenSDA flash of HEX.
- `sss/SSS001.sdoc` — software requirements: FreeRTOS, library S-Function/TLC blocks, host mock (no MCU registers), generated code does not own an independent scheduler beyond the library runtime contract, A2L from ELF, DBC generation, range-checked calibrations.
- `sdd/SDD001.sdoc` — allocation of each design function to a named `devkit_MPC5744P_tlc` block, sample times, XCP measurements/calibrations from spec tables, task/rate mapping.
- `tp/TP001.sdoc` — V-model verification plan: inspection, host, integration, target, acceptance; evidence list (firmware hash, calibration snapshot, analyzer, CAN log, A2L, DBC, HEX).
- `td/TD001.sdoc` — host/unit checks: library block usage, host simulation, calibration bounds, A2L vs ELF.
- `td/TD002.sdoc` — integration: generated code, FreeRTOS rates, XCP polling/DAQ, DBC vs CAN IDs, HEX vs ELF image.
- `td/TD003.sdoc` — target tests from spec section 9: pin review, PWM, capture loopback, GPIO 16 patterns, ADC, UART, CAN, scheduling traces, watchdog, RGB.
- `td/TD004.sdoc` — acceptance that the four artifacts exist, match, and flash/load.

Each requirement: English `TITLE`; `STATEMENT`/`RATIONALE`/`COMMENT` English then German; `RELATIONS` Parent for V-model trace; verification method in COMMENT. Test nodes parent to the requirements they check.

ID scheme: `OCD001`, `SRS001`… or sectioned `SRS001` with child UIDs `SRS001-01` only if needed. Prefer sequential MIL-STD-498 IDs across each document (`SRS001`, `SRS002`, …) as in the project rule examples.

## Authoring and publish steps

1. Save the plan to `plans/`, generate `docs/plans/` HTML and the plans index, commit the plan file alone, then push.
2. Add `strictdoc.toml` and the top-level document files (`ocd/`, `srs/`, `irs/`, `sss/`, `sdd/`, `tp/`, `td/`). One file per commit. Check off the matching plan TODO in that same commit when the TODO is complete, then regenerate the plan HTML.
3. Write documents in V-model order: OCD, SRS, IRS, SSS, SDD, TP, then TD001–TD004.
4. Export HTML with strictdoc-mcp `strictdoc_export` into `docs/`, without touching `docs/design/`.
5. Confirm every SRS/SSS/IRS item has at least one TP/TD child, and every TD parents a requirement.
6. Do not modify the third-party submodule contents.

## Questions for you

Recommended defaults are in brackets. Reply with changes, or accept the plan to use the defaults.

1. Confirm this Build is **requirements and test documents only**, with no firmware, models, or Makefile in this repo. [Yes]
2. Keep Path B / System objects **forbidden**, even though they exist in the submodule. [Yes]
3. Pin allocation: write `pins.csv` into IRS as **provisional**, and make schematic/QSG verification a gate before target wiring tests. [Yes]
4. Missing numeric tolerances (PWM error, ADC error, jitter): record the measurement method now and leave the pass/fail number as an **open parameter** until clock/ADC data exist. [Yes]
5. COMPARE0/COMPARE1: map to library **eTimer PWM** blocks on PA7/PA8 unless pin review finds a better library block. [Yes]
6. Trace GPIOs: implement with library **digital_output** on PF4–PF7, modes disabled/application/scheduler. [Yes]
7. FreeRTOS: keep spec periods (1/5/10/20/100/1000 ms) as model rates, and add extra tasks only where the library runtime cannot host XCP event handling or diagnostics. [Yes]
8. XCP IDs: **must** be CRO 0x555, CRM/DTO 0x556, heartbeat 0x100, even if library examples use other IDs. [Yes]
9. DBC: generate from the same CAN map as the firmware (heartbeat, XCP CRO/DTO, CAN1 application frames) and fail acceptance if DBC IDs disagree with IRS. [Yes]
10. Dual language: English titles, English then German bodies, per project rule. [Yes]
11. HTML: publish StrictDoc at `docs/index.html` in this requirements repo and leave `docs/design/` as the design archive. The parent development project can republish under `docs/reqs/` after the submodule is added. [Yes]
15. Sources stay at this repo root (`srs/`, `sss/`, …) because this repo will be the `reqs/` submodule. [Yes]
12. Watchdog timeout, RGB LED polarity, and onboard switch pads: keep as **open issues** copied from spec section 10, with tests that cannot pass until those values are confirmed. [Yes]
13. MATLAB/toolchain versions: require them to be **pinned in SSS** before implementation, without inventing version numbers now. [Yes]
14. Test documents: StrictDoc TP/TD only in this Build; no executable MATLAB/C tests yet. [Yes]

## Out of scope

- Firmware, Simulink models, HAL, or flashing
- Editing `third-party/simulink_DEVKIT-MPC5744P`
- Claiming ASIL or ISO 26262 certification
- Using SPI, I2C, eDMA, SENT, or LIN for this application
- Creating a nested `reqs/` folder in this repository
- Adding this repository as a submodule of the development project (that happens in the parent repo)

## TODO

- [ ] Save this plan to `plans/` with a timestamped kebab-case name, convert it 1:1 to `docs/plans/`, update `docs/plans/index.html`, and commit only the plan file before any other project change
- [ ] Add `strictdoc.toml` and top-level document folders (`srs/`, `sss/`, `sdd/`, `irs/`, `tp/`, `td/`, `ocd/`); keep `docs/design` unchanged
- [ ] Write OCD001 item definition and SRS system requirements from the design spec, QM, library, and four deliverables
- [ ] Write IRS interfaces, SSS software requirements, and SDD allocation onto `devkit_MPC5744P_tlc` blocks
- [ ] Write TP001 and TD001-TD004 covering host, integration, target bring-up, and elf/hex/a2l/dbc acceptance
- [ ] Export StrictDoc HTML under `docs/` and confirm bidirectional requirement-to-test trace
