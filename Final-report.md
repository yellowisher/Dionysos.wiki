# Dionysos
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-001.png" width="400">  
Dionysos is network ensemble program!

## Features

###1. Virtual instruments  
Simple virtual instruments (playable on computer with keyboard)
- **Piano**  
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-002.png" width="200">  
- **Guitar**  
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-003.png" width="200">  
- **Drum**  
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-004.png" width="200">  

###2. Host & client connection  
Dionysos uses TCP based host-client room structure, client joins host's room.
- **Ensemble & Chatting**  
Users in same room can chat and play instruments together via protocol.  
[Structure detail](https://github.com/yellowisher/Dionysos/wiki/Ensemble-and-Chatting)

###3. Room telling service by lobby server
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-007.png" width="400">  
- **Lobby server**  
Rather than client puts IP address of host, we have lobby server (which might be running now in dong-jae's house) that provide list of online rooms to every client. They can join any room in the list.  
Requesting room list is simple request-response, which don't need connection. So we used UDP socket.  
[Structure detail](https://github.com/yellowisher/Dionysos/wiki/Lobby-server)

- **LAN mode room**  
And for users in the same network, LAN mode room is also available (they don't need to be connected to the Internet)  
(Actually, the motivation of LAN mode was NAT traversal)  
[Structure detail](https://github.com/yellowisher/Dionysos/wiki/LAN-room)

###4. NAT traversal support  
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-006.png" width="300">  
Dionysos also provides some method to traverse NAT.  
Because our test environments were almost behind the NATs, this was pretty big issue.
- **UPnP support with weupnp**  
NAT port mapping with UPnP library(weupnp)  
(It worked in some environments, but if there are two more NATs, it didn't. (like our school newtowrk) )

- **TCP hole punching (STTN server)**  
Rather than port mapping by protocol, (which doesn't work for NATs) try NAT port mapping with dummy packet.
STTN server (TCP version of STUN server XD) in dong-jae's desktop helps this.  

[Structure detail](https://github.com/yellowisher/Dionysos/wiki/NAT-Traversal)

###5. Recording as .WAV file  
<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-009.png" width="400">  
And users can record their ensemble to .WAV file.  
Actually they doesn't record sound itself, they just records protocols and create .WAV file via protocol.
[Song with our recorder](https://github.com/yellowisher/Dionysos/blob/master/ReportResources/EpicSong.wav)

## Used library & tools
- Java Swing/NetBean for GUI
- weupnp (https://github.com/bitletorg/weupnp)
- Sound resources from www.freesound.org

## Role
**1. 김동제 201533633**  
Lobby server, Sound resources, NAT traversal, Virtual guitar

**2. 김준환 201433677**  
WAV recording, LAN mode,  NAT traversal, Virtual piano

**3. 심세용 201433677**  
Host/Client connection, Chatting, room GUI, Virtual drum

**4. All of 3**  
QA, Debugging, testing! Actually we worked together all over parts!

**(Because we were not familiar with GitHub, and we worked part-by-part, we had to merge our works manually.**
**So we worked our parts, merged codes, and I just uploaded to GitHub!)**