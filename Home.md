# Проект удаленного мониторинга и управления тепловыми насосами Panasonic Aquarea

## Источники информации.
### Проекты на GitHub
https://github.com/Egyras/HeishaMon - корневой проект сообщества  
https://github.com/salakrzy/HeishaMonBoth - наиболее интересное для нас решение с поддержкой RS-485 Modbus
https://github.com/ElVit/esphome_panasonic_heatpump - конфигурации в ESPHome  
https://github.com/Arnold-n/P1P2MQTT - интеграция HeishaMon через MQTT в HomeAssistant

### Промышленные реализации (Airzone)

---

Предлагаемое решение состоит из комнатных мониторов и контроллера, установленного в тепловом насосе, подключаемого через интерфейс RS-485.


В качестве мониторов предлагаются панели:
1. ESP32-S3-Touch-LCD-4 (GT911), дополненные платой, обеспечивающей интерфейс RS-485 и источника питания AC/DC 220V/5V
Приобрести их можно:
* [Озон](https://www.ozon.ru/product/esp32s3-lvgl-wifi-bluetooth-sovmestimyy-modul-displeya-480x480-2426408955/?_bctx=CAQQx4FO&at=z6tOQy6B3c44oOvAs4N8vGQtNqozpycq7XP7rcNYmWnP&hs=1)
* [AliExpress](https://aliexpress.ru/item/1005006622809642.html?sku_id=12000037851833823&spm=a2g2w.productlist.search_results.2.78087876QoWGCY)
2. [ESP32-S3-Touch-LCD-4](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4) разработки компании Waveshare
Приобрести их можно:
* [Ozon](https://www.ozon.ru/product/esp32-s3-maketnaya-plata-s-4-dyuymovym-kvadratnym-emkostnym-sensornym-ekranom-2440226386/?at=k2to8R0MYcjX120nIWMVgKmszvjGmRS4q91O4fm5YrnN)
* [AliExpress](https://aliexpress.ru/item/1005007906933040.html?sku_id=12000042793429808)  

---

## Resources
### Schematic Diagrams
[ESP32-S3-Touch-LCD-4 Schematic diagram](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4datasheet.pdf)
[ESP32-S3-Touch-LCD-4-V2 Schematic diagram](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4-V2-Sch.pdf)
[ESP32-S3-Touch-LCD-4-V3 Schematic diagram](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_V3.0.pdf)
Project Diagrams
[ESP32-S3-Touch-LCD-4 3D PDF](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/Esp32-s3-touch-lcd-4_3d.pdf)
[ESP32-S3-Touch-LCD-4 3D STP](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/Esp32-s3-touch-lcd-4_asm.zip)
### Demo
[ESP32-S3-Touch-LCD-4 Demo](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_democode.zip)
[ESP32-S3-Touch-LCD-4-V2 Demo](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_democode_V2.zip)
[ESP32-S3-LCD-4 Demo](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-LCD-4_Demo.zip)
### Datasheets
* ESP32-S3
[ESP32-S3 Datasheet](https://files.waveshare.com/wiki/common/Esp32-s3_datasheet_en.pdf)
[ESP32-S3 Technical reference manual](https://files.waveshare.com/wiki/common/Esp32-s3_technical_reference_manual_en.pdf)
[ESP32-S3-WROOM-1 Datasheet](https://files.waveshare.com/wiki/common/Esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
* Display
[GT911 Datasheet](https://files.waveshare.com/wiki/common/GT911_EN_Datasheet.pdf)
* Other Components
[SW6106 Datasheet](https://files.waveshare.com/wiki/common/SW6106%20Datasheet.pdf)
[TCA9554 Datasheet](https://files.waveshare.com/wiki/common/tca9554.pdf)
[TJA1051 Datasheet](https://files.waveshare.com/wiki/common/TJA1051.pdf)
### Software Tools
* Arduino
[Arduino IDE Official download link](https://www.arduino.cc/en/software/)
* VScode
[VScode official website](https://code.visualstudio.com/download)
### Debugging Tool
[SSCOM Serial port and network debugging assistant](https://files.waveshare.com/wiki/common/Sscom5.13.1.zip)
[USB-CAN-A_TOOL](https://files.waveshare.com/wiki/USB-CAN-A/Tool/USBCANV2.10.zip)
### Firmware flashing tool
[ESP32 firmware flashing tool](https://files.waveshare.com/wiki/common/ESP32_S3_flash_download_tool.zip)
### Other Resource Links
[ESP32-Arduino official documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/index.html)
[ESP32-Arduino official resources](https://github.com/espressif/arduino-esp32)
[ESP-IDF official resources](https://github.com/espressif/esp-idf)
[LVGL official documentation](https://docs.lvgl.io/master/intro/introduction/index.html)





# Принципиальная электрическая схема

<img width="1280" alt="SCH_Schematic1_1-ESP32-WROOM-32UE_2025-09-03" src="https://github.com/user-attachments/assets/5c89d699-6506-43bc-a50f-7304306b145e" />  
<img width="1280" alt="SCH_Schematic1_2-Power_2025-09-03" src="https://github.com/user-attachments/assets/dc7eb459-d8a9-42fb-91b5-bfe3d2092eac" />  
<img width="1280" alt="SCH_Schematic1_3-RS485_2025-09-03" src="https://github.com/user-attachments/assets/57d4e18a-8fc5-49b0-8454-8f11764e6cc9" />  

---

[SCH_Schematic1_2025-09-03.pdf](https://github.com/user-attachments/files/22126434/SCH_Schematic1_2025-09-03.pdf)

