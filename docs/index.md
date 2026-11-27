# MILK-spec

Specifications and design board for CACAOv2.



## Relevant repositories:

- [milk-spec](https://github.com/milk-org/milk-v2spec) -- this.
- [milk](https://github.com/milk-org/milk) -- main repo.
- [cacao](https://github.com/cacao-org/cacao) -- as an embed (not a submodule) in milk.
- [ImageStreamIO](https://github.com/milk-org/ImageStreamIO) -- as a submodule in milk.

Other info:

- [camstack](https://github.com/scexao-org/camstack) -- the command-control server for cameras on SCExAO
- [hardwaresecrets](https://github.com/scexao-org/hardwaresecrets) -- drivers & hardware linkage to ImageStreamIO.
- **XWCTk** [arxiv](https://arxiv.org/html/2608.10156v1) -- MagAO-X application layer for instrument control and CACAO RTC orchestration. May be lots to pick up there.


## SIGHT

![SIGHT RTC block diagram](resources/sight_rtc_block_diagram.png)

## Foreseen CACAOv2 -> SIGHT work packages


### 1. Configuration

Defining _moka_ pipelines, defining their configuration and boudaries.

HardwarePipe 1: LGS WFS Nuvu acq
HardwarePipe 2: DM combinator + BMC DM egress
HardwarePipe 3: TT projection + OIM TTM
HardwarePipe 4: TT projection + LGS FSM beam stabilizer

ComputePipe 1: Pixel calibration + Centroiding + Referencing + MVM1 + modal control + MVM2
ComputePipe 1': The same, but during AIT when the LGS WFS actually sees the DM.

### 2. Calibration algorithms

- Port AO cals from CACAO into MOKA layer -- a lot of calibration techniques are done
- Online matrix modification (exists in fork)
- Modify MVM for online matrix update (exists in CACAO fork)
- Centroider (both a CPU and a full GPU centroiders exist in CACAO forks)

**Calibration management**

- AO algorithm "recipes" must be developed in moka and tagged. Process X at date Y with parameters a,b,c yielded exactly these calibration products.
- Unless computationally dramatic, build easily in python; porting the CACAO default recipe is probably 1-2 days of work. Defining product tagging and traceability takes more speccing power.

### 3. Hardware integration

- Define a proper framework for hardware integrations
- Porting DM BMC driver to MILK RUNNABLES (pretty easy)
- Defining a common GUI/telemetry/control system for cameras.
- When all of the various manufacturer hardware becomes integrated in one or several MILK modules, a review of the build stack will be needed.

!!! note "Camera interfaces"
    Now this is much harder (in the sense, lots of custom actions and definitions) -- since each camera will have its own controls and parameter set.

### 4. Integration-oriented info/interfaces

- Real-time audit

### 5. Operator-oriented interfaces

- Documentation and familiarity of minimal set of features from `milk-fpsCTRL`, `milk-CTRL`, `milk-streamCTRL`.
- At minimum, a unified GUI to show the important displays, for the core LGS pipeline

!!! info "Integrating an 'App' development cycle"
    What's an app in this context ? A binding over a lower level unit (e.g. MILK compute unit, or milk pipeline), associated with control-command, database routes, and a GUI.

    When we jointly consider the information that we have some "modules" that need to do something, e.g. camera acquisition and control,
    and that we probably want these modules to offer parameters, telemetry, and a dedicated GUI, this is where I'm leaning towards
    integrating with the MagAO-x app framework as an interesting possibility.

### 6. CI/CD

- Pretty good on CI checks already
- Must define a precise release process, and version tagging