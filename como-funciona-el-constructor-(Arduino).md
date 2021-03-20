la librería necesita un puerto serial/uart para comunicarse con el modulo wisol (MODULO)

también ofrece un puerto para debuging (_DBG), si no se dispone de mas puertos, se puede declarar el objeto tiny con el mismo puerto serial para el MODULO y el _DBG y poner el _bg_mode a false.

ambos puertos puede ser, HardwareSerial, SoftwareSerial, o SerialUSB, en cualquier combinación.

para ofrecer la mayor flexibilidad la librería usa un class template, es decir nos permite configurar una combinación diferente de puertos en cada sketch sin tener que modificar el código fuente de la librería.

## class declaration ( TinySigfox.h )
el objeto tiny esta declarao de la siguiente manera:

`template <class M,class DBG > class Tiny`

`{`

`  public:`

`   Tiny (M *modulo,DBG *dbg, uint8_t _rst_ws=12,bool _dbgMode=false );....`


## object declaration
`Tiny<HardwareSerial,HardwareSerial> wisol(&Serial2,&Serial3,PA1,false);`