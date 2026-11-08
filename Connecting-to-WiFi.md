If you install the firmware using [the web-based tools](https://www.nixies.us/projects/elekstubeips-clock/), you may be able to set up the WiFi access right there. Otherwise the clock will create an access point whenever it can't connect to a network. This is also useful if you use a different method to flash the firmware or if you change the WiFi network the clock is on.

The bottom of the displays takes turns showing the access point's WiFi network name, such as EleksTubeB2C3, and its WiFi password. If the clock tried to join a network and couldn't, it also shows why, as a WiFi problem.

Connect to the Access Point like you do any other WiFi network using the displayed password. When you connect you should be taken to a captive portal where you can configure your WiFi network details -  - if it doesn't display the portal, go to any web page in a browser.

The captive portal displays this page. Click on the *Configure WiFi* button:

![Captive Portal](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/cp.jpg)

After clicking on the *Configure WiFi* button you should see a page like this that lists all of the routers/access points that you can connect to. Select yours and enter the password. You can also change the hostname (change *elekstubeips* to whatever you want). The *Scan* link will make it re-populate the list of access points:

![Connection](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/conn.jpg)

After you have connected successfully you should see this page (the clock will also display the clock's IP address for 5 seconds) and the clock shows its IP address for a few seconds:

![Connected](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/info.jpg)

The access point closes 30 seconds later. If the clock can't join, the displays and the **Info** page say why: **Wrong password?**, **Network not found** or **Can't connect**. The access point stays on so you can try again.

The page has other buttons too:

* **Configure Static WiFi** is the same as Configure WiFi, but also gives the clock a fixed IP address. An empty Subnet means 255.255.255.0, and an empty DNS1 means the gateway.
* **Set Clock Time** sets the clock to your phone's or computer's time, for a clock with no internet connection.
* **Configure Clock** opens the [web UI](#the-web-ui) over the access point.
* **Info** says whether the clock has joined a network, or why it can't, and shows details of the clock. **Reset** restarts it.

Each clock makes up its own access point password the first time it starts. The [Network](#network) page shows it and can change it. To move the clock to a different network later, turn on **WiFi AP** on the Network page and follow the steps above.

If the clock loses its network while it's running, it keeps trying to rejoin, but doesn't open its access point by itself. So if it can't get back on, for example because your router's password changed, unplug it and plug it back in. It opens the access point when it finds it can't join.

Once you are connected to WiFi you will be able to connect to the GUI using http://\<hostname\>.local/, for example [http://ipstube.local/](http://ipstube.local/)
