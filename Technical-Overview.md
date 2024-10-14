# File Structure

- This project follows a typical [catkin workspace layout](https://wiki.ros.org/catkin/workspaces)
- [tc_1 package](https://github.com/Doge-God/tc_bot_1/tree/main/src/tc_1) includes all custom implementations for this project
- The package follows a typical [ROS package layout](https://wiki.ros.org/Packages). Executables are in `/scripts`
- Here is an overview of topics and node layout provided by this package. The colored ovals outside any node represent topics, while the black ovals inside a node represent services/dynamic parameters specific to that node. 

<img src="https://github.com/user-attachments/assets/d7ed5b3d-d8ff-4da6-89cb-49617bc93f16" width="75%">

# Node Implementations
- Nodes are implemented following an object-oriented-programming paradigm. 
- Each Python module in `/scripts` contains a main class that encapsulates data and functionality of a node.
- When the module run as an executable, a new instance of the class is instantiated, and its `run` function is executed.

# Launch Behavior

- `control.launch`: 
    - LLM manager: handles interaction with OpenAI API, keeps track of conversations
    - TTS node: handles text to speech
    - Teleop node: interprets Xbox One controller input and publishes commands
    - Foxglove bridge: enables usage of Foxglove UI

- `onboard.launch`:
    - Turtlebot bringup: handles all interactions with Turtlebot hardware.
    - Astra: handles connection to Astra camera
    - Rgbd depth: process camera feed
    - STT node: handles STT

- `<name>_vis.launch`:
    - Visualization node for conversation log 
