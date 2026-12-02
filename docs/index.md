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

### 0. Top level: AO and system specs Vincent (and everyone) needs to know about?

- Sizes of everything
- Latency budget
- Error budget
- RTC hardware?

### 1. Configuration

Defining _moka_ (or, alternatively, CACAOv1) pipelines, defining their configuration and boudaries.

!!! info "P1: Main LGS pipeline"
    ```text
    Nuvu acquisition        -> 
        Pixel calibration     ->
            Centroider          ->
                MVM               ->
                    Modal control   ->
                        MVM
    ```

    Annex plans:
    - Regular AO calibration: `takedark`, `takeref`, masking, etc.
    - Regular AO operations: gain, leak, modal control parameters, etc.
    - Calibration plans: re-generate and reload actuator matrix. **Needed real-time** ?


!!! warning "F1: loader required for P1"
    F1: RT loader for control matrices
    - Currently not available without a process Runstop() -> matrix load -> Runstart(); can be <1sec, but not RT.
    - Obvious venue for RT: ping-pong protected loaded buffers, with a paced loader from SHM (exists from ULTIMATE)

!!! warning "F2: algorithmy -- matrix updates"
    F2: define the interface clearly -- what does the wozzle mirror actually provide ? Which algorithms are used, and how is the matrix recomputation done.
    - This computation can be an FPS, doesn't need to.
    - All it needs to be is a custom moka plan, and invokable for the pipeline (or scheduled).

!!! warning "F3: centroide required for P1"
    F3: needs a shack-hartmann centroider
    - Exists for ULTIMATE, KALAO, ARTAO... at least in 3 CACAO forks. Probably in CompactAO as well.
    - Pick and choose; most likely TCOG is readily available
    - Probably we want an associated GUI.


!!! info "P2: Main BMC Egress"
    ```text
    DM combinator ->
        BMC driver
    ```
    - DM combinator adds up all frames with ~5us polling rounds (optimizations available, many features available, but mostly for high contrast).
    - BMC driver available

!!! warning "D1: egress driver and simulator as MILK CUs"
    Title says it all; there's an easy template here.

    Contract TBC if the DMComb does the pre-shaping + limits + dtype or if the driver does it (or a mix of both)

!!! info "P3 TT projection + LGS FSM beam stabilizer"
    ```text
    MVM (project slopes onto tip-tilt) ->
        AO controller ?               ->
            LGS FSM driver
    Update rates? Integral control needed? Feedback, feedforward?

!!! info "P4 TT projection + OIM TTM"
    ```text
    MVM (project BMC onto tip-tilt) ->
        AO controller ?               ->
            DM combinator               ->
                OIM TTM driver
    ```
    Update rates? Integral control needed? Feedback, feedforward?
    Calibration can be made statically, we know how to project the BMC on tip-tilt.

!!! warning "D2 & D3: egress drivers ?"
    For OIM TTM and LGS FSM; up to manufacturers SDK.

Tasks noted:
- Memory recollection from the workdir. Modifications from FPS control should be retrieved at deploy time, as they currently are?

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

### 4. Integration-oriented info/interfaces & global daemons

- Real-time audit
- SHM server
- EPICS command server into MILK/MOKA
- DB system or mockup thereof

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