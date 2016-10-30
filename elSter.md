# Wprowadzenie
System elSter z założenia ma sterować urządzeniami wykonawczymi tzw. [Slave'ami](#slave) za pomocą [Mastera](#master), co nie znaczy że [slave](#slave) nie mogą być autonomiczne wręcz przeciwnie, to one decydują o tym jak te dane przetworzyć i kogo powiadomić. Urządzenia te potrafią komunikować się z [modułami](#modu%C5%82y) na magistarli I&sup2;C po wcześniejszym wprowadzeniu danych o tych modułach i skonfigurowaniu ich - to wszystko zostaje wykonywane w dedykowanej [aplikacji](#software). Każdy [moduł](#modu%C5%82y) może wykonywać inną funkcję od RTC przez czujnik temperatury po sterownik wysokiego napięcia - oczywiście moduły można łączyć. [Moduł komunikacyjny](#master) jest sterowany za pomocą [komend](https://github.com/Deelay1403/elSter/wiki/Spis-komend).

# Hardware
* <h3>Master</h3>
Master czyli moduł komunikacyjny zawiera w sobie mikrokontroler ATmega168 i transmiter NRF24L01+, jego głównym zadaniem jest obsługa slave'ów, przeprogramowywanie ich i komunikacja z [aplikacją](#software) poprzez port szeregowy lub bezpośrednie podłączenie modułu pod router przy pomocy przewodu ethernetowego.
* <h3>Slave</h3>
Slave jest sercem całego systemu, są to urządzenia podobne do mastera, lecz różnią się tym iż pracują one "w terenie" i mają wyprowadzoną magistralę do obsługi innych modułów. Komunikują się między sobą bezprzewodowo na częstotliwości 2.4GHz.

## Moduły
* Wysokiego napięcia
* Czujnika temperatury
<img src="https://ae01.alicdn.com/kf/HTB1gjaGIFXXXXboaXXXq6xXFXXXP/Free-Shipping-1pcs-font-b-DS18B20-b-font-Stainless-steel-package-1-meters-font-b-waterproof.jpg" alt="Tekst alternatywny" width="240" height="200" />
* Przekaźnika
* RTC

# Software
Aplikacja pozwala na:
<h4>1. </h4>Zdalną zmianę adresów slave'ów.
2. Przygotowywanie oprogramowania pod konkretny zestaw modułów, po czym zaprogramowanie każdego slave'a.
3. Sprawdzenie poziomu naładowania baterii w slave'ach.
4. Zarządzanie stanami wyjść modułu wyskoiego napięcia (WN) przy pomocy zaawansowanej konsoli.
5. Tworzenie tzw. scen, czyli konkretnych sekwencji zmiany stanów pinów na module WN, które mogą okazać się przydatne np. w teatrze
