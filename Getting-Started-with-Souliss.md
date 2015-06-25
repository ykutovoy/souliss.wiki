# Приступая к работе с Souliss #

Souliss - это коммуникационная инфраструктура разделенная на две основные части: 

* Непосредственно **платформа** : - это код выполняющийся на ваших узлах, распространяется как исходные коды требует компиляции и загрузки в Ваши узлы. Узлы это интерактивные устройства, построенных на поддерживаемых в Arduino электронных устройствах.
* **Пользовательский интерфейс** : Это способ взаимодействия Вас и Ваших узлов, [SoulissApp](SoulissApp) отправная точка которая позволит Вам управлять Вашими узлами с любого Android устройства. Есть и другие интерфейсы, но на данном этапе начнем с простого.

Следующий чеклист поможет Вам начать работу с Souliss, ели Вы пользовались Arduino, Вам потребуется меньше часа.

## Чеклист Приступая к работе :

* Убедиться что Ваш узел поддерживается
* Установить последнюю поддерживаемую Arduino IDE
* Скачать последнюю версию кода  *платформы* Souliss для Arduino
* Скачать последнюю версию приложения под андроид [SoulissApp](SoulissApp)
* Проверить работоспособность примера Blink
* Настроить платформу Souliss
* Скомпилировать и загрузить Souliss, наслаждаться результатом

## Шаг 1 : Убедиться что Ваш узел поддерживается

*Платформа* Souliss разработана, чтобы работать на разных устройствах и коммуникационных интерфейсах, так что Вам нужно определить входит ли Ваш в [Список поддерживаемого оборудования](Supported Hardware Platform). Если Ваше устройство есть в списке, то можно продолжать.

Есть два варианта, раздобыть устройство со всеми необходимыми компонентами (например, ProDINO от KMP Electronics) либо собрать свое с одним или более коммуникационными интерфейсами в соответствии с Вашими нуждами.

## Шаг 2 : Установить последнюю поддерживаемую Arduino IDE

[Arduino IDE](http://www.arduino.cc/downloads) - это инструмент для написания, компилирования и загрузки в Ваше устройство *платформы* Souliss. Необходимо скачать [Arduino IDE 1.6.4 for Windows ZIP file for non admin install](http://arduino.cc/download_handler.php?f=/arduino-1.6.4-windows.zip) так как Souliss был проверен на данной версии.

Arduino IDE поставляется с поддержкой некоторых микроконтроллеров семейства ATmega и других основанных на официальных продуктах Arduino, однако некоторые устройства могут потребовать от Вас установку дополнительных ядер для поддержки специфических микроконтроллеров (например, Moteino и ESP8266).

Пожалуйста обратитесь к разделу [поддерживаемые микроконтроллеры](Supported Hardware) для получения дополнительной информации о необходимых ядрах для микроконтроллеров используемых в Souliss.

## Шаг 3 : Проверить работоспособность примера Blink ##

Если Вы впервые пользуетесь Arduino, самое лучшее будет начать с простого примера, чтобы убедиться что Ваша IDE готова к работе. Из меню File -> Examples -> Basics загрузите в плату скетч Blink.

From the Arduino website (http://www.arduino.cc/) you can get the starting guide for the Blink example. Once you will compile and run Blink properly, you can move to next step.

## Step 4 : Get the latest Souliss framework code

The *framework* source code is available from the [Library Manager](http://www.arduino.cc/en/guide/libraries), follow the guide on the Arduino website, just search **souliss** in the Library Manager and install the latest available release.

You can also install manually the library, from the [download](Downloads) page use the *zip* file and import into the Arduino IDE, this allow you to use latest commit that hasn't yet been released on the Library Manager.

Once installed you have can see under **File -> Example-> Souliss** a list of examples, each one has a small description on the top. Have care, the examples include yet the configuration of a specific board and transceiver type. You can easily use the same example over different board or transceiver, changing the configuration files.

## Step 5 : Get the latest Souliss Android application ##

The SoulissApp interface is the entry point of your Souliss network, you can download the binaries from [Google Play Store](https://play.google.com/store/apps/details?id=it.angelic.soulissclient) and install directly on your device.

If your device hasn't the Play Store, you can [download](Downloads) the binaries for manual installation (need the Enable Unknown Sources enabled).

## Step 6: Configure Souliss features ##

Just because Souliss runs on multiple architectures and transceiver, it requires a [configuration](Configuration). In the configuration you specify the board, transceiver and functionality that want on your node.

If you are starting with a simple Arduino Ethernet (or compatible) you just have to specify an IP address and define your Souliss [Gateway](Gateway) node.

## Step 7 : Compile and load Souliss, then have fun ##

You are now ready, compile and load your code and you will be ready to play with Souliss and SoulissApp.

If you feel that some more explanation is required, have a look at [Your First Upload](Your First Upload) to have a step-by-step description for a simple case with one Ethernet board.

You can ask for support using the [community](Community) mailing list.