# Video Outline
Access the video via this Google Drive [link](https://drive.google.com/file/d/1xFEKEnwRNDrXxAYyYCSC-feGE96NLGO9/view?usp=sharing)

The video demonstrates:

- the physical setup of the Raspberry Pi and Xbox controller
- connecting to the Raspberry Pi using ssh over wifi
- game play of MemoryMania including demonstration of
  * ncurses game UI
  * game accepting of xbox controller input and reacting appropriately
  * timeout function

# Challenges
My most difficult challenge when implementing this project were:
- I was surprised at how difficult the initial set up of the Raspberry Pi. Granted, I did not make things easy on myself. When this class began, I did not have a wired USB keyboard that I could use to interface with the Pi, and initially had not dug out my monitor either. I figured that I could get the Pi running headless without much trouble, and I was quite wrong. This ties directly to my top lesson learned.
- I had issues with the init systems conflicting, and therefore, my driver was not loading automatically on boot. Turns out that init.d and systemd are incompatible at the same time!
- I did not have a good development workflow because I was rebuilding the image for the raspberry pi, loading it onto a sd car, then plugging that sd card into the pi to boot it. It does not sound like a lot, but when you are trying to do incremental changes, that building and flashing time is significant. A better over the air update set up would have saved me time there.
- Typically, when googling a coding issue or error, there are a lot of resources that tell you exactly what is wrong and how to fix it. This class and these topics are more advanced and the issues more niche and specialized, and so I needed to be much savvier with my googling to actually figure out what was wrong. This was the first time that has happened for me!

# Lessons Learned
The most important topics I learned from this project were:
- Always! have a backup method to interface with your embedded hardware. For the Raspberry Pi, this was a keyboard and monitor, but for other systems, a serial connection could be the answer. It is very important to be able to be able to interface with the hardware when other methods are failing, especially in the initial set up stages.
- I learned a lot about Yocto
  * Systemd was not soemthign we covered in class, so learning how to set up and work with services was a great learning experience. I actually used that knowledge at work just this week!
  * writing bbappend files to modify existing recipes
  * how to work with recipes that depend on others, and making header files available for other programs
- I learned about how wifi works in an embedded context and got mightly familiar with WPA Supplicant and DHCPCD
