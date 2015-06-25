# Конфигурация платформы

Конфигурация платформы - это всего лишь коллекция настроек необходимых для указания типа оборудования, используемого приемопередатчика, портов ввода\вывода Вашего узла, таким образом правильно сконфигурированный код автоматически скомпилируется, и Вы сможете выполнять свой скетч на различных типах устройств.

Конфигурация производится посредством использования `#define` перечисленных в основном конфигурационном файле расположенном в `/conf` и `/bconf` папках, Вы можете использовать `#define` для определения большинства параметров прямо в скетче получая возможность связывать скетч и соответствующую конфигурацию оборудования вместе, этот метод называется [**INSKETCH**](inSketch).

## Пример конфигурации

Легче рассмотреть как происходит конфигурация скетча, чем пытаться это объяснить, например [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino), пример сконфигурирован работать на Arduino Ethernet или Arduino UNO/Leonardo/Mega с Ethernet модулем. Конфигурация выглядит следующим образом:

```C
// Configure the framework
#include "bconf/StandardArduino.h"          // Use a standard Arduino
#include "conf/ethW5100.h"                  // Ethernet through Wiznet W5100
#include "conf/Gateway.h"                   // The main node is the Gateway, we have just one node
#include "conf/Webhook.h"                   // Enable DHCP and DNS

// Include framework code and libraries
#include <SPI.h>
#include "Souliss.h"
```

`#include "bconf/StandardArduino.h"` определяет модель ардуины (`bconf` сокращение от *board configuration* (конфигурация платы)) как Стандартная Arduino, с сетевым модулем Wiznet W5100 (либо как Arduino Ethernet) `#include "conf/ethW5100.h"` и настроена как [Шлюз](Gateway).

Файлы **должны быть включены в скетч до использования `#include "Souliss.h"`, в противно случае они не возымеют эффекта**.

## Список доступных файлов конфигурации

Следующие файлы расположены в каталоге `/conf` и определяют одну необходимую функцию каждый

| Имя файла | Описание |
|-----|-----|
| DynamicAddressing.h | Включает динамическую адресацию ([дополнительно](Addressing)|
| ethENC28J60.h | Использовать Ethernet модуль Microchip ENC28J60 |
| ethW5100.h | Использовать Ethernet модуль Wiznet W5100 |
| ethW5200.h | Использовать Ethernet модуль Wiznet W5200 |
| ethW5500.h | Использовать Ethernet модуль Wiznet W5500 |
| Gateway.h | Установить режим работы узла [шлюз](Gateway) |
| Gateway_wLastin.h | Установить режим работы [шлюз](Gateway) с хранением последнего значения | 
| Gateway_wPersistence.h | Установить режим работы [Шлюз](Gateway) с полным хранением | 
| HTTPinterface.h | Включить HTTP интерфейс | 
| IPBroadcast.h | Включить широковещательный IP трафик ([дополнительно](Addressing) |
| ModbusRTU.h | Включить интерфейс Modbus RTU |
| ModbusTCP.h | Включить интерфейс Modbus TCP |
| nRF24L01.h | Использовать nRF24L01(+) 2.4 GHz радио модуль |
| Sleep.h | Включить режим Сна для устройств с питанием от аккумулятора | 
| SmallNetwork.h | Уменьшить размер сети и соответственно использование памяти RAM |
| SuperNode.h | Установить режим работы узла как SuperNode |
| usart.h | Использовать USART для связи с другими узлами (RS485 и беспроводной-usart) |
| Webhook.h | Включить использование DNS и DHCP, для устройств с Wiznet |
| wifiMRF24.h | Использовать Microchip MRF24 WiFi приемопередатчик |
| WirelessExtender.h | Включить режим работы узла как расшеритель беспроводной сети |
| XMLinterface.h | Включить интерфейс XML |

Вам следует обратиться к инструкции по каждой функции для понимания для чего и когда ими воспользоваться.

## Список доступных файлов конфигураций для платы

Следующие файлы расположены в папке `/bconf` и используются для описания платы со всем доступным функционалом.

| Имя файла | Описание |
|---|---|
| Chibiduino_v1.h | Chibiduino, Arduino Duemilanove (совместимые) со встроенным 2.4 GHz радио |
| DevDuino_v2.h | Arduino UNO (совместимые) с модулем nRF24L01 для узлов работающих от аккумулятора |
| DINo_v1.h | Arduino Duemilanove (совместимые) с реле и модулем Microchip ENC28J60 |
| DINo_v2.h | Arduino Leonardo (совместимые) с реле, Wiznet W5200 Ethernet модуль |
| DINo_v2_EthernetBridge_RS485.h  | Arduino Leonardo (совместимые) с реле, Wiznet W5200 Ethernet модулем и RS485 |
| DINo_v2_RS485.h | Arduino Leonardo (совместимые) с реле и RS485 |
| MCU_ESP8266.h | Expressif ESP8266 WiFi SoC |
| Moteino.h | Arduino совместимые с MRF69 900 MHz радио|
| OlimexAVRT32U4.h | Arduino Leonardo (совместимые) со специальной разводкой и UEXT |
| Olimexino328.h | Arduino Duemilanove (совместимые) со специальной разводкой и UEXT |
| Olimexino32U4.h | Arduino Leonardo (совместимые) со специальной разводкой и UEXT |
| OlimexMOD-ENC28J60.h | Microchip ENC28J60 Ethernet модуль для UEXT |
| OlimexMOD-IO.h | I/O плата для UEXT |
| OlimexMOD-IO2.h | I/O плата для UEXT | 
| OlimexMOD-RGB.h | LED плата для UEXT |
| OlimexMOD-WIFI.h | Microchip MRF24 WiFi модуль для UEXT |
| StandardArduino.h | Arduino плата (Duemilanove, UNO, Leonardo or Mega) |
| XBoard.h | Arduino UNO (совместимые) | 
| XBoardRelay.h | Arduino Ethernet (совместимые) с реле |
