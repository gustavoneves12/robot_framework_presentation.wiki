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
    Syskit.conf.use_deployment 'auv_control::PIDControl' => 'world2velocity'
    Syskit.conf.use_deployment 'auv_control::PIDControl' => 'velocity2effort'
    Syskit.conf.use_deployment 'auv_control::PIDControl' => 'effort2thruster'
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
    Syskit.conf.use_deployment 'simulated_camera::Task' => 'camera_front'
    # simulated image sonar
    Syskit.conf.use_deployment 'simulated_sonar::Task' => 'sonar'
    # simulated thrusters
    Syskit.conf.use_deployment 'simulated_thrusters::Task' => 'thrusters'
    # cascade control
    Syskit.conf.use_deployment 'auv_control::PIDControl' => 'world2velocity'
    Syskit.conf.use_deployment 'auv_control::PIDControl' => 'velocity2effort'
    Syskit.conf.use_deployment 'auv_control::PIDControl' => 'effort2thruster'
    # acoustic obstacle detection
    Syskit.conf.use_deployment 'acoutic_obstacle_detection::Task'
        => 'acoustic_obstacle_detection'
    # visual obstacle detection
    Syskit.conf.use_deployment 'visual_obstacle_detection::Task'
        => 'visual_obstacle_detection''
end
```

### Services

The data service allows using different components with the same type in the same **Composition**. 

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

A device is a data service that describes components that communicate with the external world.

They are created in the folder `models/devices`.

The command below creates the device file:

```bash
syskit gen dev simulation/camera
```

The code below is a device for the simulated camera.

```ruby
module SimpleAuv
    module Device
        module Simulation
            device_type 'Camera' do
                provides SimpleAuv::Services::Image
            end
        end
    end
end
```

After the orogen component should be declared as a driver for this device.

The orogen task context should be created. The task can created using the following command:

```bash
# create simulated camera task context
syskit gen orogen simulated_camera
```

Below the orogen component is declared as a driver for the device `Simulation::Camera`.

```ruby
class OroGen::SimulatedCamera::Task
    driver_for SimpleAuv::Devices::Simulation::Camera, as: 'camera'
end
```

### Compositions

The composition is used to binding the components.

The command below is used to create a composition file.

```ruby
module SimpleAuv
   module Compositions
      class ObstacleDetection < Syskit::Composition
         add SimpleAuv::Services::Image, as: 'camera'
         add SimpleAuv::Services::Sonar, as: 'sonar'
         add OroGen::VisualObstacleDetection::Task, as: 'visual_obstacle_detection'
         add OroGen::AcousticObstacleDetection::Task, as: 'acoustic_obstacle_detection'

         # connect the sonar output to acoustic obstacle detection component
         sonar_child.connect_to acoustic_obstacle_detection_child
         # connect the camera output to visual obstacle detection component
         camera_child.connect_to visual_obstacle_detection_child
      end
   end
end
```

### Profiles

The profiles is used to define the jobs of the system.

```ruby
module SimpleAuv
    module Profiles
        # the gazebo profile
        module Gazebo
            robot do
                # simulated thrusters device definition
               device SimpleAuv::Devices::Simulation::Thrusters, as: 'thrusters'

                # simulated sonar device definition
               device SimpleAuv::Devices::Simulation::Sonar, as: 'sonar'

                # simulated sonar device definition
               device SimpleAuv::Devices::Simulation::Camera, as: 'camera'

            end

            # obstacle detection
            define 'obstacle_detection', SimpleAuv::Compositions::ObstacleDetection.
                use('sonar' => sonar_dev,
                    'camera' => camera_dev)

            # pose estimation
            define 'pose_estimation', SimpleAuv::Compositions::PoseEstimation

            # move to a specific pose
            define 'move_to_pose', SimpleAuv::Compositions::MoveToPose.
                use('pose_feedback' => pose_estimate_def,
                    'thrusters' => thrusters_dev)
        end
    end
end
```

### Actions

The actions is another way to connect and manage the events between the compositions.

```ruby
    describe('navigate_move_to_pose_and_wait').
        required_arg('setpoint', 'the desire setpoint')
    action_state_machine 'pipeline_following_and_hover' do
        # move the vehicle to desired pose
        move_to_pose = state move_to_pose_def.with_arguments(setpoint: setpoint)
        # check the obstacle 
        obstacle_detection = state obstacle_detection_def 
        # hover the vehicle in the current vehicle position
        hover = state hover_def

        # make the obstacle_detection a dependency of move_to_pose
        move_to_pose.depends_on obstacle_detecton

        # set the first state
        start move_to_pose

        # configure the transition between the state
        transition move_to_pose, # current state
                   obstacle_detection.detected_obstacle_event, # monitored event
                   hover # the new event

        # forward to success event
        forward move_to_pose, # current state 
                move_to_pose.success_event, # monitored event 
                success_event # the event that will be forwarded
    end
```