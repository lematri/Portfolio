# Interdigitated Electrode Capacitive Sensor for Cell Growth Monitoring: Simulation and Printing

Research internship, [University of kent] (December 2024 to Feburary 2025)

## Summary
- **Sensor:** interdigitated electrode (IDE) capacitive sensor with 3 fingers per electrode, on a polyimide Petri dish base
- **Simulation:** electrostatic simulation in CST Studio Suite, with the dish filled with nutrient broth, giving the electric field, potential distribution and capacitance matrix
- **Result:** mutual capacitance of about 35 pF between the two electrodes
- **Fabrication:** printed using a Voltera V-One direct-write PCB printer
- **Application:** monitoring human cell growth in a Petri dish filled with nutrient broth

## Motivation
This project was inspired by FinalSpark's Neuroplatform, a biocomputing system that uses living human brain organoids placed on multi electrode arrays (Jordan et al., 2024). The paper sparked my interest in how electrodes are designed to interface with biological systems, which led to this project on simulating and printing an interdigitated electrode capacitive sensor.

The sensor was designed to monitor human cell growth in a Petri dish. As cells grow and cover the electrodes, they change the electric field between the electrode fingers, which changes the measured capacitance. The circular base was designed to fit inside the dish.

## My Role
I carried out this project under the supervision of Viktorija Makavoraite, who oversaw the work and demonstrated the PCB printer.
- Designed the interdigitated electrode geometry in CST Studio Suite
- Set up the electrostatic simulation, including the materials, nutrient broth, boundary box and electrode potentials
- Ran the simulations and extracted the electric field, potential distribution and capacitance matrix
- Explored how finger width, height and gap affect capacitance in simulation before settling on the final design
- Prepared the design for printing and learned how direct-write PCB printing works through a demonstration

## Sensor Model
- Two interdigitated electrodes (Pos and Neg), each with 3 fingers
- Electrodes placed on the bottom of a Petri dish, modelled as polyimide (relative permittivity 3.5, loss tangent 0.0027)
- Petri dish filled with nutrient broth, modelled with a relative permittivity of 1
- Model geometry spans z = 0 to z = 0.1 mm
- Placed inside a bounding box of air for the electrostatic solver
- The electrode dimensions and material values were chosen to give a capacitance similar to real interdigitated electrode sensors, which are usually in the picofarad range

## Simulation

### Setup
- Electrodes set to +0.5 V and -0.5 V, giving a 1 V potential difference
- Adaptive meshing run for 6 passes, so the solution was refined until it settled

### Electric Field and Potential
- The field is strongest in the gaps between the electrode fingers, which is the sensing region of an IDE sensor
- The strongest field was about 1077 V/m, at a point near the electrodes

### Capacitance Matrix
| | Neg | Pos |
|---|---|---|
| **Neg** | 39.5 pF | -35.0 pF |
| **Pos** | -35.0 pF | 39.1 pF |

- The diagonal values are each electrode's self-capacitance (39.5 pF and 39.1 pF)
- The off diagonal value gives the mutual capacitance between the electrodes, about 35.0 pF, which is the value that changes when the sensor is used

## Fabrication
- The sensor design was printed with a Voltera V-One direct-write PCB printer using conductive ink

## Images

**1. Sensor model in CST Studio Suite**
Interdigitated electrodes on the polyimide Petri dish base, inside the bounding box used by the electrostatic solver.

![Sensor model in CST](images/sensor_model.png)

**2. Electric field**
Electric field vectors across the sensor, strongest in the gaps between the electrode fingers.

![Electric field](images/electric_field.png)

**3. Electric potential distribution**
Potential across the sensor surface, with the positive electrode (+0.5 V) in red and the negative electrode (-0.5 V) in blue.

![Electric potential distribution](images/potential.png)

**4. Capacitance matrix results**
Self and mutual capacitance values from the electrostatic solver.

![Capacitance matrix results](images/capacitance_matrix.png)

**5. Electrode port setup**
Schematic view showing the Pos and Neg potential ports assigned to the two electrodes.

![Electrode port setup](images/schematic_view.png)

**6. Adaptive meshing**
Degrees of freedom across the 6 adaptive meshing passes.

![Adaptive meshing](images/adaptive_meshing.png)

**7. Direct-write PCB printer**
The Voltera V-One printer used to print the sensor design with conductive ink.

![PCB printer](images/printer.png)

## Limitations
- The printed sensor's capacitance wasn't measured, so the simulated value hasn't been compared against a real sensor yet
- The broth was given a relative permittivity of 1, the same as air. Real nutrient broth is mostly water, which has a relative permittivity of around 80, so the capacitance in use would be higher than 35 pF
- The electrostatic solver only uses permittivity. Real nutrient broth contains salts and conducts electricity, which this simulation doesn't capture
- Cells weren't included in the model, so the change in capacitance as cells grow hasn't been estimated yet

## Future Work
- Measure the printed sensor's capacitance with an LCR meter and compare it to the 35 pF simulation
- Rerun the simulation with the broth set to the permittivity of water, to see how much the capacitance changes
- Add a thin cell layer on the electrodes in CST to estimate how much the capacitance changes as cells grow
- Repeat the finger width, height and gap study in CST and record the capacitance for each design, to show how geometry affects sensitivity
- Test the sensor in a Petri dish with nutrient broth, first without cells to get a baseline, then track how the capacitance changes as cells grow on the electrodes

## Tools
- CST Studio Suite (electrostatic solver, adaptive meshing)
- Voltera V-One direct-write PCB printer

## Reference
Jordan, F.D., Kutter, M., Comby, J.-M., Brozzi, F. and Kurtys, E. (2024) 'Open and remotely accessible Neuroplatform for research in wetware computing', *Frontiers in Artificial Intelligence*, 7, 1376042. https://doi.org/10.3389/frai.2024.1376042
