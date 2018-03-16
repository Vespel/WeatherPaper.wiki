Welcome to the WeatherPaper wiki!

I looking for low energy consumption weatherstation and then I found epaper. So raspberry pi is obvious and ruuvitag to sensors.

So what you need
-Ruuvitags
https://tag.ruuvi.com/
-raspberry pi zero w . (small)
https://www.raspberrypi.org/products/raspberry-pi-zero-w/
-waveshare epaper display (7.5 inch)
https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT5
-pictureframe

solder 7 wires to raspberry or use pins

DSC_0831DSC_0831.JPG3891x2189 2.97 MB
install rasbian to raspberry

use python to get ruuvitag data and show it to epaper.(i remove some personal data for picture)

_20180228_122841_20180228_122841.JPG1200x872 292 KB
I also show forecast data from yr.no api. I use python BeautifulSoup
https://www.crummy.com/software/BeautifulSoup/bs4/doc/2

datasource example:
https://www.yr.no/place/Finland/Laponia/Rovaniemi/forecast.xml2
