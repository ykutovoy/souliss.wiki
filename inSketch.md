# Режим конфигурации inSketch #

Режим **inSketch** позволяет определить некоторые настраиваемые параметры напрямую в скетче, переопределяя те что описаны в конфигурационных файлах, этот метод используется для определения [конфигурационных](Framework Configuration) файлов. Опция допускающая изменение узла за узлом доступна в inSketch, метод дает свободу определять настройки в скетче не меняя файлы конфигурации при каждой компиляции узлов.

Параметры доступные в *inSketch* задаются следующим образом ```#ifndef parametername_INSKETCH``` как пример [ethCfg.h](https://github.com/souliss/souliss/blob/friariello/conf/eth/ethUsrCfg.h)

```C
#ifndef MAC_INSKETCH
uint8_t MAC_ADDRESS[] = {0x1A, 0xA6, 0x49, 0x6B, 0x00, 0x01};
#define AUTO_MAC         1
#define MAC_DEBUG        0
#endif	
```

Таким образом включая ```#define MAC_INSKETCH ``` в начале Вашего скетча запретит компилятору добавлять что либо определенное в [ethCfg.h](https://github.com/souliss/souliss/blob/friariello/conf/eth/ethUsrCfg.h) а вместо этого будет использовано Ваше определение.

Ваш скетч будет выглядеть следующим образом
```C
#define MAC_INSKETCH
uint8_t MAC_ADDRESS[] = {0x1A, 0xA6, 0x49, 0x6B, 0x00, 0xAA};
#define AUTO_MAC         0
#define MAC_DEBUG        0
```

## Добавление параметров в inSketch ##

Если вы добавляете больше параметров в inSketch Вам нужно внести изменения в соответствующие конфигурационные файлы  и использовать конструкцию ниже для исключения их во время компиляции

```C
#ifndef(parametername_INSKETCH)
...
#endif
```

Например, если Вы переместите параметр VNET_DEBUG в inSketch из файла vNetCfg.h, нужны следующие изменения:

```C
#ifndef VNET_DEBUG_INSKETCH
#  define VNET_DEBUG  0
#endif
```

И соответственно в скетче
```C
#define  VNET_DEBUG_INSKETCH
```

*#define* из файла [vNetCfg.h](https://github.com/souliss/souliss/blob/friariello/conf/frame/vNetCfg.h) автоматически исключится и Вы можете задать параметр

```C
#  define VNET_DEBUG  1
```

для включения дебага.