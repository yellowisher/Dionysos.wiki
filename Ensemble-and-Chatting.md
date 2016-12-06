<img src="https://github.com/yellowisher/Dionysos/blob/master/ReportResources/K-005.png" width="700">  

Users in same room can chat or play instruments together.
They are TCP-based client-server model, host is server.

Chatting and ensemble are handled in same way, when client chat(or play instrument)
he or she send protocol to server(host).
And server broadcast that message to all clients (including himself as client).
When client got message, according to protocol, client program play sound or show chatting message.

We considered other models, such as peer-to-peer, individual connected to others. (server doesn't broadcast; load valance) But we thought reliability is more important than speed.

And giving delay to synchronize users, would cause non-necessary response. (because protocols only broadcasted by host)

So concluded simple client-server model would be best for our project.