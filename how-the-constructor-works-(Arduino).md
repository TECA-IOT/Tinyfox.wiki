## class declaration ( TinySigfox.h )
template <class M,class DBG > class Tiny

{

  public:

   Tiny (M *modulo,DBG *dbg, uint8_t _rst_ws=12,bool _dbgMode=false );....


## object declaration
Tiny<HardwareSerial,HardwareSerial> wisol(&Serial2,&Serial3,PA1,false);