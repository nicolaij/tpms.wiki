В TPMS Geely Coolray (SX11) прописаны номера 4-х датчиков. И если поменять колеса с другими датчиками или вовсе без них, то постоянно будет гореть ошибка на приборке. К сожалению, набор комманд ELM327 для самостоятельной замены ID датчиков в мозгах мне не известны. Пусть бы кто сниффернул обмен при записи номеров датчиков лаунчем...

Дело было вечером, делать было нечего... Хотя неправда. Это было долго, занимательно, но в итоге я разобрал радио-протокол TPMS Geely Coolray (SX11). 
Стенд ;) : 
<img width="795" height="604" alt="фото стэнда" src="https://github.com/user-attachments/assets/4eec486f-46b5-4fa7-8de9-0f0a6458a675" />

Спасибо тем кто придумал технологии: SDR, FSK, Deviation, Preamble, Sync bits, Manchester, CRC8 и крутые программы: [rtl-sdr](https://github.com/osmocom/rtl-sdr), [rtl_433](https://github.com/merbanan/rtl_433), [urh](https://github.com/jopohl/urh), [bitbench](https://triq.net/bitbench).

Итого:
* Если у Вас нет датчиков в колёсах (неисправны), то можно имитировать показания.
* Если у Вас стоят колеса с другими датчиками, то можно ловить данные от датчиков и ретранслировать их показания с необходимыми ID для отображения на панели приборов.

Настройки можно сделать в конфиге перед загрузкой esphome, а можно через Web. Необходимо подключиться к точке доступа TPMS/12345678 и в браузере открыть http://192.168.4.1/. _В телефоне рекомендую отключить "Передачу данных", если страничка не открывается._
<img width="700" alt="изображение" src="https://github.com/user-attachments/assets/9435c5d5-b1ae-4a80-8d55-08384a849c00" />

**Sensor car** - это ID датчика, который прописан в мозгах Geely.

**Sensor tire** - это ID датчика, который реально установлен в шине. Если ID не указан, то **Sensor pressure** и **Sensor temperature** будут передаваться каждые 5 мин., если указан, то данные с **Sensor tire** будут ретранслироваться под ID **Sensor car**.

<img width="600" height="51" alt="Снимок экрана от 2026-01-11 21-28-18" src="https://github.com/user-attachments/assets/e309f60d-ee68-4c4c-baf6-c0c42de050f7" />

Чтобы узнать ID датчиков можно спустить шину. Датчики начнут активно передавать информацию. Если в логах не появились данные - то что-то не работает, или датчики не той системы.

![1111768149593683](https://github.com/user-attachments/assets/9093ae74-4959-467a-b4f2-1ba18381c583)

## Hardware
### 1. Custom Lora 
[Конфиг](https://github.com/nicolaij/tpms/blob/main/tpms_lora.yaml) создан для ESP32 S2 Mini и Ra-02. 

<img width="402" height="329" alt="изображение" src="https://github.com/user-attachments/assets/2c198790-8e65-4fb3-b71c-cc33089f587c" /> 

* GPIO13 - NSS
* GPIO10 - MOSI
* GPIO8  - MISO
* GPIO6  - SCK
* GPIO17 - RST
* GPIO21 - DIO0

Предполагаю, что годиться [любой контроллер для ESPHome](https://esphome.io/components/#supported-microcontrollers) и любой модуль LoRa на 433МГц. Можно и не LoRa... СС1101 тоже пойдет.

### 2. Custom CC1101
[Конфиг](https://github.com/nicolaij/tpms/blob/main/tpms_cc1101.yaml) создан для ESP32-C3 и модуля E07-M11010
![1767902495121](https://github.com/user-attachments/assets/8c4bd989-fe88-4d56-a416-d26217f5e947)
* GPIO7 - GDO0
* GPIO0 - CSN
* GPIO6 - SCK
* GPIO1 - MOSI
* GPIO5 - MISO

## Software

Нужен [ESPHome](https://esphome.io/guides/installing_esphome/)
Конфиг тестировался с ESPHome 2025.12.2
