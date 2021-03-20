la libreria necesita un puerto serial/uart para comunicarse con el modulo wisol (MODULO)
tambien ofrece un puerto para debuging (_DBG), si no se dispone de mas puertos, se puede declarar el objeto tiny con el mismo puerto serial para el MODULO y el _DBG y poner el _bg_mode a false.
ambos puertos puede ser, HardwareSerial, SoftwareSerial, o SerialUSB, en cualquier combinacion. para ofrecer la mayor flexibilidad la libreria usa un template, es decir nos permite configurar una combinacion diferente de puertos en cada sketch sin tener que modificar el codigo fuente de la libreria.

## class declaration ( TinySigfox.h )
template <**class M**,_class DBG_ > class Tiny

{

  public:

   Tiny (**M modulo**,_DBG *dbg_, uint8_t _rst_ws=12,bool _dbgMode=false );....


## object declaration
Tiny<**HardwareSerial**,_HardwareSerial_> wisol(**&Serial2**,_&Serial3_,PA1,false);