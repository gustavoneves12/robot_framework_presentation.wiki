# Syskit - System Management Kit

* Code layer which simplifies the Roby plan manager
* Plan, execute and monitor the robot actions
* Allow a high-level integration of the robot components
* The Robot design and integration is defined as a **bundles**
* **Bundles** are collection of Syskit models and are placed in the folder `bundles/`
* **Bundles** have the following folder structure

``` bash
- config          # configuration folder
  - orogen        # store the orogen components configurations
  - robots        # store the robot configurations
- models          # system robot model
  - actions       # define the robot actions
  - compositions  # binding components
  - devices       # device that communicate with the external world
  - orogen        # extension for orogen component
  - profiles      # define robot jobs and set the compositions parameters
  - services      # represents an interface for a type
  - tasks         # define Roby tasks
```

Below you have a hypothetical example showing how to create a bundle.

### Creating a bundle

The bundle folder structure is created using the following instructions:

```base
cd bundles/             # go to the bundles folder
mkdir simple_auv        # create the simple_auv bundle
cd simple_auv           # navigate to simple_auv folder
syskit init simple_auv  # init the simple_auv bundle
```

### Defining a robot

The robots are Ruby files with the robot's configuration and description.

Usually, it is created a robot for the real world and a robot for the simulation.

```
syskit gen robot live  # create real world simulation
```

```
syskit gen robot gazebo  # create real world simulation
```

### Service

### Device

### Composition

### Profile

### Actions