This page discusses how to configure a [Tallac WiFi Access point](https://www.tallac.com) to use Elbrys' ODL-S as its OpenFlow controller.  Tallac and Elbrys have partnered and it is much easier to provision a Tallac AP to ODL-S because of this.  You DO NOT need to use 'Add Device' on the ODL-S dashboard to add a Tallac AP.  It will appear/disappear when your application is running/not running.

1. In the [Tallac cloud management GUI](https://cloud.tallac.com) select the Site that you want to connect to ODL-S.
1. In the [Tallac cloud management GUI](https://cloud.tallac.com) on the left side, select 'Configuration', then select 'OpenFlow Settings', then select 'Edit'.
    1. In the 'OpenFlow Settings' configure the following information to connect it with ODL-S:
         1. OpenFlow Controller:  app.elbrys.com
         1. Port:  6634
         1. Use a Secure Connection:  *DISABLE* (uncheck)
    1. Select 'Save'.
1. Your Tallac AP is now connected to ODL-S.  You may now write an SDN Application to target this AP.  
    1. Check out our sample application here:  https://github.com/Elbrys/FirstSdnApp
    1. For a Tallac AP the switch id is the VNET identifier for the VNET you create via the [Tallac cloud management GUI](https://cloud.tallac.com).
    1. Follow the tutorial on dev.elbrys.com 
    1. When your application is active the Tallac AP will appear on your 'Switches' table in your ODL-S dashboard (sdn-developer.elbrys.com).  When your application is not active the Tallac AP will no longer appear.
