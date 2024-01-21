# Configure your WiFi network

The first time the clock runs this firmware, it will create an access point. Connect to it and you should be taken to a captive portal where you can configure your WiFi network details (sometimes you might need to connect to the AP more than once). The AP will have a name that ends in *elekstubeips*:

![WiFi](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/wifi.jpg)

The captive portal displays this page. Click on the *Configure WiFi* button:

![Captive Portal](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/cp.jpg)

After clicking on the *Configure WiFi* button you should see a page like this that lists all of the routers/access points that you can connect to. Select yours and enter the password. You can also change the hostname (change *elekstubeips* to whatever you want). The *Scan* link will make it re-populate the list of access points:

![Connection](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/conn.jpg)

After you have connected successfully you should see this page (the clock will also display the clock's IP address for 5 seconds):

![Connected](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/info.jpg)

# Configuring the Clock

Remember that hostname in the config portal? Go to [elekstubeips.local](http://elekstubeips.local) (or *whateverhostnameyouentered*.local) and you will see this display. If the device you are on doesn't recognize *.local* hostnames, you will need the IP address that is displayed briefly when the clock connects to WiFi (if you don't remember it, just unplug the clock and plug it back in).

You can set the clock display format using the clock menu. All changes are immediately reflected in the clock display. A key field here is the *Timezone Definition*, this sets the timezone and the DST rules. Follow the link on the GUI to find the right string for your location:

![Clock](docs/clock.jpg)

Clicking on the three bars at the top left allows you to navigate to additional screens. This is the leds screen:

![LEDs](docs/leds.jpg)

This screen allows you to change the clock face.

* The current clock face is hilighted in blue, click on another one to change it. Changing takes a few seconds (it has to unzip the new clock face), you will see the circular meters displayed showing the progress.
* You can upload additional clock faces by clicking on the *Upload* button.
* You can delete clock faces by clicking on the trash can icon.

## Clock Faces
![Clock Faces](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/faces.jpg)

Clock faces have to be in *.tar.gz* format - if you're on a Mac or Linux you can use a command line shell to create these, otherwise there are online tools such as [this one](https://archive.online-convert.com/convert-to-gz).

All of the ones in the image above are in the data/ips/faces directory of this project, so if you delete them from the clock you can just upload them again from there.

Each file contains 10 images *0.bmp* through *9.bmp*. These can be 1, 4, 8, 16 or 24 bit BMP files. I have included a python script in the tools directory that can convert most graphic files to one of the formats the clock can use. It takes a list of files as input and has multiple options to control how the conversion is done. Run it with the -h option to see them all.

The name that appears in the GUI is just the filename with the *.tar.gz* extension removed.