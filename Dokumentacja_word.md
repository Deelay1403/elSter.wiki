
*  *1.  Wstęp*

* 1.1*  Autorzy: 
  - Patryk Szczodrowski
  - Oskar Jaskólski
Data opracowania: 20.10.2016

 *1.2*  Program jest przeznaczony do działania z systemem Elwire. Jego 	głównym zadaniem jest bezprzewodowa komunikacja przy pomocy 	nadajnika z odbiornikami.

*1.3*  Spis Treści

*  *2.  Opis programu:*

*2.1  Notacja stosowana w dokumentacji oraz w programie:*
	
	Dokument będzie podzielony na pięć rozdziałów. Z każdego będzie można wyciągnąć informacje na temat danego członu programu. Pierwszy człon będzie zawierał wstęp ze spisem treści oraz ogólnym działaniem programu. Drugi człon wyjaśni budowę dokumentacji. Człon trzeci będzie opisywał program pod względem działania oraz środowiska. Dodatkowo będą tam wyjaśnione dokładne zasady posługiwania się oprogramowaniem. Czwarty człon będzie skupiał się na możliwych błędach i ewentualnych rozwiązaniach. Piąty człon będzie podsumowaniem zawierającym informacje m.in. o litelaturze.

*2.2  Dokładny przegląd zastosowania programu*
	
	Program współpracuje z urządzeniami wyposażonymi w mikroprocesor Atmega przy pomocy interfejsu USB lub portu szeregowego. Podłączenie nadajnika powinno odbywać się przy pomocy wcześniej wymienionych metod, a podłączenie kolejnych urządzeń do systemu(Odbiorników) jest automatyczne i nie wymagające ingerencji użytkownika. System jest idealną alternatywą dla drogich systemów oświetleń bezprzewodowych stosowanych w inteligentnych domach, gdyż jest to sposób tani i energooszczędny.

* *3.  Program*
 *3.1  Środowisko programu*
Program działa w środowisku Python wykorzystując dodatkowe pakiety takie jak:
- PyGTK 2
- PySerial 3.2.1
- Tkinter

*3.2  Dane wejściowe*
	
	Komunikacja z programem odbywa się przy pomocy okien graficznych. Są one dostosowane w taki sposób aby użytkownik nie był w stanie nieświadomie wprowadzić błędne dane, program nie zezwoli na to.

*3.2.1  Konfiguracja*
	Pierwszym oknem widocznym po uruchomieniu jest konfiguracja. Dzieli się ona na 3 części:
		- Wybranie nadajnika
		- Ustawienie ilości urządzeń oraz modułów
		- Zaakceptowanie lub anulowanie operacji
	
[[https://goo.gl/photos/nbwRHZVitTSGL37Y7]]

	Jeżeli naciśniemy przycisk „Auto set” program automatycznie wykona próbe wykrycia ilości urządzeń i modułów
	


 *3.2.2  Okno główne aplikacji – Do poprawy*

		Okno główne aplikacji zawiera kontenery przycisków generowane automatycznie na podstawie danych jakie podaliśmy. Przykładowo jeżeli ustawimy ilość urządzeń na 5, a modułów na 2 to wyświetli nam się program z pięcioma kontenerami, zawierającymi 2 przyciski sterowania modułami. Sam ekran zawiera sekcje 4 sekcje mające osobne zadania:

- Sekcja wygaszania – Przyciski „Blackout”
- Sekcja sterowania modułami – Zapala dane moduły na danym adresie
- Sekcja zdalnej zmiany adresu – Uruchamia okno do zmiany adresu w danym odbiorniku. Wymagane jest aby podczas zmiany adresu, adres aktualny urządzenia był podany w sekcji wyboru adresu. Inaczej nie wykona poprawnie komendy.
- Sekcja wyboru adresu – Zmiana obsługiwanego adresu całego modułu

[[https://goo.gl/photos/av9mFYtGEgmpyNM19]]


