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
  - devices       # define the devices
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

```bash
syskit gen robot live   # create real world robot
syskit gen robot gazebo # create simulation robot
```

In the `Robot.requires` block it is defined the orogen components used by the robot.

This is the **live** robot definition
```ruby
Robot.requires do
    # real camera component
    Syskit.conf.use_deployment 'camera_aravis::Task' => 'camera_front'
    # real sonar component
    Syskit.conf.use_deployment 'sonar_gemini_sdk::Task' => 'sonar'
    # real component
    Syskit.conf.use_deployment 'thruster_enitech::Task' => 'thrusters'
    # cascade control
    Syskit.conf.use_deployment 'control::PIDControl' => 'world2velocity'
    Syskit.conf.use_deployment 'control::PIDControl' => 'velocity2effort'
    Syskit.conf.use_deployment 'control::PIDControl' => 'effort2thruster'
    # acoustic obstacle detection
    Syskit.conf.use_deployment 'perception::AcousticObstacleDetection'
        => 'acoustic_obstacle_detection'
    # visual obstacle detection
    Syskit.conf.use_deployment 'perception::VisualObstacleDetection'
        => 'visual_obstacle_detection'
end
```

This is the **gazebo** robot definition
```ruby
Robot.requires do
    # simulated camera
    Syskit.conf.use_deployment 'simulation::Camera' => 'camera_front'
    # simulated image sonar
    Syskit.conf.use_deployment 'simulation::ImagingSonar' => 'sonar'
    # simulated thrusters
    Syskit.conf.use_deployment 'simulation::Thrusters' => 'thrusters'
    # cascade control
    Syskit.conf.use_deployment 'control::PIDControl' => 'world2velocity'
    Syskit.conf.use_deployment 'control::PIDControl' => 'velocity2effort'
    Syskit.conf.use_deployment 'control::PIDControl' => 'effort2thruster'
    # acoustic obstacle detection
    Syskit.conf.use_deployment 'perception::AcousticObstacleDetection'
        => 'acoustic_obstacle_detection'
    # visual obstacle detection
    Syskit.conf.use_deployment 'perception::VisualObstacleDetection'
        => 'visual_obstacle_detection''
end
```

### Services

The data service allows using different components with the same type in the same **Composition**. 

Below there is a hypothetical example of service.

The services are created in the folder `models/services`.

The command below is used to create services.

```bash
syskit gen srv image
```

The services files will be created as `models/services/image.rb`

A service source code example is shown below.

```ruby
module SimpleAuv
    module Services
        data_service_type 'Image' do
            output_port 'image', '/base/samples/frame/Frame'
        end
    end
end
```

### Devices

A device is a data service that describes components that communication with the external world.

They are created in the folder `models/devices`.

```ruby
module SimpleAuv
    module Simulation
        device_type 'Camera' do
            provides SimpleAuv::Services::Image
        end
    end
end
```

### Compositions

### Profiles

### Actions