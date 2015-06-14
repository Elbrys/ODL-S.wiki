This page discusses how to connect a Mininet virtual switch to Elbrys' OpenDaylight as a service (ODL-S).

1. Install Mininet virtual machine image for VirtualBox
1. Start Mininet virtual machine
1. Login to Mininet (default user id: mininet, default password: mininet)
1. In Mininet, ensure all of its network interfaces have IP addresses
    1. `ifconfig -a`
    1. If a network interface does not have an IP address, then run dhclient on it
        1.  `sudo dhclient eth1`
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
       
1. On your ODL-S dashboard (sdn-developer.elbrys.com) select 'Add Device' and enter the information you collected in the previous step for the device information:
    1.  Friendly Name - Enter a string that will mean something to you.  (e.g. MyMininetSwitch)
    1.  Local IPv4 Address - Enter the value LOCAL-IP collected above.
    1.  Local MAC - Enter ????
    1.  Gateway IP Address - Enter the value GW-IP collected above.
    1.  Gateway Mask - Enter the value GW-MASK collected above.
    1.  Gateway MAC - Enter the value GW-MAC collected above.
    1.  PORTS - Enter the value PORTS collected above.
    1.  WAN PORT - Enter the value WAN-PORT collected above.
1. Start a Mininet topology that uses ODL-S as the remote OpenFlow controller.  ODL-S is at 54.85.212.52.  Use the unsecured channel of 6634.
    1. `sudo mn --controller=remote,ip=54.85.212.52,port=6634 --switch=ovsk --mac`
1. 
