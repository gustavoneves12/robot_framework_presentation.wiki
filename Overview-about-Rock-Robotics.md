## Rock - the Robot Construction Kit

* Framework based on Orocos RTT (Real Time Toolkit)
* The Rock repositories have a lot of packages with several functionalities
* Allow to use and manage source code packages from differents internet repository
* Each component of the Robot is an oroGen component
* The components are written in C++
* In runtime each component is a process
* Each component has a library and an orogen component
* The orogen components exchange data by means of input and output ports
* The components have properties used to configure them

Example:
```bash
    drivers/remote_control (C++ Library)
    drivers/orogen/remote_control (C++ orogen component)
    drivers/thrusters (C++ Library)
    drivers/orogen/thrusters (C++ orogen component)
    control/command (C++ Library)
    control/orogen/command (C++ orogen component)
```

* The basic way to start the system is using the ruby script

Hypothetical example:
```ruby
require 'orocos'

include Orocos
Orocos.initialize

# Run the orogen components tasks
Orocos.run 'remote_control::Task' => 'remote_control'
           'command::Task' => 'command'
           'thruters::Task' => 'thrusters' do
    # read the signal from some remote control or joystick
    remote_control = TaskContext.get 'remote_control'
    # convert the signal in the command
    command = TaskContext.get 'command'
    # write the command in the thrusters
    thrusters = TaskContext.get 'thrusters'

    # connect the tasks ports
    remote_control.raw_command.connect_to command.raw_command
    command.thrusters_command thrusters.command

    # configure the tasks
    remote_control.configure
    command.configure
    thrusters.configure

    # start the tasks
    remote_control.start
    command.start
    thrusters.start

    Orocos.watch remote_control, command, thrusters
end
```

More information about the Rock framework:  
http://rock-robotics.org/master/documentation/index.html
