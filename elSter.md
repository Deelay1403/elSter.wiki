# Wprowadzenie
System elSter z założenia ma sterować urządzeniami wykonawczymi tzw. [Slave'ami](#slave) za pomocą [Mastera](#master), co nie znaczy że [slave](#slave) nie mogą być autonomiczne, urządzenia te potrafią komunikować się z [modułami] na magistarli I&sup2;C. Każdy [moduł](#modu%C5%82y) może wykonywać inną funkcję od RTC przez czujnik temperatury po sterownik wysokiego napięcia. Moduł komunikacyjny jest sterowany za pomocą [komend](https://github.com/Deelay1403/elSter/wiki/Spis-komend)

# Hardware
## Master
Master czyli moduł komunikacyjny zawiera na sobię mikrokontroler ATmega168 z oprogramowaniem wgrywanym poprzez port szeregowy
## Slave
## Moduły
* Wysokiego napięcia
* Czujnika temperatury
* Przekaźnika
* RTC

# Software