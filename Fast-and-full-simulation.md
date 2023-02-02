In NEXUS there are two main ways of running a simulation: the **full** and the **fast** simulation.

In the **full** simulation scintillation photons and ionization electrons are generated and propagated through the detector, and the sensor response is registered in the output file. While the full simulation is more accurate, it is also very time-consuming and it can be unpractical for high energy events.

In the **fast** simulation, on the other hand, no scintillation photons, neither ionization electrons are produced and the output file stores only the true information of hits and particles.

Here you can find two examples of configuration files for both cases:

## Full simulation
### init file
<img width="403" alt="image" src="https://user-images.githubusercontent.com/8114436/216378974-c9a47c44-6e5e-4e69-8988-851ef199b52c.png">

### config file
<img width="336" alt="image" src="https://user-images.githubusercontent.com/8114436/216379380-ee6a7dc5-9988-4a88-bd07-8592df8f988d.png">


## Fast simulation
### init file
<img width="404" alt="image" src="https://user-images.githubusercontent.com/8114436/216379334-47584033-8918-4791-9961-189d87d33acd.png">

### config file
<img width="362" alt="image" src="https://user-images.githubusercontent.com/8114436/216379740-34bd07b2-34ee-49d3-9a10-762bdcf4723f.png">

For more information on the parameters of the configuration files, please, refer to the slides of [the nexus course](https://next.ific.uv.es/DocDB/0013/001329/002/NexusCourseDay2.pdf).