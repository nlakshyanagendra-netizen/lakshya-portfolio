# EEE Learning Roadmap

A practical self-study path alongside the NIT Trichy EEE curriculum. Treat this as a map, not a race: learn the foundations, build small things, then branch into a specialisation.

## 1. The branching map

```text
                         EEE CORE
                            |
       +--------------------+---------------------+
       |                    |                     |
  Mathematics &         Electrical           Computing &
  Physics               Foundations          Programming
       |                    |                     |
  Calculus              Circuit Theory        C / Python
  Linear Algebra        Network Analysis      Data Structures
  Differential Eqns     Electromagnetics      Numerical Methods
  Probability           Machines              Git + Linux
       |                    |                     |
       +----------+---------+---------------------+
                  |
             EEE SPECIALISATIONS
                  |
   +--------------+---------------+----------------+----------------+
   |              |               |                |
 Power &       Electronics     Control &       Signals &
 Energy        & VLSI           Automation      Communications
   |              |               |                |
 Power systems  Analog design   Classical ctrl   Signals & systems
 Machines       Digital logic   State-space      DSP
 Power electronics VLSI/ASIC     Robotics         Communication systems
 Renewable energy Embedded      Mechatronics     RF / antennas
   |
   +--------------------+
                        |
              CROSS-DOMAIN PATHS
                        |
          +-------------+--------------+
          |             |              |
       EVs & BMS    Smart grids     Robotics /
       Drives       + storage       Embedded systems
```

## 2. Recommended order

### Stage A — Foundations
1. Engineering mathematics: calculus, linear algebra, differential equations, complex numbers, probability.
2. Physics: mechanics, electricity and magnetism, waves, semiconductor basics.
3. Programming: C fundamentals, Python, basic data structures, Git, and Linux.

**Build:** a circuit calculator, a numerical solver, and a small data-plotting project.

### Stage B — Core EEE
1. Circuit theory: KCL/KVL, network theorems, transient response, AC analysis.
2. Analog electronics: diodes, BJTs, MOSFETs, biasing, op-amps.
3. Digital electronics: Boolean algebra, combinational and sequential logic, FSMs.
4. Electrical machines: transformers, induction machines, synchronous machines, DC machines.
5. Electromagnetics: fields, waves, transmission lines.
6. Signals and systems: convolution, Fourier and Laplace transforms, sampling.

**Build:** op-amp circuits, a digital counter/FSM, a motor-characterisation setup, and signal visualisations.

### Stage C — Choose a main branch

#### Power, energy and drives
Prerequisites: circuit theory, machines, power electronics, control.
- Power systems and protection
- Power converters and inverters
- Electric drives and motor control
- Renewable integration, batteries and energy storage
- Smart grids and power-system analysis

Project ideas: DC-DC converter simulation, inverter controller, motor speed controller, battery-monitoring system.

#### Electronics, semiconductors and VLSI
Prerequisites: analog electronics, digital logic, semiconductor devices.
- CMOS fundamentals
- Analog and mixed-signal design
- Verilog/SystemVerilog and digital design
- Computer architecture
- Physical design and verification

Project ideas: UART/SPI controller in Verilog, simple RISC-style CPU, op-amp design study.

#### Control, automation and robotics
Prerequisites: differential equations, linear algebra, signals, programming.
- Feedback and classical control
- State-space methods and modern control
- Estimation and filtering
- Sensors, actuators and motor control
- Robotics and autonomous systems

Project ideas: PID motor controller, inverted-pendulum simulation, sensor-fusion robot.

#### Signals, communications and DSP
Prerequisites: signals and systems, probability, linear algebra.
- Discrete-time signals and systems
- Digital signal processing
- Random processes and information theory
- Analog/digital communications
- RF, antennas and wireless systems

Project ideas: audio equaliser, digital modulation simulator, spectrum analyser.

#### Embedded systems and computer engineering
Prerequisites: C, digital electronics, computer architecture.
- Microcontrollers and peripherals
- Embedded C and RTOS concepts
- Computer architecture and interfacing
- FPGA prototyping
- Embedded networking and IoT

Project ideas: data logger, sensor node, motor-control firmware, FPGA peripheral.

## 3. How to study each topic

For every topic, follow this loop:

1. **Understand:** learn the physical idea and the assumptions behind the equations.
2. **Derive:** reproduce the important equations yourself.
3. **Solve:** do textbook and tutorial problems without looking at solutions first.
4. **Simulate:** use Python, LTspice, MATLAB/Octave, or a suitable HDL simulator.
5. **Build:** make one small practical implementation.
6. **Document:** keep a short note of what worked, what failed, and what you learned.

## 4. A realistic weekly rhythm

- 3 sessions: current semester concepts and problem solving.
- 1 session: programming / simulation.
- 1 session: project work.
- 1 short review: revise formulas, derivations, and mistakes.

During exam weeks, prioritise your courses. The roadmap is a long-term guide, not another deadline generator.

## 5. Tools worth becoming comfortable with

- **Python:** NumPy, SciPy, Matplotlib.
- **Circuit simulation:** LTspice.
- **Numerical computing:** GNU Octave or MATLAB if available.
- **Digital design:** Verilog/SystemVerilog and an HDL simulator.
- **Embedded:** PlatformIO, Arduino tooling, and vendor IDEs as needed.
- **Workflow:** Git, GitHub, Linux terminal, VS Code.

## 6. Choosing a branch

Do not choose only because a field sounds fashionable. Try one small project from at least two branches. Compare what you enjoyed: mathematical modelling, hardware debugging, coding, lab work, or system-level design. Then go deeper in one branch while keeping the EEE core strong.

**North star:** strong fundamentals + demonstrable projects + clear technical documentation.
