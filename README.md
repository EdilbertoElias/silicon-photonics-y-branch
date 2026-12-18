# Y-Branch Splitter (Silicon Photonics)

FDTD model of a silicon Y-branch power splitter at 1550 nm.

Part of my silicon photonics training at the Federal University of Campina Grande (UFCG), in the LIHM lab with VIRTUS-CC, 2024–2025. Simulations use the Ansys Lumerical Python API (`lumapi`), so a Lumerical license is needed to run them. Notebook comments and plot titles are in Portuguese.

`Y_Branch.ipynb` builds the Y-branch with one input and two output ports, runs the FDTD solver, and plots the field profile and the transmission to each output. `Y_Branch.dat` holds the exported S-parameters, used in the Mach-Zehnder circuit simulations ([silicon-photonics-mach-zehnder](https://github.com/EdilbertoElias/silicon-photonics-mach-zehnder)).
