This page discusses how to connect a Mininet virtual switch to Elbrys' OpenDaylight as a service (ODL-S).

1. Install Mininet virtual machine image for VirtualBox
1. Start Mininet virtual machine
1. Login to Mininet (default user id: mininet, default password: mininet)
1. In Mininet, ensure all of its network interfaces have IP addresses
    1. `ifconfig -a`
    1. If a network interface does not have an IP address, then run dhclient on it
        1.  `sudo dhclient eth1`
1. Collect information about your Mininet environment so you can register your Mininet switch with ODL-S
    1.  In Mininet, print the route table and in the output, on the line with a destination of 'default' collect the IP Address for Gateway (GW IP) and the Interface (often eth0).
        1. `route`
        1. ![Mininet Route Command Output](https://github.com/Elbrys/ODL-S/blob/master/images/mininet-route.png)
1. Start a Mininet topology that uses ODL-S as the remote OpenFlow controller.  ODL-S is at 54.85.212.52.  Use the unsecured channel of 6634.
    1. `sudo mn --controller=remote,ip=54.85.212.52,port=6634 --switch=ovsk --mac`
1. 


