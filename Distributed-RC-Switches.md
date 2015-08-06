# Введение

В разных приложениях Вам может понадобиться простая, маленькая настенная кнопка/выключатель в Вашем доме, которая позже преобразуется в узел Souliss и так по всей сети.

## Построение RF выключателя

Используя дешевые RF приемо/передатчики и любой Arduino совместимый контроллер, Вы можете построить маленький девайс с несколькими обычными или емкостными кнопками.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/examples/remote_rcswitch1.jpg)

Это маленькое устройство отправляет события кнопок или сенсоров по радиоканалу на обычный узел Souliss. В узле Souliss мы можем настроить любую считанную кнопку и назначить ей слот. 

На схеме ниже показан “Souliss радио выключатель” (выводы (PIN) и их количество свободно настраиваются). Можно иснользовать ATmega8, более дешевай версия ATmega328, имеет только 8k для кода, но код передатчика очень прост. 

![](https://raw.githubusercontent.com/souliss/wiki-images/master/examples/remote_rcswitch2.jpg)

Программа должна просто отправить код который нужно будет декодировать на стороне приемника

```C
// Radio Frequency Pushbutton 
// Include Library
#include <VirtualWire.h>

//Connect RF emitter to PIN on TX_PIN:
#define TX_PIN 9

//Define Number of Buttons (1 - 9) connected to PIN 0 to 9 with a resistor to GND.
#define N_Buttons 2

void setup()
{
    // Setup VirtualWire
     delay(3000);

     vw_set_ptt_inverted(true); // Required for DR3100
     vw_setup(2000);            // Bits per sec
     vw_set_tx_pin(TX_PIN);
     
     for (int i = 0; i < N_Buttons; i++) {
       pinMode(i, INPUT);
     }
    
}

void loop()
{
    for (int i = 0; i < N_Buttons; i++) 
        if (digitalRead(i)) rfSend(i);
}

void rfSend(uint8_t button_to_send) {
    char msg[8];
    sprintf(msg, "B%i:1", button_to_send);
    vw_send((uint8_t *)msg, strlen(msg));
    vw_wait_tx(); // Wait until the whole message is gone
 
}
```

## Считывание Радио кнопки в узле Souliss

Нужен всего один вывод узла Souliss для подключения радио приемного модуля который будет получать радио коды от Souliss радио выключателя (один или более). Все очень легко настраивается, и требует всего несколько строк кода в стандартном Souliss скетче.

Помните, что как только вы получили команды в узле Souliss, Вы можете передать их любому узлу Вашей сети. 

![](https://raw.githubusercontent.com/souliss/wiki-images/master/examples/remote_rcswitch3.jpgg)

Код ниже обрабатывает данные от радио выключателей

```C
#include <VirtualWire.h>
#define RX_PIN 9
uint8_t buf[VW_MAX_MESSAGE_LEN];
uint8_t buflen = VW_MAX_MESSAGE_LEN;
boolean rfInState;
boolean RCInput[2];

void Setup() {

  ...

  // Setup VirtualWire
  vw_set_ptt_inverted(true); // Required for DR3100
  vw_setup(2000);            // Bits per sec
  vw_set_rx_pin(RX_PIN); 
  vw_rx_start();             // Start the receiver PLL running
}


void loop() {

  ...

 FAST_70ms() {
        //Get RF message, only needed one time to all buttons
	rfInState = vw_get_message(buf, &buflen);
        //Call to function  (Button_number, Command, memory_map, SLOT)
	Souliss_rfIn(0, Souliss_T1n_ToogleCmd, memory_map, SLOT);
 }

}
```

The _Souliss_rfIn_ decode the RF code transmitted from the switches

```C
uint8_t Souliss_rfIn(uint8_t remote_button, uint8_t value_state1, uint8_t *memory_map, uint8_t slot)
{
    if (rfInState) 
    {
        if (buf[0] == 'B' && buf[1] == remote_button + 48 && buf[2] == ':'  && buf[3] == '1' && !RCInput[remote_button])
        {
        // Write input value in memory map
        mInput(slot) = value_state1;
        time = millis(); // Record time
 
        RCInput[remote_button] = true;
    
        return 1;
        }
        
    }else{
      RCInput[remote_button] = false;
      return 0;
    }
}
```