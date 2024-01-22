Remember that hostname in the config portal? Go to [elekstubeips.local](http://elekstubeips.local) (or *whateverhostnameyouentered*.local) and you will see this display. If the device you are on doesn't recognize *.local* hostnames, you will need the IP address that is displayed briefly when the clock connects to WiFi (if you don't remember it, just unplug the clock and plug it back in).

Clicking on the three bars at the top left of the page allows you to navigate to each screen.

When you make a change with this GUI it is immediately reflected in the clock display, and any change you make directly on the clock will also be immediately reflected in this GUI. You don't need to hit a save or a set button. The changes you make will also be saved to non-volatile storage every 60 seconds or so, so if you cycle the power on the clock it will come back up in the same state.
# Status Display
If an important event occurs, a message is displayed for about 5 seconds at the bottom of each screen. Typically you only see these as the clock starts up, typically in this order:
* _setup..._
* _Connecting..._ - The clock is trying to connect to WiFi
* The clock's SSID
* The clock's IP address
* _AP Destroyed_ - This only if the clock created an access point because it couldn't connect to WiFi. The access point is closed 30 seconds after it successfully connects.
* _NTP time received..._
# Clock
You can set the clock display format using the clock menu. All changes are immediately reflected in the clock display. A key field here is the *Timezone Definition*, this sets the timezone and the DST rules. Follow the link on the GUI to find the right string for your location:

![Clock](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/clock.jpg)

# LEDs
This is the backlight configuration screen. You can select different effects from the drop down and configure each one:

![LEDs](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/leds.jpg)

# Files
This screen allows you to change the clock face and the weather icons.

* Select either *Clock Faces* or *Weather Icons* at the top to see the list for each.
* The current clock face/icon set is hilighted in blue, click on another one to change it. Changing takes a few seconds (it has to unzip the new images), you will see circular meters displayed showing the progress.
* You can upload additional clock faces by clicking on the *Upload* button.
* You can delete clock faces by clicking on the trash can icon - you can delete the currently selected set.

![Clock Faces](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/faces.jpg)
# Weather
This screen allows you to configure the weather forecast shown when *Display* mode is set to *weather*.

The weather information is retrieved from [openweathermap.org](https://openweathermap.org/) using version 2.5 of their API. You will need to get an API key from them to use with this software. This free plan allows you to make 1,000,000 calls to their API per month. That is over 32,000 calls per day, or around 1 call every 3 seconds. The firmware makes a call once every 30 minutes, so you could run several clocks with the one API key and not worry.

The code for retrieval of the weather data is well encapsulated, so if you have some other source of data you would prefer to use, you could always write a class to do so.

On this screen you will need to provide:
* Your API key
* The latitude and longitude you want the weather forecast for. It isn't hard to get this from google.
* Choose *Imperial* for farenheit and *Metric* for celsius. Openweathermap reports the temperatures in Kelvin, but I didn't think anyone would want to display those.

You can also click the *Get Weather* button to force an update if you want to. The display can take over 10 seconds to redraw with the new data.

![Clock Faces](https://github.com/judge2005/EleksTubeIPS/blob/main/docs/weather.jpg)

# Info
This screen is for the data nerds amongst you. It shows interesting information about the clock such as IP address, MAC address, Program size, free heap, file system size, free space on the file system, last time it synced the time with NTP etc. etc.

# Buttons
The *Mode* button on the clock cycles through the time, date and weather displays. If you have the Clock web page open at the time that you click this button, you will see the *Display* value change every time you click this button, which I think is pretty cool!