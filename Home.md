Networked Music Performances Portable Portable Kits
Department of Musicology
University of Oslo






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

