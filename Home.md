Networked Music Performances Portable Portable Kits
Department of Musicology
University of Oslo

## [Quick Start]()

1. Take off the three rack covers (top, front and back) and store them safely while using the unit. Mind that the clamps bend easily which will make it hard to put the covers back on. They should not be exposed to pressure.

2. Connect the ethernet cable (20) to the computer’s ethernet PCI card and to the desired network.

3. Set up the screens needed. Normally this includes the canvas (8) with the projector (3), a performer monitor (6) showing the received video and a computer monitor (7) for the NMP rack engineer. Connect these to the computer’s GPU using the included HDMI (16) and DisplayPort (17) cables.

4. Mount the camera (4) on the stand (5) and connect with active USB cable (14) to the USB 3.0 PCI card on the computer. Use extension (15) only if repositioning the setup is impossible.

5. Connect the main outputs of the mixer (9) to a pair of speakers using XLR cables. Alternatively use headphones by connecting to the headphone amplifier (24).

6. Connect the power supply and make sure the power switch is turned on.

7. Turn on the computer power supply on the back and then turn the computer. Computer mouse (12) needs to be turned on (and off after use) and computer keyboard (11) turns on automatically. They are both located in the rack drawer.

8. Enter password located under the keyboard.

9. Turn off antivirus software and firewall.

10. Open LoLa/JackTrip and check connection. List of frequently used IP addresses is located on the desktop.

11. Connect and tune LoLa/JackTrip settings to the network.


## [Technical Specifications]()

![Audio Signal Flow](https://github.com/MCT-master/NMP-Portable-Kits/blob/51fdb8dd1860235ae84ee57fe3b1aebcaab4bed4/assets/images/flow_audio.png)

*Flow chart showing how audio signals are routed in the NMP kits.*

![Video Signal Flow](https://github.com/MCT-master/NMP-Portable-Kits/blob/51fdb8dd1860235ae84ee57fe3b1aebcaab4bed4/assets/images/flow_video.png)

*Flow chart showing how video signals are routed in the NMP kits.*

Computer parts (Need the model names for all devices.)
1. Case
2. Power supply
3. Motherboard
4. Processor
5. Fan/cooling
6. GPU
7. RME
8. USB 3.0 PCI
9. Ethernet PCI

## [Inventory]()

### Hardware
1. Rack cabinet
2. Lola PC
3. BenQ TH671ST
4. Ximea Camera
5. Manfrotto 161MK2B Camera stands
6. Asus Gaming Monitor VS278
7. Normal PC Monitor
8. Projector Canvas
9. Mixer Yamaha
10. Behringer ADA8200 Ultragain ADAT Converter
11. Logitech MK235 Wireless Keyboard
12. Logitech MK235 Wireless Mouse
13. Projector beamer tray and stand
14. Ximea 10m USB 3.0 active cable
15. 7m USB 3.0 Active extension
16. 2x 10m HDMI cables
17. 1 10M Display Cable
18. Power extension 10m
19. 2x Power extension with 5 outlets
20. Ethernet cable 10m
21. RME analog and digital breakout cables
22. 3x Euro power cables
23. PC spare parts box
24. Mackie HM-800 Headphone Amp

### Cables

**LoLa 3 - Audio Cables**

1 x Rca to stereo xlr

1 x Rca to stereo jack

1 x Minijack to rca

2 x Headphone extension

1 x Jack

1 x 3m xlr

4 x 5m xlr

1 x 10m xlr

**LoLa 4 - Audio Cables**

1 x Rca to stereo xlr

1 x Rca to stereo jack

1 x Minijack to rca

2 x Headphone extension

1 x Jack

1 x 3m xlr

5 x 5m xlr

1 x 10m xlr

**Minijack to stereo xlr (should be switched with minijack to atereo jack so phantom won’t kill outputs connected to the mixer/ADAT)**

Always use cable ties when rolling computer cables. For audio cables, make sure you roll them correctly. Should be a smooth circular roll with a little loose tie at the end.

## [Hardware User Guide]()



### Mixer

On the mixer audio is routed to the ADAT interface via AUX 1-2 outputs as a stereo signal. This is the signal that will be transmitted to the performers on the other side of the network connection, meaning that the faders will represent the local mix of the performers in the room blended with the received stereo signal from LoLa/JackTrip. In case a performer would like more monitoring of themselves the headphone amp connection can be used. The headphone amplifier receives audio from AUX 3-4 on the mixer. Either with headphones or with an additional speaker connected. For acoustic performances headphones will be the preferred alternative to avoid unnecessary feedback. The stereo track 15/16 receives the incoming network audio signal. Do not remove these cables from the mixer or the NMP-kits.
Use AUX 1-2 send knobs to set the mix going to the network. This mix is pre-fader. Use AUX 3-4 to set the mix going to the headphone amplifier. This mix is post-fader. On the mixer these sends are marked with L (left) and R (right).

![Mixer Outputs](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_mixer_outputs.JPG)
*Mixer output cables*

![Mixer](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_mixer.JPG)
*Mixer send description*

![Network Return](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_network_return.JPG)
*Network return channel on track 15/16*


### ADAT
The ADAT interface is connected so that input 1 and 2 will receive the stereo signal to send and then the received stereo signal is received on output 1 and 2. ADAT output 3 and 4 are connected to the headphone amplifier so that it can be monitored directly without going through the mixer.

![Front](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_front_top.JPG)


### Connecting with headphones
The headphone amplifier has two stereo input channels. Input 1 monitors the AUX 3-4 output channels on the mixer. This opens for performers getting a separate monitor mix, though it will be the same for each performer. Input 2 receives network signal directly from ADAT outputs 3-4 and will distribute the network received audio to the headphones without going through the mixer. This makes it possible for performers to individually choose between listening to the blended monitor mix or only the received network audio signal.

### Multichannel NMP
Normally a two channel setup is the preferred and easiest way to use the NMP-kits. But in some cases using a multichannel setup might be necessary for the session. When setting up for this, four extra jack cables are required for each kit. These should be connected going from the group outputs 1-2 and 3-4 to input 3-6 on the ADAT converter. The group outputs will then represent outgoing channel 3, 4, 5 and 6. The group outputs receive audio from the tracks on the mixer. Choose either group 1-2 or 3-4 next to the track fader. When the pan is in center position the mono signal will be sent equally to both 1-2 or 3-4 in the groups. Hard pan left or right to use only one of the audio channels in the groups. Hard left will send to group output 1 or 3, hard right will send to group output 2 or 4, depending on which group you choose to use. This way it is possible to send up to six separate audio channels from the mixer over the network. Mind that the group outputs requires setting the send level with the track faders. This means that the stereo output and the group output will be at the same level. Group master outputs can be set individually.

### Computer

![Back](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_back_numbers.JPG)
*Backside of the LoLa computer showing the installed PCI cards*        
1. Motherboard with connection points. Do not prioritize these connection ports when using the NMP-kits.
2. GPU PCI - use these ports to connect HDMI and DVI.
3. Ethernet PCI - use this port to connect to the desired network.
4. RME PCI - this is the soundcard connected to the ADAT IN/OUT. Breakout cable (21) can be used to connect directly to the soundcard.
5. USB 3.0 PCI - use these ports to connect the Ximea camera and other USB devices.
6. PSU - computer power supply. Make sure that the switch turned ‘on’ when starting a session and ‘off’ after use.


### Ximea Camera
![Ximea Camera](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_ximea_camera.JPG)
*Ximea camera with camera stand mount adaptor*

Do not remove the camera stand clip to attach it to the Manfrotto stands. Always store the camera with the lens facing towards the back of the drawer when putting it in the foam, as loose items might scratch the lens glass. Handle with great care.

![Drawer](https://github.com/MCT-master/NMP-Portable-Kits/blob/3a7ff9e38ae04a64d45e367d781a94085ef85216/assets/images/nmp_drawer.JPG)
*How the drawer should look before and after use*

## [Software User Guide]()

### Disabling Anti-Virus and Firewall
This must be done every time you start, or restart, the computer. Go to Virus & Threat protection and under Virus & Threat protection settings push Manage settings and turn off Real-time protection. Then go to Firewall & network protection and make sure that everything is turned off. This is to ensure that nothing in the computer is blocking the signals being sent and received.
NB: It is very important to turn on these settings before connecting to the Internet. Always try to avoid connecting the NMP computers to the Internet.

### Audio settings
As a general guideline audio sampling rate should normally be 48k and sample buffer size 32 or 64. 

### LoLa
When connecting the systems via LoLa using both video and audio both computers need to be tuned to the network. This means trying different buffer settings on the video and audio in the LoLa interface. TBC
Audio and video buffers must be tuned every time the NMP kits are connected to a network. To tune you make a connection between the NMP kits and monitor the network activity. Then try different settings on the buffers to see how low you can go without getting a significant amount of package drops.

### LoLa video + JackTrip audio
In some cases when running both video and audio through LoLa it can be hard to get rid of clicks and audio dropouts. If adjusting the buffer settings, and LoLa options, don’t make any improvements, then it may be considered running video through LoLa and audio through JackTrip. JackTrip can be run from a power shell in the JackTrip folder or you can use the GUI version. 

### Connecting to the Internet
Before connecting to the Internet all firewall and antivirus software should be turned on.

### Totalmix
In general it is not necessary to do any adjustments in Totalmix when using the NMP-kits. The task carried out in Totalmix is routning incoming network audio to the hardware outputs 1-2 and 3-4 on the ADAT converter, as well as fetching the audio sent from AUX 1-2. 

