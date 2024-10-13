## Prerequisites
* OS: [Ubuntu 20.04.6 LTS (Focal Fossa)](https://releases.ubuntu.com/focal)
* [Alt install of Python 3.10](https://gist.github.com/rutcreate/c0041e842f858ceb455b748809763ddb)
## Install ROS Noetic
* Setup source list: `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
* If curl isn't installed: `sudo apt install curl`
* Add key: `curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -`
* Install ROS Noetic: `sudo apt update` `sudo apt install ros-noetic-desktop-full`
* Automatically source ROS setup: `echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc` `source ~/.bashrc`
* Dependencies: `sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential`
* Initialize rosdep`sudo rosdep init` `rosdep update`
* Install catkin `sudo apt install catkin`
* Install required ROS packages for this project: `sudo apt-get install -y ros-noetic-joy libftdi-dev ros-noetic-openslam-gmapping ros-noetic-base-local-planner ros-noetic-clear-costmap-recovery ros-noetic-move-base-msgs ros-noetic-navfn ros-noetic-rotate-recovery xsltproc ros-noetic-map-server ros-noetic-amcl ros-noetic-dwa-local-planner ros-noetic-rosbridge-* ros-noetic-ecl-console ros-noetic-ecl-command-line ros-noetic-ecl-converters ros-noetic-ecl-devices ros-noetic-ecl-geometry ros-noetic-ecl-mobile-robot ros-noetic-ecl-sigslots ros-noetic-ecl-time python3-empy ros-noetic-ddynamic-reconfigure ros-noetic-teb-local-planner`

## Setup Project Working Directory
- In the home directory: `git clone https://github.com/Doge-God/tc_bot_1.git`
- Create venv called `env` with _**Python 3.10**_

## PyAudio
- `sudo apt install python3-pyaudio`
- sudo apt install portaudio19-dev
- pip install PyAudio 

## Network Setup

- Download ssh tools
    - `sudo apt install openssh-server`
    - `sudo apt install openssh-client`
- Create key: `ssh-keygen -t rsa`
- `ssh-copy-id <remote-usr>@<ip-addr>`
- Set new hostname `hostnamectl set-hostname <new-hostname>`

- Add other PC’s hostname to resolve name, add this PC’s host name and IP too
    - Open host file with text editor (nano): `sudo nano /etc/hosts`
    - Confirm changes and save: ctrl + o → enter
    - Exit editor: ctrl + x

- Ping each other just in case
- Also check with netcat
    - On A: `netcat -l 1234`
    - On B: `netcat A 1234`
    - Vice versa

- Set ROS_HOSTNAME to this pc’s hostname: `export ROS_HOSTNAME=<name here>`
    - OR ROS_IP to this pc’s ip
- On base station pc, use as core: `roscore`
- On TurtleBot pc: `export ROS_MASTER_URI=http://<addr or hostname>:11311`


## Peripherals

- Depth camera setup, in src/ros_astra_camea:
    - `sudo cp 56-orbbec-usb.rules /etc/udev/rules.d/`
    - `sudo touch /etc/udev/rules.d/orbbec-usb.rules`
    - `sudo udevadm control  --reload-rules`
- Unplug and replug

## Foxglove

- `sudo apt install ros-noetic-foxglove-bridge`
- `roslaunch foxglove_bridge foxglove_bridge_launch`

### Espeak

- `sudo apt-get install espeak`
- `sudo apt install libttspico-utils`