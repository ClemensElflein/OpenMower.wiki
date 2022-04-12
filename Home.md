Welcome to the OpenMower wiki!



# Warning

Please note that this project currently is in a very **early stage!** So **don't go buying stuff** right away! You **will need to solder** your own boards, since **I'm not able to sell any hardware anywhere**.

Please **make sure that** you're actually **allowed to build** this device in your area. **There may be laws / patents prohibiting you of doing so!**

Also I'm **not liable for any damage** you do to yourself, your equipment or anyone or anything else.

**Please just be responsible and if you're not sure what you're doing, please don't do anything!**



BTW the warranty of your brand new mower will obviously be void as soon as you mod it in any way, so be aware.


# Project Overview

This diagram should help you to get an overview how to build this project. Note that I'm actively working on step-by-step instructions for all the steps needed.

[Mermaid diagrams are not yet supported by GitHub wikis, so you need to click here](https://github.com/ClemensElflein/OpenMower/blob/main/docs/diagram.md)

# Bill Of Materials

In order to build an OpenMower based robot, you basically need three components: **The Robot, a docking station and the RTK GPS base.**



## The Robot

For the robot, you will need:

- **1x Robot Mower:** [I'm using the YardForce Classic 500](https://amzn.to/3NWgIxk), which unfortunately is available in the EU only. Currently, it's the only tested model.
- **1x OpenMower Mainboard:** You can't buy this right now, but the design files are available here.
  - [1x Raspberry Pi 4](https://amzn.to/3O0qUoz)
  - 1x Raspberry Pi Pico
  - The hardware you need to solder onto the board. A BOM will be in the PCB project.
- **3x xESC ESCs:** You can't buy this right now, but the design files are available on GitHub.
  - The hardware you need to solder onto the board. A BOM will be in the PCB project. 
- **1x ArduSimple RTK GPS board** (you'll need another one for the Base later, so read until the end before ordering)
- **Optional Stuff**
  - **1x Mower Interface Board:** In order to interface the buttons on the mower. Not yet supported by software, you can add it later.
  - **1x USB angle connector:** If you want to use the mower's USB port. This is a good idea for connecting a Gamepad etc. [I'm using this one.](https://amzn.to/3ukNAIj)
  - **1x Speaker + DFPlayer module:** If you want to have sound output. Not yet supported by software, you can add it later. [I'm using this one](https://amzn.to/3umUDAp)



## Docking Station

For the docking station you will need:

- A CC/CV module for LiPo charging. [I have used this one here.](https://amzn.to/3NUdRVL)
- Optional: Docking station PCB. Basically does nothing but holds the module in place.



## RTK Base

- **1x ArduSimple RTK GPS board**
- [1x Raspberry Pi](https://amzn.to/3O0qUoz). I am using the Pi4 4 GB for this, you should be fine with any other model, tough. The base station really does not need much computing power.



# FAQ

- **How much does it cost?**
Approx 350 for the mower + 400 for RTK GPS + 100 (yeah, semiconductor shortage..) for a Raspberry Pi + 200 for custom hardware.
- **Is there a step-by-step instruction?**
Not yet. I'm working on it. The second mower is already ordered.
- **Is there a modding kit I can buy?**
No, I'm currently not selling any hardware. The project is just too immature for this.
- **Can I build one?**
Yes, but you need technical + soldering skills. It is not an easy task.
