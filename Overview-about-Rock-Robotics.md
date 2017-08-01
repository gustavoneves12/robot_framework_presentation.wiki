## Rock - the Robot Construction Kit

* Framework based on Orocos RTT (Real Time Toolkit)
* The Rock repositories have a lot of packages with several functionalities
* Allow to use and manage source code packages from differents internet repository
* Each component of the Robot is an oroGen component
* The components are written in C++
* In runtime each component is a process
* Each component has a library and a orogen component

```
Example:
    - control/remote_control (C++ Library)
    - control/orogen/remote_control (C++ orogen component)
    - control/command (C++ Library)
    - control/orogen/command (C++ orogen component)
    - drivers/thrusters (C++ Library)
    - drivers/orogen/thrusters (C++ orogen component)
```
