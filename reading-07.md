## Why does this topic matter
RDP is important to understand because if it isn't set up properly, it can allow vulnerabilities in the computer.
[Source](https://www.beyondtrust.com/blog/entry/what-is-rdp-how-do-you-secure-or-replace-it)

1. What is the Secure Shell (SSH) Protocol?
The SSH protocol (also referred to as Secure Shell) is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication, and it protects communications security and integrity with strong encryption. It is a secure alternative to the non-protected login protocols and insecure file transfer methods.

2. What are the typical uses of the SSH protocol?
Corporate networks - provides secure access; interactive and automated file transfers; issuing remote commands; and managing network infrastructure.

3. How does the SSH protocol work?
The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.

4. How is the data kept safe when transmitted between the SSH client and server?
Strong authentication with SSH keys. The most common ones are passwords and public key authentication.

[Source](https://canvas.instructure.com/courses/5949570/discussion_topics/16804599?module_item_id=77798644)

1. What is Windows Remote Desktop Connection?
It gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it. 

2. What is RDP?
Remote Desktop Protocol
It allows remote users to see and use Windows on a device in another location. Key peripherals like your keyboard and mouse are shared with the remote machine, allowing you to use and control it as if you were sitting right in front of it.

3. What is the RDP port number?
Remote Desktop Protocol (RDP) is a Microsoft proprietary protocol that enables remote connections to other computers, typically over TCP port 3389.
[Source](https://www.cisecurity.org/insights/white-papers/security-primer-remote-desktop-protocol#:~:text=Remote%20Desktop%20Protocol%20(RDP)%20is,typically%20over%20TCP%20port%203389.)

## Things I want to know more about - My Notes

For RDP connections to work, you need two components—an RDP server and an RDP client. A typical RDP server is the Windows PC or server you’re connecting to and will control. The client is a PC or mobile device with an RDP client app installed, from which you control the server. Microsoft offers its own client for Windows, macOS, Android, and iOS, with various third-party options available for Linux and other platforms.

RDP is a Windows-only protocol, and you can only establish remote connections using RDP with Windows PCs and Windows Server installations that support it. Not all versions of Windows do—Windows 10 Home, for instance, can only be used as a client to connect to other Windows Remote Desktops, not the other way around.

You can only establish a single connection to Windows PCs that have remote desktop enabled. To connect multiple users at once, you’ll need a Windows server with the Remote Desktop Services (RDS) component installed and enabled.

If you want to establish RDP connections to a secure enterprise network from a remote location, you’ll also need the Remote Desktop Gateway service installed and configured on a suitable Windows Server installation. This also offers increased security, replacing the need for an internal virtual private network (VPN).
All Windows PCs and servers can use RDP to connect to another Windows device, but only certain versions of Windows allow RDP connections. This proprietary protocol rivals the open-source Virtual Network Computing (VNC) protocol commonly used on Linux and other platforms.

GUI - Graphical User Interface
SCP - Secure C Protocol
8 Bits to a Byte
IPv4 - 172.16.254.1 = First three groups need to match when connecting two machines for our purposes.
IPv4 - Older protocol
IPv6 - cause we will run out of IPv4
NAT - Network address translation - Reassigns public addresses - Takes all of our home devices into a single public address.
Above the IPv4 and IPv6, there is TCP UDP Layer

First Layer:
Application Layer: FTP (File Transfer Protocol) --  HTTP (Hypertext Transfer Protocol) --- Telnet. -- DNS (Domain Name Protocol) --- RIP (Routing Info Protocol)

Second Layer: Transport Layer
TCP -- UDP - Connection Protocols - Transport layers

Third Layer:
Internet Layer - IPv6 -- IPv6 -- OSPF --- EIGRP

Fourth Layer: Link Layer
Ethernet -- Frame Relay -- IS IS


DHCP - Dynamic Host C Protocol