# Prerequisite Knowledge

- **IMPORTANT**: Do **NOT** copy any code enclosed with `<>`. Interpret in context.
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
