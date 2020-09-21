The user can specify how nexus behaves in a per Run / Event / Tracking / Stepping / Stacking basis, via configuration parameters.

These parameters must be set into the ".init" file, and in case anyone had associated parameters, they should be added in the ".config" file.

Following, we enumerate the name of the corresponding parameters together with their available options, and their meanings. 

* **/Actions/RegisterRunAction**

> [_DEFAULT_] -> Just prints RUN start / end messages.

* **/Actions/RegisterEventAction**

> [_DEFAULT_] -> It prints the number of simulated events and It stores the events whose deposited energy is between certain limits: Stored if: (Edep > energy_threshold) & (Edep < energy_max).
>
> The way to set the energy limits is by adding in the ".config" file:
> /Actions/DefaultEventAction/energy_threshold 2.3 MeV
> /Actions/DefaultEventAction/energy_max       3.0 MeV
>
> Hint !! When simulating events with Edep = 0. (when simulating scintillation light for instance), this option won't store any event, as their Edep won't fulfill (Edep > 0.0). In these cases, use the "SAVE_ALL" option.
>
> [_SAVE_ALL_] -> It prints the number of simulated events and store them independently of the deposited energy.
>
> [_MUONS_] -> Based on DEFAULT action, and modified to generate control histograms related with muons generation.

* **/Actions/RegisterTrackingAction**

> [_DEFAULT_] -> It stores all the trajectories except those from optical photons and ionization electrons.
>
> [_OPTICAL_] -> It stores all the trajectories, included those from optical photons and ionization electrons. They yield much bigger output files than DEFAULT option.
>
> [_VALIDATION_] -> Based on DEFAULT action, it saves ROOT histograms with the energy of the gammas produced in the simulation. Its purpose is to compare these histograms across different versions of GEANT4.

* **/Actions/RegisterSteppingAction**

> [_ANALYSYS_] -> It prints the total number of photons detected by all kinds of photosensors at the end of the run.
>
> [_SAVE_ALL_] -> It stores all the steps information of the specified particles in the specified volumes. It yields huge output files.
>
> The way to set the list of particles and volumes is by adding in the ".config" file:
>/Actions/SaveAllSteppingAction/select_particle e-
>/Actions/SaveAllSteppingAction/select_particle gamma
>/Actions/SaveAllSteppingAction/select_volume   ACTIVE     #    full match
>/Actions/SaveAllSteppingAction/select_volume   BUFFER     # partial match

* **/Actions/RegisterStackingAction**

> [_DEFAULT_] -> Not used by the moment.


