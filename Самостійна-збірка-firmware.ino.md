### **Важливо мати актуальну версію Arduiono IDE не нижче 2.1**
### Також важливо мати актуальні board managers
### **https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json**
### **або шукати "esp32 by Espressif Systems" версіі 2.0.14**
***
Сторонні бібліотеки: 
  - ESP Async WebServer 2.7.0
  - Adafruit SSD1306 2.5.9
  - home-assistant-integration 2.1.0
  - NeoPixelBus 2.7.8
  - NTPTime 1.2.1
  - WiFiManager 2.0.16-rc.2
  - AsyncTCP 1.1.4
  - ArduinoJson 7.0.3
  - ArduinoWebsockets 0.5.3
  - BME280 3.0.0
  - SHT2x 0.5.0
  - SHT31 0.5.0
  - BH1750 1.3.0


***
# Adafruit_GFX_Library.h
[репозіторій](https://github.com/adafruit/Adafruit-GFX-Library)

бібліотека потрібна для роботи дісплея

_**ВАЖЛИВО**_: для підтримки кирилличного шрифту потрібна модіфікована версія . Можна взяти або збережену в нашому репозіторіі, або власноруч замінити файл glcdfont.c в папці з бібліотекою на [цей](https://github.com/v00g100skr/ukraine_alarm_map/blob/master/libs/glcdfont.c)

копія останної на момент написання версії (з модіфікованим glcdfont.c) збежена в цьому репозіторіі в папці [/libs](https://github.com/v00g100skr/ukraine_alarm_map/tree/master/libs)
***
# async.h
[репозіторій](https://github.com/MatheusAlvesA/ArduinoAsync)

бібліотека потрібна для асінхронной роботи модулей прошивки

копія останної на момент написання версії збежена в цьому репозіторіі в папці [/libs](https://github.com/v00g100skr/ukraine_alarm_map/tree/master/libs)
***
## Як ставити біблотеки
1. через меню library manager, шукаючі по назві
2. ручним способом через меню _**sketch / include library / .add ZIP library**_ . туди можна додавати скачані с github zip-архіви бібліотек

## Як знайти архів біблотеки в сторонньму репозіторії
1. перейти в репозиторій по посиланню
2. знайти зелену кнопку Code і натиснути
3. Download ZIP



