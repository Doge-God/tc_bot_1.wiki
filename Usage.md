# Prerequisite Knowledge

- **IMPORTANT**: Do **NOT** copy any code enclosed with `<>`. Interpret enclosed content in context.
## Linux Terminal Basics:
- List all files & folder under current folder: `ls`
- Enter folder: `cd <folder name>`
- Navigate to previous folder: `cd ..`
- _Home directory_ is your home folder. Represented with `~`. Navigate to home from anywhere: `cd ~`
- Press tab to attempt auto-complete command 

# Start Up
1. On both control and onboard navigate to robot folder: `cd ~/tc_bot_1`
2. Onboard: `. onboard_start.sh` (`.` is an alias for `source`, just means to run script) (remember using tab to auto-complete)
3. Control: `. control_start.sh` 
    1. Make sure an Xbox One controller is plugged in for teleoperation. 
4. Control: open Foxglove. This provides UI for stage visual and background control.
    1. Open two windows, one for stage visual and one for control UI.
    2. Select the correct config in the drop-down menu at top right.
5. Control: run `. config_param.sh`. This opens the parameter editor for configuring TTS and movement profiles. 
6. Start chatlog visualization for either onboard or control:
    1. Onboard: `cool-retro-term --fullscreen` opens stylised terminal for artistic effect.
    2. Onboard/Control: In stylised terminal, navigate to robot folder: `cd ~/tc_bot_1`
    3. Onboard/Control: In stylised terminal, run `. control_vis.sh` or `. onboard_vis.sh`

# Control

- After startup, you can configure your control screen as follow: 
![control_view](https://github.com/user-attachments/assets/219dd21d-4830-4180-a725-95742554615f)

## Foxglove Controls (left)

**IMPORTANT**: only edit text enclosed by `""` in the text box. For example: `{"visualPrompt" : "<edit here>"}`
- **Update System Prompt**: This is the prompt given to the LLM that defined the 'personality' of the robot. It is advised to clear the chat log when the prompt is changed. E.g. "You are a helpful robot called Bob. You like carrots."
- **Update Visual Prompt**: Provide visual information to the conversation. Specify here what aspect should be included in the following conversation. E.g. "Describe in detail what do you see." "Describe in detail what do you see, focus on colors."
- **Override LLM Response**: Inject a sentence into the conversation as if the robot said it. This sentence will be spoken by the TTS node. 
- **Override User Input**: Inject a sentence into the conversation as if the user said it.
- **Show/Hide Vis Ctx**: Show/hide visual context, i.e. image description, in the respective visualisation node. 
- **Clear Chatlog**: Clear current thread of conversation. Useful if the model starts to hallucinate.
- **STT ON/OFF**: Turn the speech to text module on/off. Essentially deafening the bot to stop it from interacting. 
- **TTS Stop**: Interrupt speech. Useful if a very long paragraph is generated. 

## Dynamic Parameters Controls (right) 

- Open tabs on the left: 
    - /teleop_velocity_smoother
    - /control/tts_node
- For opened tab: click the file folder logo at top left to load pre-saved profile. Click the disk logo to save current profile, need to manually change the extension name of the saved file to `.yaml`.

### teleop_velocity_smoother

- **speed_lim**: maximum speed
- **accel_lim**: maximum acceleration
- **_v suffix**: linear, or going in a straight line
- **_w suffix**: angular, or how fast it turns
- **decel_factor**: how fast the robot comes to a stop. Lower values takes longer to stop, smoother but less responsive.

### control/tts_node
- **tts_method**: TTS engine. Espeak is more robotic but more configurable. Piper is more natural but limited. 
- **volume**: volume
- **pitch**: pitch
- **speed**: speed in words per minute
- **capital_behaviour**: how engine handles encountering capital letters, effect unknown.
- **piper_bitrate**: bitrate to play Piper audio. Higher is faster. Voices ending in L has nominal bitrate of 16000, otherwise the default is 22050.
- **piper_voice**: available voice model that piper can use.

## Teleop with Controller
- Ensure an Xbox One controller is plugged in. 
- The left shoulder button is the dead man switch. Other controls are only active if this button is held down. It is advised to not let go of this button when the robot is moving as it triggers an emergency stop. 
- Left stick controls forward and backward movement. 
- Right stick controls left and right movement.



