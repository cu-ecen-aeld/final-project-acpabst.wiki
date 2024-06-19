# Overview
I will be building Memory Mania - a game designed to stretch the mind and boost your serotonin levels. 

The game rules are as follows
- The game will present you with a character representing a button on the Xbox controller. You have 5 seconds to press that button.
- The game will then up the stakes, giving you the button you just pressed, and a new button that you press next.
- Each iteration repeats the sequence, adding a new button to the end of the sequence. You must repeat the sequence back to the game. Take too long, or press the wrong button, and you lose!
- Get enough buttons in the sequence, and you win!


## Goals & Motivation
I used to have a memory game like this on my phone, and I loved playing it! Memory games are (maybe) good for your brain health and can give you those sweet sweet bragging rights among your friends. 
This project allows for implementing many of the concepts gone over in class, using hardware I already have on hand!

## Structure
Memory Mania is implemented via a Raspberry Pi, which serves as the game host. The Raspberry Pi connects to the Xbox controller, and uses TCP to communicate with the 'game server' on an AWS instance, which records high scores and other game statistics, independent of the Raspberry Pi itself. In this way, there could be a leaderboard for all your friends to share their scores as well.

[[https://github.com/cu-ecen-aeld/final-project-acpabst/blob/main/images/Block%20Diagram.png|alt=memorymaniablockdiagram]]

# Target Build System
This project will use Yocto as the build system.

# Hardware Platform
- Raspberry Pi 4 Model B
- Xbox 360 Controller and associated USB receiver


# Open Source Projects Used

For the Xbox 360 Controller, I ended up using [xpad](https://github.com/paroj/xpad) as the driver. The joystick package was used for testing the controller, which is included in [linuxconsole](https://sourceforge.net/projects/linuxconsole/).

[ncurses](https://en.wikipedia.org/wiki/Ncurses) for game UI

# Previously Discussed Content
The following are topics which have been discussed in class that apply to this project:
- Building a custom Linux image using Yocto
- Device driver development
- multithreading 
- socket communication
- timers

In addition, the following code from class is also used:
- aesdsocket for communication from the Raspberry Pi to the 'game server'
- aesdchar for game mechanics

# New Content
The following are topics specific to this project which have not been implemented in previous assignments:
- Using Yocto to specifically build an image for the Raspberry Pi 4 Model B (discussed in class)
- Interfacing with an Xbox 360 driver

# Shared Material
I will be using aesdchar driver and aesdsocket application from previous assignments. These can be found in [assignments-3-and-later-acpabst](https://github.com/cu-ecen-aeld/assignments-3-and-later-acpabst).

# Source Code Organization
The Yocto Repository will be hosted at [memorymania-yocto](https://github.com/acpabst/memorymania-yocto)

Application code for the game will be hosted at [memorymania](https://github.com/acpabst/memorymania)

# Team Overview
Just me!

Andy Pabst
anpa8810@colorado.edu

# Schedule Page
The project schedule can be found [here](https://github.com/cu-ecen-aeld/final-project-acpabst/wiki/Project-Schedule).

# Restructuring & Scope
A note, the scope has been updated to remove the game server addition to the game. I ran into some challenges early on in the project which took a lot of time to work through and therefore, I ran out of time to fully implement the original vision for this game. The schedule page has been updated to reflect this. 


