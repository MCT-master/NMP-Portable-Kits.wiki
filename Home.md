Networked Music Performances Portable Portable Kits
Department of Musicology
University of Oslo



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

*Minijack to stereo xlr (should be switched with minijack to atereo jack so phantom won’t kill outputs connected to the mixer/ADAT)*

Always use cable ties when rolling computer cables. For audio cables, make sure you roll them correctly. Should be a smooth circular roll with a little loose tie at the end.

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

