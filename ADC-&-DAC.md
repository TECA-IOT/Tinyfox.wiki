# DAC
el modulo Tinyfox posee un DAC, Digital to Analog Converter, sigma delta ΣΔ

## Habilitar salida del DAC
solo el pin P0 y P4 pueden ser usados como salida del DAC.

se pueden activar ambos la mismo tiempo, la salida sera la misma en ambos pines.

para activar el P0 se usa el comando `AT:P0=T`

para activar el P4 se usa el comando `AT:P4=T`

para desactivar la salida del DAC `AT:P0=Z` o `AT:P4=Z`

## controlar el DAC
para cambiar el voltaje correspondiente en el pin de salida del DAC usar `AT:DAC=X`

los valores validos para el DAC van desde −32768 hasta 32767

el voltaje resultante sera (1/2 + X /2^17) x VDD

por ejemplo, si X es 0 y el voltaje de alimentación es 3.0v el voltaje resultante sera un medio del voltaje de alimentación, 1.5v

si X es 32767, el resultado sera 2.25v. si X es −32768, el resultado es 0.75v

la frecuencia de modulación es de 20Mhz. se recomienda usar un filtro de paso bajo, por ejemplo una resistencia de 10k y un capacitor de 1μF.


## apagar DAC
para apagar el DAC usar el comando `AT:DAC=OFF`

# ADC
el modulo Tinyfox posee un ADC,Analog to Digital  Converter, que puede leer los pine P0, P1, P2, P3
## Habilitar salida del DAC
para activar el Px se usa el comando `AT:Px=A`. x = 0,1,2,3.
## lectura ADC
para medir el voltaje aplicado a un pin se usa `AT:ADC Px`

la respuesta esta en escala de 0 a 1 voltios