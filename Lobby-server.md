[Lobby server source codes](https://github.com/yellowisher/Dionysos/tree/master/Dionysos_LobbyServer/src/LobbyServer)  
Lobby server opens 3 socket.  

1. Host port as 9392 TCP  
2. Client port as 9322 UDP  
3. Hole punching port as 9999 TCP  

<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/LobbyServer.png" width="400"> 

Client doesn't join host by typing IP address of host, rather, they got list of rooms from lobby server.  
When host creates an online room, it opens 2 sockets, one for register to lobby server and one for accepting clients. (behavior is little bit different when TCP hole punching/UPnP, though)  
When it registers, it sends RoomInfo (serializable object contains room name, password(if has) IP address, port, number of users etc) with its client accepting port number.  

After lobby server got object, it fill IP by lobby server's view. (public IP address)
And lobby server keeps that RoomInfo in its room map until the socket disconnection.  

To react faster to accidental disconnection, (such as computer shut down) sotimeout of this connection is only 2 minutes. So to keep this connection, host sends a packet in every 30 seconds, if it fails 4 times in a row, lobby server considers it as disconnection and remove it from its map.  

<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-007.png" width="400">  

And this host-lobby connection also used to update current number of users in the room. (because lobby server only let client knows where the room is, it doesn't know the client joined room or not)

When client request for room list by sending packet to 9322, lobby server replies with its room map. Because this request-reply doesn't need connection, it uses UDP socket.  