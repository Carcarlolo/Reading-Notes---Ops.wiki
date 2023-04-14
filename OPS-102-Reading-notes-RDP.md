Readings: Network Connectivity
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Reading
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

What is the Secure Shell (SSH) Protocol?

A: The Secure Shell protocol is a method to secure a connection between a client(me) and the server (my lab computer). Everything is encrypted, hence the secure portion of the acronym. 

What are the typical uses of the SSH protocol?

A: With (SSH) this remote connection, I can issue commands, initiate file transfers, automate file transfers and manage network infrastructure. 

How does the SSH protocol work?

A: The ssh client connects with the ssh server. All the initial set up(drives the connection) is done via the client. (Client drives the connection setup process) It uses public key information to verify identification of the SSH server. (I assume they are talking about the mac address and IP address) after that, the ssh does a fantastic job of making sure all communication is encrypted between both the client and the server. This makes their conversation private and it also ensures "the integrity" of the data that is exchanged between the client and server.

How is the data kept safe when transmitted between the SSH client and server?

A: Data is kept safe via encryption of the entire ssh process after identity has been verified.

What is SFTP?

A: Secure File transfer protocol - It provides an interface to transfer files, except its inside an encrypted secure shell(SSH) connection

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

What is Windows Remote Desktop Connection?

A:The Windows Remote Desktop Connection tool lets a user connect to a remote Windows PC, or a windows server over the internet, giving them full access to everything. 

What is RDP?

A:Remote Desktop Protocol - it allows users to see and use a windows computer in another area. You share keyboard, mouse movements. Lets you use the computer as if you were present with the computer.

What is the RDP port number? 
**A : 3389 is the port number to RDP.**