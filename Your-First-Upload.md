# Введение#

Если Вы никогда не работали с Ардуино, вот пошаговая инструкция с соответствующими скриншотами. Руководство показано на примере Windows, но для Linux использование Arduino IDE такоеже.

## Необходимый минимум ##

Для начала у Вас должен заработать пример [Blink](http://www.arduino.cc/en/Tutorial/Blink), если не работает перечитайте инструкцию [Приступая к работе](http://www.arduino.cc/en/Guide/HomePage) с Arduino.

## Начнем ##

На момент написания статьи версия Arduino IDE поддерживаемая в Souliss была 1.6.3, последний релиз Souliss был v7.0.3 и последним приложением  SoulissApp была версия 1.5.1, используйте самое последнее из доступного в [загрузках](Download).

В этой инструкции будет показано как загрузить [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino) скетч в Arduino Ethernet или любую поддерживаемую плату с модулем Wiznet W5100, если у вас модуль Microchip ENC28J60 используйте скетч [e01_HelloWorld_uIP](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld_uIP/e01_HelloWorld_uIP.ino)

### Получить последний релиз Souliss ###

Из вашей  IDE, используя [Менеджер библиотек](http://www.arduino.cc/en/guide/libraries) Вы можете скачать последний доступный публичный релиз

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/01_LibraryManager.png?raw=true)

Наберите *souliss* в строке поиска, и нажмите Install

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/02_DownloadSouliss.png?raw=true)

Вы можете все установить вручную, со страницы [загрузок](https://github.com/plinioseniore/souliss-plinio/wiki/Download) скачать zip и импортировать его в Arduino IDE.

### Для Arduino с модулем Ethernet на основе Wiznet W5100 (официальный Arduino Ethernet модуль)

Теперь Вы должны видеть библиотеку *souliss* в мену Примеры, выберите первый пример в подменю *ethernet*

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/03_Example01.png?raw=true)

В описании примера перечислено оборудование под которое сконфигурирован пример

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/04_Runthiscodeon.png?raw=true)

Пример [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino) получает  IP адрес по DHCP от вашего роутера, так что Вам не потребуется настраивать сет в скетче. Технически это не всегда  правда, но это самый легкий способ начать.

### Для Arduino с Ethernet модулем Microchip ENC28J60

Microchip ENC28J60 Ethernet контроллер не имеет встроенного  IP стека, так что Вам придется использовать uIP стек включенный в vNet. Из-за ограничений памяти используется статическая IP адресация описанная в скетче и отсутствует поддержка DHCP.

Просто измените в Вашем скетче строки приведенные ниже, чтобы получить правильный IP адрес Вашей сети 

```C
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
#define Gateway_address 77
#define myvNet_address  ip_address[3]       // The last byte of the IP address (77) is also the vNet address
#define myvNet_subnet   0xFF00
#define myvNet_supern   Gateway_address
```

Убедитесь что последний байт в *ip_address* соответствует *Gateway_address* затем скомпилируйте и загрузите скетч.

### Запустить SoulissApp и подключиться к своему устройству

Подключите свой смартфон к той же сети LAN/WLAN к которой подключено ваше Arduino устройство, теперь достаточно запустить SoulissApp чтобы увидеть IP адрес Ваших узлов.  

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/05_SoulissApp.png?raw=true)

SoulissApp проинструктирует Вас как настроить в первый раз приложение, само соберет со [Шлюза](Gateway) список [Типажей/Typicals](Typicals) (типажи/Typicals - это функциональность доступная на узлах) и без дальнейших конфигураций позволит управлять узлами через [SoulissApp](SoulissApp).

## Что дальше

Если, то что вы получили выглядит обещающим, то представьте себе что это всего лишь частичка потенциала системы Souliss. Вот некоторые шаги которые можно предпринять далее:

* Построить сеть из нескольких узлов
* Подключите в Вашу сеть узлы по беспроводной связи (Точка-Точка) или по (RS485)
* Постройте логику работающую на узлах распределенно, без центрального узла
* Воспользуйтесь openHAB в качестве сервера автоматизации и подключите Ваши узлы к Интернет