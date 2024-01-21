# Clock Faces
Clock faces have to be in *.tar.gz* format - if you're on a Mac or Linux you can use a command line shell to create these, otherwise there are online tools such as [this one](https://archive.online-convert.com/convert-to-gz).

All of the ones in the image above are in the data/ips/faces directory of this project, so if you delete them from the clock you can just upload them again from there.

Each file has to contain 10 images *0.bmp* through *9.bmp*. It can also contain four additional files *blank.bmp*, *colon.bmp*, *am.bmp* and *pm.bmp* (these are used in the four-digit display if they are there).

The BMP files can be 1, 4, 8, 16 or 24 bit BMP files and should be smaller than or equal to 135x240 pixels. Small images are drawn centered in the display. I have included a python script in the tools directory that can convert most graphic files to one of the formats the clock can use.

The name that appears in the GUI is just the filename with the *.tar.gz* extension removed.

# Weather Icons
Weather icon sets have to be in *.tar.gz* format - if you're on a Mac or Linux you can use a command line shell to create these, otherwise there are online tools such as [this one](https://archive.online-convert.com/convert-to-gz). There are two provided in the data/ip/weather directory.

The file should contain 18 BMP files, 9 for daytime conditions and 9 for nighttime conditions. These are named after the icons used by [openweathermap.org](https://openweathermap.org/weather-conditions). The BMP files can be 1, 4, 8, 16 or 24 bit BMP files and should be smaller than or equal to 128x128 pixels.