# Lab 01 Virtual Firewalls and Windows 10 Configureation

08/30/2022

With this being the first lab for SYS-255 the overall idea was to configure a firewall and the first VM work station for my network that will be expanded upon as the course advanced. This was my first experence with vSphere and the VM network. 

**Important to remember for new vSphere VMs**
- Configure network adapter to LAN from WAN
- Configure machine/change system name and hostname  

The first step in configuration for the Firewall was to assign networks to the interfaces and configure IP addresses for those interfaces.
- WAN Network Adapter em0
   - 10.0.17.111/24
- LAN Network Adapter em1 
   - 10.0.5.2/24
- WAN upstream gateway 10.0.17.2