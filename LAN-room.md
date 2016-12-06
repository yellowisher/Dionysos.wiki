Not only online room with lobby server, user can create LAN room.  
There is no help from lobby server, host have to sends clients its RoomInfo class.  

Additional to its client listening socket, it opens UDP listening socket with fixed port number (7712).  

And any client in same network tries to join LAN room, it broadcasts packets to 7712 port.  
If there is any host that is listening on 7712, it replies with its RoomInfo class. Then client can check it on room list.

<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/LANRoom.png" width="400"> 