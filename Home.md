Welcome to the OneWire-WX-Station wiki!


# Hardware 
This project was originally created for a the MakerFocus ESP8266 WIFI Development Board with 0.91 Inch display. 
_although it should be easily modified for normal ESP8266._
[Link to Hardware Board on Amazon.com](http://a.co/1gxzoEr)


# Sensors 
Outside of the standard Dallas One Wire Weather station, I purchased some additional sensors to capture data not accounted for in the standard One Wire weather station. 

## I2C

### BME280
This is a sensor to detect Bar0metric Pressure, Relative Humidity, and Air Temperature. The One-Wire station did not have a sensor for Relative Humidity or Barometric Pressure. 

I purchased the [Diymore Digital Breakout BME280 Temperature Humidity Barometric Pressure Sensor Module with i2c for Arduino](http://a.co/7Ak5Wie) from Amazon.com

### VEML6070 
This is a UV Light Sensor. At the moment still testing this, but wanting to see if I can use this to perform basic cloud detection. 

UV Sensitivity Detection Light Sensor for Arduino I2C, the specific one I am using was purchased from [Ebay](https://www.ebay.com/itm/VEML6070-UV-Sensitivity-Detection-Light-Sensor-for-Arduino-I2C-GY-VEML6070/311745667511?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649)




