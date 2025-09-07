# Проект удаленного мониторинга и управления тепловыми насосами Panasonic Aquarea

## Источники информации.
[Поиск информации в Интернете](https://github.com/aksay-dev/CN105-Gateway/wiki/%D0%9F%D0%BE%D0%B8%D1%81%D0%BA-%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D0%B8-%D0%B2-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82%D0%B5)  
### Открытые проекты на GitHub
https://github.com/Egyras/HeishaMon - корневой проект сообщества  
https://github.com/salakrzy/HeishaMonBoth - наиболее интересное для нас решение с поддержкой RS-485 Modbus
https://github.com/ElVit/esphome_panasonic_heatpump - конфигурации в ESPHome  
https://github.com/Arnold-n/P1P2MQTT - интеграция HeishaMon через MQTT в HomeAssistant  
https://github.com/DomiStyle/esphome-panasonic-ac - интеграция ESP32, поддерживаемого ESPHome в HomeAssistant  
### Открытые проекты из других источников  
Интересная схема - [schematic.pdf](https://github.com/user-attachments/files/22186601/schematic.pdf)  
https://www.ingeniousmakers.com/index.php/2021/08/03/panasonic-climate-wifi-interface-for-esphome-and-home-assistant/ - Интерфейс теплового насоса Panasonic для ESPHome и Home Assistant  
### Полезная информация  
[Официальный сайт Waveshare](https://www.waveshare.com/product.htm)  
[Источник питания MeanWell IRM-03-12S](https://www.mean-well.ru/store/IRM-03-12S/)  

#### Последняя версия (v 3.9) контроллера из проекта [salakrzy](https://github.com/salakrzy/HeishaMonBoth):

1. Принципиальная схема   
<img alt="17571278298333900135370052477953" src="https://github.com/user-attachments/assets/1b7af01f-bd06-4294-bd66-b6109a1f509b" />  

2. Подключение RS-485  
<img width="992" height="387" alt="17571280672864500400501641994280" src="https://github.com/user-attachments/assets/9fa5035c-76e4-4e4c-97fe-6a2351a3f215" />  

3. Подключение сетевого модуля Wiznet W5500 к контроллеру  
<img width="864" height="483" alt="17571284869313966983949905601209" src="https://github.com/user-attachments/assets/2215737b-7b46-4dc9-a016-5e003f7131dd" />  

---

## Базовые дисплейные модули, которые будут выступать в качестве терминалов:  
1. ESP32-4848S040 (GT911)  
Приобрести их можно здесь:  
* [Ozon](https://www.ozon.ru/product/esp32s3-lvgl-wifi-bluetooth-sovmestimyy-modul-displeya-480x480-2426408955/?_bctx=CAQQx4FO&at=z6tOQy6B3c44oOvAs4N8vGQtNqozpycq7XP7rcNYmWnP&hs=1)
* [AliExpress](https://aliexpress.ru/item/1005008214872438.html?sku_id=12000044262655270&spm=a2g2w.productlist.search_results.0.51c962a8ICfFMF)

2. ESP32-S3-Touch-LCD-4 разработки компании [Waveshare](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4) с интерфейсом RS-485 и CAN BUS
Приобрести их можно здесь:  
* [Ozon](https://www.ozon.ru/product/esp32-s3-maketnaya-plata-s-4-dyuymovym-kvadratnym-emkostnym-sensornym-ekranom-2440226386/?at=k2to8R0MYcjX120nIWMVgKmszvjGmRS4q91O4fm5YrnN)
* [AliExpress](https://aliexpress.ru/item/1005007582119640.html?spm=a2g0o.detail.pcDetailBottomMoreOtherSeller.9.d22aQwkbQwkbYI&gps-id=pcDetailBottomMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=d109cc2d-3f35-4595-8847-4728b1ac0293&_t=gps-id%3ApcDetailBottomMoreOtherSeller%2Cscm-url%3A1007.40050.354490.0%2Cpvid%3Ad109cc2d-3f35-4595-8847-4728b1ac0293%2Ctpp_buckets%3A668%232846%238110%231995&pdp_ext_f=%7B%22order%22%3A%2294%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%7D&pdp_npi=6%40dis%21EUR%2131.20%2128.20%21%21%2135.53%2132.11%21%402103856417569898497078421e1e87%2112000047804893576%21rec%21ES%21%21ABXZ%211%210%21n_tag%3A-29910%3Bd%3A106fa7cd%3Bm03_new_user%3A-29895%3BpisId%3A5000000177302311&utparam-url=scene%3ApcDetailBottomMoreOtherSeller%7Cquery_from%3A%7Cx_object_id%3A1005007582119640%7C_p_origin_prod%3A&gatewayAdapt=esp2rus&sku_id=12000041383595750)  

3. GC9503-RS485-SHT20 с интерфейсом RS-485 и датчиком температуры и влажности SHT-20
Приобрести их можно здесь:  
* [AliExpress](https://aliexpress.ru/item/1005007906933040.html?sku_id=12000042793429809)  

---

## Ресурсы
### ESP32-4848S040  
[Принципиальная схема модуля](https://github.com/aksay-dev/CN105-Gateway/wiki/ESP32%E2%80%904848S040)  
[Информация с сайта-производителя jczn1688](http://pan.jczn1688.com/1/ESP32%20module)  
[Описание модуля](https://homeding.github.io/boards/esp32s3/panel-4848S040.htm)  

---

### ESP32-S3-Touch-LCD-4
#### Schematic Diagrams
[ESP32-S3-Touch-LCD-4 Schematic diagram](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4datasheet.pdf)  
[ESP32-S3-Touch-LCD-4-V2 Schematic diagram](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4-V2-Sch.pdf)  
[ESP32-S3-Touch-LCD-4-V3 Schematic diagram](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_V3.0.pdf)  
#### Project Diagrams
[ESP32-S3-Touch-LCD-4 3D PDF](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/Esp32-s3-touch-lcd-4_3d.pdf)  
[ESP32-S3-Touch-LCD-4 3D STP](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/Esp32-s3-touch-lcd-4_asm.zip)  
#### Demo
[ESP32-S3-Touch-LCD-4 Demo](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_democode.zip)  
[ESP32-S3-Touch-LCD-4-V2 Demo](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_democode_V2.zip)  
[ESP32-S3-LCD-4 Demo](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-LCD-4_Demo.zip)  
#### Datasheets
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
#### Software Tools
* Arduino  
[Arduino IDE Official download link](https://www.arduino.cc/en/software/)  
* VScode  
[VScode official website](https://code.visualstudio.com/download)  
### Debugging Tool

[SSCOM Serial port and network debugging assistant](https://files.waveshare.com/wiki/common/Sscom5.13.1.zip)  
[USB-CAN-A_TOOL](https://files.waveshare.com/wiki/USB-CAN-A/Tool/USBCANV2.10.zip)  
### Firmware flashing tool

[ESP32 firmware flashing tool](https://files.waveshare.com/wiki/common/ESP32_S3_flash_download_tool.zip)  
#### Other Resource Links

[ESP32-Arduino official documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/index.html)  
[ESP32-Arduino official resources](https://github.com/espressif/arduino-esp32)  
[ESP-IDF official resources](https://github.com/espressif/esp-idf)  
[LVGL official documentation](https://docs.lvgl.io/master/intro/introduction/index.html)  

---

[Доработка терминалов](https://github.com/aksay-dev/CN105-Gateway/wiki/%D0%94%D0%BE%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D1%82%D0%B5%D1%80%D0%BC%D0%B8%D0%BD%D0%B0%D0%BB%D0%BE%D0%B2)  
[Контроллер CN105GW v0.1.0](https://github.com/aksay-dev/CN105-Gateway/wiki/%D0%9F%D0%B5%D1%80%D0%B2%D1%8B%D0%B9-%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80%D0%B0)  
[Контроллер CN105GW v0.3.0](https://github.com/aksay-dev/CN105-Gateway/wiki/CN105GW-v0.3.0)  
[Технические требования к контроллеру](https://github.com/aksay-dev/CN105-Gateway/wiki/%D0%A2%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B5-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BA-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80%D1%83)  
[Технические требования к терминалу](https://github.com/aksay-dev/CN105-Gateway/wiki/%D0%A2%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B5-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BA-%D0%B4%D0%BE%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B5-%D0%B4%D0%B8%D1%81%D0%BF%D0%BB%D0%B5%D0%B9%D0%BD%D0%BE%D0%B3%D0%BE-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8F-ESP32%E2%80%904848S040)  

