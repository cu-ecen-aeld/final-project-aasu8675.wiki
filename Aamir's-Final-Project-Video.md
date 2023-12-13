# Overview
This page provide's an overview of Aamir's contribution to the AESD Final Project

# Video Outline
See <TODO: insert link to video>

The video demonstrates:

- Working Demo of Project
- Setup of Yocto Repository
- Addition of Custom layer[meta-nanovision-ai] for GPIO Device Driver 
- GPIO Device Driver Packages and supporting packages which include startup service scripts and a test application
- GPIO Device Driver Integration in Application Code on the Docker Container showcasing Final Application


# Challenges
My most difficult challenge when implementing this project were:

- Flashing the Jetson Nano Board through a VM. I figured out an approach which worked consistently for me to flash the board through my VM.

- Getting the GPIO device driver working: 
1. This involved getting the right flag settings in the recipe, as the environment LDFLAGS were resulting in a failure. 
2. The module was getting loaded but the device node didn't show up under dev. This was mainly because a wrong pin number would not setup the device node. After going through a few NVIDIA pin mux documents and an article on "https://maker.pro/nvidia-jetson/tutorial/how-to-use-gpio-pins-on-jetson-nano-developer-kit" I was able to initialize the device and the gpio device driver worked fine.
3. The device driver was not loading during boot-time, this was because the tegrademo distro uses systemd as its init package manager and the files placed under init.d do not run during boot time. Writing a startup service script and a recipe helped in loading the driver at boot-time.
 

# Lessons Learned
The most important topics I learned from this project were:
- Setting up layers in a yocto Image.
- Different types of init package manager.
- Setup of the OE4T Tegra Demo Distro.
- How to pass on a device on the target to a Docker Container.