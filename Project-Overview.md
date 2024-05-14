# Overview
I will be building Memory Mania - a game designed to stretch the mind and ***. 

I wanted my final project to be something fun, built with hardware I already had, and so here we are!

The game rules are as follows
- The game will present you with a character representing a button on the XBOX controller. You have 5 seconds to press that character.
- The game will then up the stakes, giving you the button you just pressed, and a new button that you press next.
- The game gives you another character, and now you must press each of the three buttons in series. 
- The game continues until you either run out of time to remember your button press, or you fill up the circular buffer, in which case, you win!

# Target Build System
This project will use Yocto as the build system.

# Hardware Platform
Base Hardware: Raspberry Pi 4 Model B
TBD: Mention hardware platform you plan to use. Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

# Open Source Projects Used
BD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.
XBOX 360 Controller Driver
ncurses for game UI

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.
Building a custom Linux image using Yocto
Device driver development
threads, socket communication and timers
In addition, the following code from class is also used:
- aesdsocket for communication from the Raspberry Pi to the PC
- aesdchar for game mechanics

# New Content
Using Yocto to specifically build an image for the Raspberry Pi 4 Model B
Interfacing with ncurses for the game UI
Interfacing with an XBOX 360 driver
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

The Yocto Repository will be hosted at [TBD]

Application code for the game will be hosted in this repository.

The aesdchar driver and aesdsocket application will be hosted at [assignments-3-and-later-acpabst](https://github.com/cu-ecen-aeld/assignments-3-and-later-acpabst)

# Team Overview
Just me!

Andy Pabst
anpa8810@colorado.edu

# Schedule Page
TBD: Include link to shared schedule wiki page below.


