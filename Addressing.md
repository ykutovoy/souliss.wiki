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

As feature the automatic addressing is available, in this case the [Gateway](Gateway) node acts as addressing server, providing a subnet and an address to nodes. Values are then stored in the EEPROM and reused each time.
This features works for all media and can be mixed in network that has also nodes with static vNet address assigned.

To enable the dynamic addressing use ```#include "conf/DynamicAddressing.h"``` configuration option and ```#include "EEPROM.h"```, then on the [Gateway](Gateway) node use ```SetAddressingServer();``` and assign an IP address if required. On the peer node that need to get an address:

```C
SetDynamicAddressing();
GetAddress();
```

Is mandatory to run the [erase](https://github.com/souliss/souliss/tree/friariello/examples/zeroconf/erase_ZeroConf) sketch before load your one, this ensure that the EEPROM is free from old data.

As result the Gateway will looks like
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

On the Peer will looks like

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

### An example of nodes with multiple address

The example below is referred to a node with both an Ethernet and a wireless RF interface,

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

A peer node that refer to the node defined before just need to have the wireless RF interface configured,

```C
Souliss_SetAddress(0x6502, 0xFF00, 0x6501);
```
## Arduino Ethernet Library compatibility mode for ATmega

Souliss doesn't use the standard Arduino Ethernet Library for several reasons, but for compatibility is offered the opportunity to run the methods from the Arduino Ethernet Library also in the Souliss based sketchs. This works only for the Ethernet controller Wiznet W5100/W5200/W5500, but isn't supported for Ethernet or WiFi transceiver based on uIP (Microchip ENC28J60 and MRF24WB0MA) and other IP devices that doesn't use Wiznet devices.

Start the compatibility mode require to include ```#include "conf/Webhook.h"``` as [configuration](Framework Configuration) parameter, once done is expected that all library based on Arduino Ethernet Library can work directly without or with minor modification. 

The only difference compared with a standard sketch that use Arduino Ethernet library is in the setup of the IP address, this continue to follow what described in the previous paragraphs of this wiki page.

Have care, the Arduino Ethernet library support software based DHCP and DNS for AVR, those require large amount of RAM and FLASH. 