## class declaration ( TinySigfox.h )
template <**class M**,_class DBG_ > class Tiny

{

  public:

   Tiny (**M *modulo**,_DBG *dbg_, uint8_t _rst_ws=12,bool _dbgMode=false );....


## object declaration
Tiny<**HardwareSerial**,_HardwareSerial_> wisol(**&Serial2**,_&Serial3_,PA1,false);