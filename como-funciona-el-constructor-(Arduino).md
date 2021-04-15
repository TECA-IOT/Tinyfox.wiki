<img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/uno_tinyfox_bb.png" width="400">

<img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/Leonardo_tinyfox_bb.png" width="400">


la librería necesita un puerto serial/uart para comunicarse con el modulo wisol (MODULO)

también ofrece un puerto para debugging (_DBG), si no se dispone de mas puertos, se puede declarar el objeto tiny con el mismo puerto serial para el MODULO y el _DBG y poner el _bg_mode a false.

ambos puertos puede ser, HardwareSerial, SoftwareSerial, o SerialUSB, en cualquier combinación.

para ofrecer la mayor flexibilidad la librería usa un class template, es decir nos permite configurar una combinación diferente de puertos en cada sketch sin tener que modificar el código fuente de la librería.

## class declaration ( TinySigfox.h )
el objeto tiny esta declarado de la siguiente manera:
```javascript
template <class M,class DBG > class Tiny
{
  public:
   Tiny (M *modulo,DBG *dbg, uint8_t _rst_ws=12,bool _dbgMode=false );....
```

donde M es el puerto que se usara para el MODULO wisol y DBG es el puerto para imprimir información de debugging

## object declaration
`Tiny<HardwareSerial,HardwareSerial> wisol(&Serial2,&Serial3,PA1,false);`

el en sketch especificamos el la clase que tendrán M y DBG, en este caso ambos sera hardware serial

# ejemplos

### Leonardo | USB nativo + HardwareSerial
un buen ejemplo es el Arduino leonardo ya que posee un Serial por USB, un HardwareSerial y por ultimo nos permite declarar SoftwareSerial en ciertos pines digitales.
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/leonardo_tinyfox_bb.png" width="400">
* `Tiny<HardwareSerial,Serial_> wisol(&Serial1,&Serial,12,false);`
* en este ejemplo usamos el puerto serial por hardware, pines 0 y 1, para la comunicación con el MODULO. `Serial1` es el único `HardwareSerial` del leonardo
* el debug se hara por medio del la conexión USB, que en el leonardo es el `Serial` que pertenece a la clase `Serial_`

### Leonardo | USB nativo + SoftwareSerial
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/leonardo_software_tinyfox_bb.png" width="400">
* `SoftwareSerial mySerial(10, 9);` `Tiny<SoftwareSerial,Serial_> wisol(&mySerial,&Serial,3,true);`
* en este caso el modulo sera controlado por medio de un `SoftwareSerial` en los pines 10 y 14. se le declara como `mySerial`
* el debug se hara por medio del la conexion USB, que en el leonardo es el `Serial` que pertenece a la clase `Serial_`

### Leonardo | HardwareSerial + SoftwareSerial
* en caso que estemos trabajando con deepsleep no es recomendable hacer debugging por medio del usb, sino por un pin digital.
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/leonardo_noUSB_tinyfox_bb.png" width="400">
* `SoftwareSerial mySerial(10, 9);` `Tiny<SoftwareSerial,HardwareSerial> wisol(&mySerial,&Serial1,3,true);`


## microcontrolaores basados en ARM poseen múltiples HardwareSerial

### STM32 Bluepill | HardwareSerial + HardwareSerial
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/bluepill_tinyfox_bb.png" width="400">
* `Tiny<HardwareSerial,HardwareSerial> wisol(&Serial2,&Serial3,PA1,false);`  bluepill
* en el bluepill ( stm32f103c8 ) podemos usar 2 hardwareSerial al mismo tiempo

### ESP32 | HardwareSerial + HardwareSerial
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/esp32_tinyfox_bb.png" width="400">
* `Tiny<HardwareSerial,HardwareSerial> wisol(&Serial2,&Serial,4);`  esp32
* el esp32 permite configurar el hardwareSerial en cualquier pin.
* para cambiar la configuración de pines del Serial2 hay que re-escribir la configuración con `wisol.Modulo->begin(baud_ws,SERIAL_8N1,18,19, false, 20000UL);//usando pin Rx=18 y pin Tx=19` inmediatamente después de llamar a `wisol.begin(9600);`

### ESP8266 | HardwareSerial + SoftwareSerial
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/esp8266_tinyfox_bb.png" width="400">
* `SoftwareSerial mySerial(D5,D6); // RX, TX//esp8266` `Tiny<SoftwareSerial,HardwareSerial> wisol(&mySerial,&Serial,D7,false);//esp8266`
* el esp8266 posee dos hardware serial, en la mayoria de tarjetas, uno esta conectado a la pc por medio del adaptador USB y el segundo esta conectado a una memoria flash interna del modulo
* el esp826632 puede usar softwareserial en cualquier pin.

### Arduino Due  | USB nativo + HardwareSerial
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/due_nat_hardware_tinyfox_bb.png" width="400">
* `Tiny<HardwareSerial,Serial_> wisol(&Serial2,&SerialUSB,3,true);` DUE
* usando uno de los hardwareSerial para el MODULO y el `SerialUSB` para debug. 
* el arduino DUE posee un serial por USB (Native Port)

### Arduino Due  | HardwareSerial (programming port) + HardwareSerial
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/due_prog_hardware_tinyfox_bb.png" width="400">
* `Tiny<HardwareSerial,HardwareSerial> wisol(&Serial2,&Serial,3,true);` DUE
* usando uno de los hardwareSerial para el MODULO y el `Serial` para debug. 
* en el Arduino DUE el primer HardwareSerial tiene un adaptador usb (Programming Port)

### advance debugging | USB nativo + HardwareSerial (programming port)
* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/due_debug_tinyfox_bb.png" width="400">
* una técnica para verificar como de comporta tu código al recibir un downlink es simular el MODULO con una segunda terminal serial e inyectar las respuestas del downlink manualmente. para esto se puede usar un FTDI, o en el caso el Arduino DUE, dos cables USB: `Tiny<HardwareSerial,Serial_> wisol(&Serial,&SerialUSB,3,true);`

* <img src="https://github.com/TECA-IOT/Tinyfox/blob/main/images/leonardo_debug_tinyfox_bb.png" width="400">


# si haz probado la librería con éxito en otro hardware por favor deja una nota en las ISSUES del proyecto para agregarlo a la lisa de tarjetas compatibles.
igualmente si tienes problemas para compilar esta libreria en otro hardware dejanos una nota