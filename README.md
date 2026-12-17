# alpha-particle_detector_enclosure
This repository contains the different design versions and STL files of a 3D-printable enclosure developed for a semiportable alpha-particle detector. The enclosure was designed as part of the course Design, Prototyping and Fabrication for the 21st Century Scientist, during my PhD studies at the University of Manitoba.

The design aims to house and protect the detector electronics in a compact, portable, and modular enclosure. It features a removable PCB compartment to facilitate modifications and the application of aluminum foil for electromagnetic interference (EMI) shielding. It also includes a removable cover to protect the exposed silicon photodiode when the detector is not in use.

The enclosure was designed using CAD and intended to be fabricated using fused filament fabrication (FFF) 3D printing.

The detector electronics are based on the open-source DIY Particle Detector project by OZEL: https://github.com/ozel/DIY_particle_detector.

This repository documents the evolution of the enclosure design and provides the corresponding 3D-printable STL files for each version.


<img width="350" height="225" alt="3D0A7492-5084-451B-8256-7DF4918609A5_1_201_a" src="https://github.com/user-attachments/assets/be4e4f12-3a46-480d-9e96-d39789aaadce" />

<img width="350" height="225" alt="DD74AA0F-60AE-4813-945F-60168F439CB6_1_201_a" src="https://github.com/user-attachments/assets/0c1f325f-004b-4b46-81a7-e792401ba856" />

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Enclosure Components

All components are designed to be fabricated using FFF 3D printing. The provided STL files should be imported into a slicer software for preparation and printing.

1. Master Case – Bottom

File: Assembly Master Bottom.stl

The bottom section of the main enclosure. It houses the detector assembly, including the removable PCB compartment and battery. It provides the main structural support for the detector and includes dedicated channels for cable routing and the power switch.

2. Master Case – Top

File: Assembly Master Top.stl

The upper section of the main enclosure. It closes the housing and provides a protective cover for the internal components. It is designed to fit with the bottom section to form the main detector enclosure.

3. PCB Compartment – Bottom

File: Assembly PCB Bottom.stl

The bottom section of the removable PCB compartment, designed to accommodate the detector electronics. This compartment is intended to be covered internally with aluminum foil to provide electromagnetic interference (EMI) shielding. The effectiveness of this shielding arrangement is still being tested and evaluated.

4. PCB Compartment – Top

File: Assembly PCB top.stl

The cover of the removable PCB compartment. It closes the electronics housing and completes the enclosure intended for aluminum-foil shielding. The compartment can be removed from the main case to facilitate access to the electronics, maintenance, and future modifications.

5. Photodiode Cover

File: Photodiode Cover.stl

A removable protective cover designed to fit over the photodiode area of the main enclosure. It protects the exposed silicon photodiode from physical damage when the detector is not in use. The cover should be removed during measurements to expose the photodiode to incoming alpha particles.

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

3D Printing Files

The repository includes both pre-sliced G-code and STL files:

  -G-code (.bgcode): A ready-to-print file generated for the Original Prusa MK4S using PLA, a 0.4 mm nozzle, and a 0.20 mm layer height. It is included for convenience.

  -STL files (.stl): The individual enclosure components are provided as STL files, allowing users to import them into their preferred slicer and customize the printing settings.

Recommended Printing Settings

  -Printer: Original Prusa MK4S

  -Material: PLA

  -Nozzle diameter: 0.4 mm

  -Layer height: 0.20 mm

  -Nozzle temperature: 220 °C

  -Bed temperature: 60 °C

  -Infill density: 15% - 20%

  -Supports: Organic supports enabled

  -Brim: Disabled

Nozzle recommendation: A 0.4 mm nozzle works for printing the enclosure. However, a 0.25 mm nozzle is recommended for improved detail and dimensional accuracy, particularly for the threaded holes used to attach the PCB enclosure to the master enclosure.

The provided G-code corresponds to the specific printing configuration above. Printing time and material consumption may vary depending on the printer and settings used.

<img width="350" height="225" alt="image" src="https://github.com/user-attachments/assets/4a8edf98-40f1-4234-a9e9-7d9390985448" />


