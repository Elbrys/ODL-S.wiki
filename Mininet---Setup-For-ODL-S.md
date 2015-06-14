This page discusses how to connect a Mininet virtual switch to Elbrys' OpenDaylight as a service (ODL-S).

1. Install Mininet virtual machine image for VirtualBox
1. Add Host-only adapter to Mininet VM image (so you can SSH into the Mininet VM) - we assume this is adapter 2 (eth1 in Mininet)
1. Add a second NAT adapter to Mininet VM image (so you can configure the Mininet switch to communicate with internet) - we assume this is adapter 3 (eth2 in Mininet).
1. Start Mininet virtual machine
1. Login to Mininet (default user id: mininet, default password: mininet)
1. In Mininet, ensure all of its network interfaces have IP addresses
    1. `ifconfig -a`
    1. For each network interface that does not have an IP address, run dhclient on it
        1.  `sudo dhclient eth1`
1. Collect information about your Mininet environment so you can ssh to it later
    1.  In Mininet, obtain the IP address for the host-only adapter (call this SSH-IP).  In virtualbox if you made it adapter 2 then it will be eth1 in Mininet.  In the example below it has an ip address of 192.168.56.102.  You can test it by opening a terminal window on your host computer (not in Virtualbox) and pinging that IP.
        1. `ifconfig eth1`
        1.  ![Mininet route Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-eth1-ifconfig.png)
1. Collect information about your Mininet environment so you can register your Mininet switch with ODL-S
    1.  In Mininet, print the route table and in the output, on the line with a destination of 'default' collect the IP Address for Gateway (call this GW-IP) and the Interface (call this GW-IFACE).  In the example below the GW-IP is 10.0.2.2 and the GW-IFACE is eth0.
        1. `route`
        1. ![Mininet route Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-route.png)
    1.  In Mininet, output the configuration of the GW-IFACE using ifconfig.  In this output obtain the inet-addr value (call this LOCAL-IP), obtain the Mask (call this GW-MASK).  In the example below the LOCAL-IP is 10.0.2.15 and GW-MASK is 255.255.255.0.
        1. `ifconfig`
        1. ![Mininet ifconfig Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-ifconfig.png)
    1.  In Mininet, obtain the MAC address for GW-IP using arp command (call this GW-MAC).  In the example below our GW-IP is 10.0.2.2 and the result from the arp command for this is 52:54:00:12:35:02
        1. `arp -a 10.0.2.2`
        1. ![Mininet arp Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-arp.png)
1. 
1. Open a terminal window on your host computer (not in VirtualBox) and SSH into Mininet using the SSH-IP you found earlier and the flag that allows you to start xterms (-X). 
    1. `ssh -X mininet@192.168.56.102`
    1. username: mininet, password: mininet
    1. In this window start a Mininet topology that uses ODL-S as the remote OpenFlow controller.  ODL-S controller is listening at 54.85.212.52.  Use the unsecured channel of 6634. 
        1. `sudo mn --controller=remote,ip=54.85.212.52,port=6634 --switch=ovsk --mac`
        1. ![Mininet topology Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-topology.png)
    1. Next, launch an xterm window for host 1
        1. `xterm h1`
1. Open a second terminal window on your host computer and SSH (again) into Mininet using the SSH-IP you found earlier.
    1. `ssh -X mininet@192.168.56.102`
    1. username: mininet, password: mininet
    1. In this window add the second NAT port you added to the Mininet virtual machine to the Mininet switch (S1) using the ovs-vsctl command.  The command assumes that the NAT port was the 3rd adapter added in the VM and therefore is interface eth2 in Mininet.
        1. `sudo ovs-vsctl add-port s1 eth2`
    1. Next, in this window show OpenFlow information using the ovs-ofctl command on the switch in your mininet topology.  In the output obtain the dpid (call this DPID) and port numbers.  In the example below we run ovs-ofctl on the mininet switch s1.  The dpid is 1 and there are 
        1. `sudo ovs-ofctl show s1`
        1. ![Mininet ovs-ofctl Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-ofctl.png)
1. On your ODL-S dashboard (sdn-developer.elbrys.com) select 'Add Device' and enter the information you collected in the previous step for the device information:
    1.  Friendly Name - Enter a string that will mean something to you.  (e.g. MyMininetSwitch)
    1.  Local IPv4 Address - Enter the value LOCAL-IP that you collected above.
    1.  Local MAC - Enter ????
    1.  Gateway IP Address - Enter the value GW-IP that you collected above.
    1.  Gateway Mask - Enter the value GW-MASK that you collected above.
    1.  Gateway MAC - Enter the value GW-MAC that you collected above.
    1.  PORTS - Enter the value PORTS that you collected above.
    1.  WAN PORT - Enter the value WAN-PORT that you collected above.