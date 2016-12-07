We wanted test our program in school, so we have to deal with NAT problem.

At first, we simply used UPnP library. But even though port mapping is succeed, we cannot join others room.  
The reason was double NAT, mapping was done only on first NAT.  

Second, we created LAN room, so we were able to test our program in school.

But it wasn't general solution, we finally reached TCP hole punching.
We referenced [document](http://www.bford.info/pub/net/p2pnat/index.html).  
Because we explain it on source codes ([#1](https://github.com/yellowisher/Dionysos/blob/master/src/RoomScreen/Connection/TCPHolePuncher.java), [#2](https://github.com/yellowisher/Dionysos/blob/master/Dionysos_LobbyServer/src/LobbyServer/STTNServer.java)), and there is nothing special in our implementation, we'll skip the e​xplanation.  

<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-006.png" width="400">  

The reason of keeping UPnP after hole punching is, some NAT doesn't support TCP hole punching.  
And in some of such case, UPnP might work. So we didn't remove it but made an option panel.

The reason why we didn't use relay server is, our server (physically) is just a small desktop, so we thought relay server would be too heavy for our server.