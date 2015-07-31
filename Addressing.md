# Введение

Взаимодействие между узлами Souliss основано на транспортном протоколе vNet который позволяет поддерживать разные коммуникационные интерфейсы, а также маршрутизацию и соединения типа мост между узлами, таким образом каждый узел может иметь один или более адресов всоответствии с таблицей ниже

| Среда передачи | Начало диапазона |  Конец диапазона |
|---|---|---|
| M1 – UDP/IP  |  0x0000 | 0x00FF |
| M1 – UDP/IP in User Mode | 0x0100 | 0x64FF |
| M2 - 2.4 GHz IEEE 802.15.4 | 0x6500 | 0xAAFF |
| M3 – UDP/IP Broadcast | 0xAB00 | 0xBBFF |
| M4 – Not Used | 0xBC00 | 0xCCFF |
| M5 – USART | 0xCE00 | 0xDFFF |

| Адрес | Описание |
| --- | --- |
| 0xFF01 - 0xFCFF | Multicast address |
| 0xFDFF | Broadcast (that cannot be re-broadcasted) |
| 0xFEFF | Broadcast (that has been re-broadcasted) |
| 0xFFFF | Broadcast (that can be re-broadcasted) |

Кадры vNet могут быть инкапсулированы в другие транспортные протоколы используемые для связи, как это происходит при использовании IP, и в этом случае необходимо соответствие между vNet и IP адресом.

Назначение адреса требует использовать конструкцию
```SetAddress(address,subnet, supernode); ``` более подробно [здесь.](Supported Network Architecture)

## Использование Ethernet узлов со статическим IP адресом

Узлам взаимодействующим по Ethernet нужен адрес из Media 1, который должен совпадать с последним байтом назначенного IP адреса. Пример присвоения обоих адресов и IP и vNet ниже

```C 
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
#define Gateway_address 77
#define myvNet_address  ip_address[3]       // The last byte of the IP address (77) is also the vNet address
#define myvNet_subnet   0xFF00
#define myvNet_supern   Gateway_address

void setup()
{   
    ...

     // Set network parameters
    SetIPAddress(ip_address, subnet_mask, ip_gateway);
    SetAsGateway(myvNet_address);   
}
```

Адрес *myvNet_address* соответствует последнему (третьему, так как нумерация массива начинается с нуля) байту IP адреса, это позволяет каждому узлу легко получить IP адрес, начиная с адреса vNet. По этой причине первые три байта называются *BASE_IP_ADDRESS* и последний vNet адрес.

## Использование Ethernet узлами динамической IP адресации

Некоторые узлы могут использовать DHCP для получения динамического IP адреса, в соответствии с документацией на [оборудование](Supported Hardware Platform) определите устройства которые поддерживают эту функцию. Если Ваше поддерживает, Вам более не потребуется указывать IP адрес, а всего лишь

```C 
void setup()
{   
    ...
     // Get the address from the DHCP server (generally your router)
    GetIPAddress();
    SetAsGateway(myvNet_dhcp);   
}
```

Как сказано в описании, [SoulissApp](SoulissApp) способно автоматически обнаружить [шлюз](Gateway) и соответственно Вам не требуется вносить IP адрес вручную, достаточно просто запустить SoulissApp без указания IP адреса и это автоматически задействует функцию автоматического поиска.
На некоторых устройствах Android это может не сработать, и Вам придется определить адрес узла используя дополни тельное приложение, например, Fing которое покажет все устройства в сети, и задать вручную адрес IP в SoulissApp.

### Избавиться от зависимости между vNet и IP адресом

В в Вашей сети как минимум [шлюз](Gateway) должен использовать адрес из Media 1, так как [пользовательские интерфейсы](User Interfaces) работаю со средой передачи данных vNet. Если имеются другие Ethernet / IP узлы, они могуд использовать как Media 1 так и Media 3, разница лиш в том что в Media 3 нет необходимости в соответствии между vNet и IP адресом.

Взаимодействие в Media 3 осуществляется посредством широковещательных IP пакетов, узлы определяют относящиеся к ним пакеты по адресу vNet включенному во фрейм. Это особенно полезно когда узлы получают IP адрес от DHCP, и таким образом Вы не можете указать соответствие при назначении адреса vNet.

Чтобы задействовать использование Media 3, нужно включить в скетч ```#include "conf/IPBroadcast.h"``` как последнюю доступную конфигурационную опцию и затем указать vNet адрес используя ```SetAddress```.

### Динамическая адресация

Функция автоматической адресации доступна как опция, в этом случае [Шлюз](Gateway) выступает в качестве сервера адресации, предоставляя узлам подсети и адреса. Значения которых потом сохраняются в EEPROM и используются каждый раз по необходимости.
Эта функция работает во всех media и может смешиваться с сетями в которых есть узлы со статическими адресами vNet.

Чтобы задействовать функцию динамической адресации используйте конфигурационную опцию ```#include "conf/DynamicAddressing.h"``` и ```#include "EEPROM.h"```, затем на узле  [Шлюзе](Gateway) используйте ```SetAddressingServer();``` и назначте IP адрес если нужно. На дочернем узле для получения адреса:

```C
SetDynamicAddressing();
GetAddress();
```

Обязательно запускать скрипт [очистки](https://github.com/souliss/souliss/tree/friariello/examples/zeroconf/erase_ZeroConf) прежде чем загружать свой, это позволит убедиться что EEPROM свободна от старых данных.

В результате Шлюз будет выглядиь следующим образом
```C
// Configure the framework
...

#include "conf/DynamicAddressing.h"         // Use dynamic addresses

// Include framework code and libraries
#include <SPI.h>
#include "Souliss.h"
#include "EEPROM.h"

void setup()
{   
    Initialize();

    ...

    // Set network parameters
    Souliss_GetIPAddress();                         
    SetAsGateway(myvNet_dhcp);                                                     

    ...
}

```

И дочерний узел будет выглядеть так

```C
#include "conf/DynamicAddressing.h"         // Use dynamic address

// Include framework code and libraries
#include <SPI.h>
#include <EEPROM.h>
#include "Souliss.h"

void setup()
{   
    Initialize();
    
    ...

    // This board request an address to the gateway at runtime, no need
    // to configure any parameter here.
    SetDynamicAddressing();
    GetAddress();   
    
    ...
} 
```

### Пример узлов с несколькими адресами

Пример далее относится к узлу с двумя интерфейсами и Ethernet и беспроводным RF,

```C
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};

// Set network IP parameters
Souliss_SetIPAddress(ip_address, subnet_mask, ip_gateway);
SetAsGateway(77);  // Use the last byte of the IP address if using a static IP address

Souliss_SetAddress(0x6501, 0xFF00, 0x0000);
```

Дочерний узел общающийся с узлом определенным выше нуждается только в беспроводном RF интерфейсе,

```C
Souliss_SetAddress(0x6502, 0xFF00, 0x6501);
```
## Поддержка Arduino Ethernet библиотеки для ATmega

Souliss не использует стандартную библиотеку Arduino Ethernet по некоторым причинам, но для совместимости оставлена возможность использовать методы из библиотеки Arduino Ethernet в Souliss скетчах. Это работает только с сетевым модулем Ethernet на основе Wiznet W5100/W5200/W5500, но не поддерживается для Ethernet или WiFi на основе uIP (Microchip ENC28J60 и MRF24WB0MA) и других IP устройствах которые не используют Wiznet контроллер.

Включение режима совместимости требует включить ```#include "conf/Webhook.h"``` as [configuration](Framework Configuration) parameter, once done is expected that all library based on Arduino Ethernet Library can work directly without or with minor modification. 

The only difference compared with a standard sketch that use Arduino Ethernet library is in the setup of the IP address, this continue to follow what described in the previous paragraphs of this wiki page.

Have care, the Arduino Ethernet library support software based DHCP and DNS for AVR, those require large amount of RAM and FLASH. 