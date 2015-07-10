This page discusses the general process to configure other vendor's openflow-enabled switches to ODL-S.  This is a general process definition and is intended as guidance.  It is not guaranteed to work with all vendor's switches.  If you have a specific switch vendor you would like supported please send a request to support@elbrys.com

1. Boot Switch
1. Connect an endpoint to an OpenFlow controlled port on your switch
1. Ensure the endpoint can reach the internet
1. Configure ODL-S as the switch's OpenFlow controller
    1. Provide a network connection from the switch to the internet
    1. Ensure the switch can communicate on port 6634 to the internet
    1. Configure the switch's OpenFlow controller settings to point to ODL-S:
        1. IP address:  54.85.212.52
        1. Port: 6634
        1. OpenFlow version: 1.0
1. Ensure the port on which the endpoint is connected is OpenFlow controlled (check switch vendor's docs)
1. Collect information needed for ODL-S to control traffic on your switch
    1. Validate your changes:
         1.  `show openflow instance odls`
              1.  NOTE: validate the items you configured such as Configured OF Version, instance name, member list vlan, listen port, the controller id and that the connection status of the controller id is 'Connected'.
              1.  NOTE:  Copy down the **DPID**, Datapath ID (you can ignore leading zeros).  You will need this later when we set up this switch in the ODL-S Dashboard.
    1. Obtain the **LOCAL-IP** and **GW-IP** for the switch
         1. `show ip`
              1.  NOTE: On the DEFAULT_VLAN line, obtain the IP Address, this is the LOCAL-IP.
              1.  NOTE: At the top of the information, obtain the IP address for the Default Gateway, this is the GW-IP
    1. Obtain the **LOCAL-MAC** 
        1. `walkmib ifPhysAddress`
             1.  NOTE:  For the interface (port) number to which the switch is connected to WAN (router) collect the MAC address, this is the LOCAL-MAC
    1. Obtain the **GW-MAC**
         1.  `show mac-address`
              1.  NOTE:  For the interface (port) number to which the switch is connected to WAN (router) collect the first MAC address, this is the GW-MAC
1. On ODL-S dashboard (sdn-developer.elbrys.com), you need to add the switch in the ODL-S dashboard (if you already added the HP device then you do not need to add it again, just double check the values and then 'Reconnect Device' in ODL-S dashboard).
    1. On the Devices table click Add Device
    1. Enter the values you collected above as defined in following table, when complete click save.

| ODL-S Add Device Field        | Value To Enter           |
| ----------------------------- |--------------------------|
| Friendly Name                 | Enter a string that will mean something to you.  (e.g. MyHPSwitch)|
| Local IPv4 Address            | **LOCAL-IP** |
| Local MAC                     | **LOCAL-MAC** |
| Gateway IP Address            | **GW-IP** |
| Gateway Mask                  | **GW-MASK** |
| Gateway MAC                   | **GW-MAC** |
| PORTS                         | **PORTS** |
| WAN PORT                      | **WAN-PORT** |
| Datapath Id                   | **DPID** |


1. On ODL-S dashboard, hit your browser's 'refresh' button.  The switch you just added (or reconnected) should be green and when you click on it, it should have a status of 'connected'.  
    1.![ODL-S With Switch Added](https://github.com/Elbrys/ODL-S/blob/master/images/odls-deviceadded.png)
1. Your SDN Switch is connected to ODL-S, in the future when you break the connection between the switch and ODL-S (via power down of switch, or network disconnect) you will only need to start the switch and then go to ODL-S and click 'Reconnect Device'.
1. You may now write an SDN Application to target this switch (remember the **DPID** because you will need this when your write/run your SDN application).