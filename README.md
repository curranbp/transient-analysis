# Islanded Generator Transient Analysis

A single-page browser tool for simulating the transient performance of a synchronous generator supplying an islanded system (microgrid). There is no build step and no server.

The current release is **`transient-analysis_RevC.html`**. `index.html` redirects to it, so the GitHub Pages root link always opens the current revision. Earlier revisions stay in the repository (`transient-analysis_RevA.html`, `transient-analysis_RevB.html`).

| Revision | Changes |
|---|---|
| C | Motor operation moved to the Events tab: Motor start, Motor trip (disconnect) and Motor running from t = 0 events for each motor; motor cards hold only motor data; older project files convert automatically |
| B | Min/max labels placed clear of the plotted data, with leader arrows where needed; independent per-chart Min and Max toggles |
| A | First release |

## What it models

- **Generator** – 6th-order (subtransient) machine model in the rotor reference frame, with ratings, reactances, time constants, inertia H and damping D.
- **Governor** – generic isochronous PI, droop and fixed-Pm controls, plus TGOV1, IEEEG1 (single shaft), GAST, GGOV1, DEGOV1 and HYGOV.
- **Excitation** – IEEE 421.5-2016 types DC1C, DC2C, DC4C, AC1C, AC2C, AC4C–AC8C, ST1C and ST3C–ST6C, plus SEXS and manual (fixed field voltage).
- **Load** – ZIP load (constant impedance / current / power) with frequency sensitivity, supplied through a feeder impedance.
- **Induction motors** – up to 8 motors specified by HP, efficiency, power factor, poles and inertia constant H. Each uses a tunable equivalent circuit with running and locked-rotor rotor parameters, a fan/linear/constant load torque, and across-the-line or autotransformer starting. Motors are started, tripped or run from t = 0 on the islanded generator through motor events on the Events tab, and each start can be compared against a stiff source on the Motors tab.
- **Events** – load steps, three-phase faults at the generator terminals or the load bus, AVR, speed and power setpoint steps, and motor start, trip and running-from-t = 0 events.

The timestep and integrator (RK4, Heun or Euler) are configurable. Outputs are terminal and load-bus voltage, frequency, stator current, P/Q and mechanical power, field voltage and current, and motor speed and current, with summary results (frequency nadir, ROCOF, voltage range, peak current).

## Project files and reports

- **Project info** – project name, client number, task number, document number and revision. Default file names are
  `<client>-<task>-calc-<document> Rev<revision> <project name> transient study`.
- **Project files** – save as JSON or CSV, and open either format again. A project file holds the project details and every generator, governor, AVR, motor, load and event setting, including the values entered for each governor and AVR model type. The CSV uses `section,key,value` rows, so it can be reviewed or edited in Excel.
- **Reports** – export results to PDF (generated in the browser with jsPDF) or to CSV.

## Limitations

This is an RMS (phasor) simulation:

- no magnetic saturation
- network reactances held at nominal frequency
- no stator DC offset (fault currents are symmetrical RMS)
- excitation limiters, PSS inputs and load compensation are not modelled

Sample parameters are typical values tuned to behave sensibly on the default machine. Replace them with your unit's data before relying on results.
