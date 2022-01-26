The user can specify how nexus behaves in a per Run / Event / Tracking / Stepping / Stacking basis, via configuration parameters.

These parameters must be set into the ".init" file, and in case anyone had associated parameters, they should be added in the ".config" file.

In the following, we enumerate the different classes together with their available options, and their meanings. 

* **/nexus/RegisterRunAction**

> [_DefaultRunAction_] -> Just prints RUN start / end messages.

* **/nexus/RegisterEventAction**

> [_DefaultEventAction_] -> It prints the number of simulated events and it stores the events whose deposited energy (Edep) is between certain limits: (Edep > energy_threshold) & (Edep < energy_max).
>
> The way to set the energy limits is by adding in the ".config" file:
> /Actions/DefaultEventAction/energy_threshold 2.3 MeV
> /Actions/DefaultEventAction/max_energy       3.0 MeV
>
> Notice that, when simulating events with Edep = 0. (when simulating scintillation light for instance), this option won't store any event, as their Edep won't fulfill (Edep > 0.0). In these cases, use the "SaveAllEventAction" option.
>
> [_SaveAllEventAction_] -> It prints the number of simulated events and store them independently of the deposited energy.
>
> [_MuonsEventAction_] -> Based on the Default action, and modified to generate control histograms related with muons generation.

* **/nexus/RegisterTrackingAction**

> [_DefaultTrackingAction_] -> It stores all the trajectories except those from optical photons and ionization electrons.
>
> [_OpticalTrackingAction_] -> It stores all the trajectories, included those from optical photons and ionization electrons. They yield much bigger output files than DefaultTrackingAction option.
>
> [_ValidationTrackingAction_] -> Based on the Default action, it saves ROOT histograms with the energy of the gammas produced in the simulation. Its purpose is to compare these histograms across different versions of GEANT4.

* **/nexus/RegisterSteppingAction**

> [_AnalysisSteppingAction_] -> It prints the total number of photons detected by all kinds of photosensors at the end of the run.
>
> [_SaveAllSteppingAction_] -> It stores all the steps information of the specified particles in the specified volumes. It yields huge output files.
>
> The way to set the list of particles and volumes is by adding in the ".config" file:
>/Actions/SaveAllSteppingAction/select_particle e-
>/Actions/SaveAllSteppingAction/select_particle gamma
>/Actions/SaveAllSteppingAction/select_volume   ACTIVE     #    full match
>/Actions/SaveAllSteppingAction/select_volume   BUFFER     # partial match

* **/nexus/RegisterStackingAction**

> [_DefaultStackingAction_] -> Not used at the moment.


