Lobby server opens 3 socket.  

1. Host port as 9392 TCP  
2. Client port as 9322 UDP  
3. Hole punching port as 9999 TCP  

<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/LobbyServer.png" width="400"> 

Client doesn't join host by typing IP address of host, rather, they got list of rooms from lobby server.  
When host creates an online room, it opens 2 sockets, one for register to lobby server and one for accepting clients. (behavior is little bit different when TCP hole punching/UPnP, though)  
When it registers, it sends RoomInfo, serializable object contains room name, password(if has) IP address, port, number of users etc.  

After lobby server got object, it fill IP address and port number by lobby server's view. (public end point)
And it is added to lobby server's room map. To keep this connection, host sends a packet in every 30 seconds, if it fails 4 times in a row(or socket is closed), lobby server considers it as disconnection and remove it from its map.  

When client request for room list by sending packet to 9322, lobby server replies with its room map. Because this request-reply doesn't need connection, it uses UDP socket.  