<h1>WeThermic's wiki home.</h1>
<img align='left' width='10%' src='https://github.com/fra589/WeThermic/blob/master/FreeCAD/Capture%20d%E2%80%99%C3%A9cran_2024-05-17_12-25-46.png' />

WeThermic is a weather station, indicating on it's own screen:  

    - wind speed,
    - air temperature,
    - atmospheric pressure.

As well, WeThermic is able to display the corresponding curves on a web browser, via a WiFi network, with an historic duration of 5 minutes. 
This is intended to help detect thermal ascents in free flight flying model aircraft.  

---
Hardware:

- 3D printed case: [FreeCAD file, STL files and metal part blueprint](https://github.com/fra589/WeThermic/tree/master/FreeCAD)
- 1 x [Wemos D1 mini ESP8266 WiFi microcontroller card](https://www.az-delivery.de/en/products/d1-mini-v3)
- 1 x 3D printed wind sensor:
  - 2 x [Ø2x2 neodymium magnet](https://www.supermagnete.fr/eng/disc-magnets-neodymium/disc-magnet-2mm-2mm_S-02-02-N)
  - 1 x [Hall effect sensor KY-003](https://www.az-delivery.de/en/products/hall-sensor-modul-digital)
- 1 x [Bosch BMP180 temperature and pressure sensor](https://www.az-delivery.de/en/products/azdelivery-gy-68-bmp180-barometrischer-sensor-luftdruck-modul-fur-arduino-und-raspberry-pi)
- 1 x [Thermistor 10KΩ MF52B B3435 1%](https://www.amazon.fr/dp/B09BV65GMZ?psc=1&ref=ppx_yo2ov_dt_b_product_details)
- 1 x [I2C SSD1306 OLED screen, 0.96 Inch, 128x64 Pixel](https://www.az-delivery.de/en/products/0-96zolldisplay?variant=26462805705)

---
Electrical diagram:  
<p align="center">
<img src='https://github.com/fra589/WeThermic/blob/master/images/schemas_cablage.svg' width='80%' />
</p>

