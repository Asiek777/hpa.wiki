W HPA istnieje tylko jeden typ zmiennej **INTEGER**, reprezentujący liczby całkowite. Wszystkie dane przechowywane są w 4-bajtowych komórkach pamięci. Obliczenia natomiast prowadzone są z wykorzystaniem 4-bajtowych rejestrów.

Każda komórka pamięci zawiera jedną zmienną **INTEGER**. Bajty tych komórek numerowane są domyślnie od **1024**. Numerem (i zarazem adresem) każdej z nich jest numer rozpoczynającego te komórkę bajtu. Tak więc pierwsza zmienna będzie miała adres **1024**, a następne **1028**, **1032**, **1036**, **1040** itd.
  
## Dyrektywy rezerwacji pamięci
  
> **UWAGA!** Występujący tu znak ":" wykracza poza oficjalną specyfikację HPA
* `<etykieta> : DC INT(<wartość>)`

  Deklaracja zmiennej o nazwie *\<etykieta\>* i wartości *\<wartość\>* 
* `<etykieta> : DC <liczba_komórek>*INT(<wartość>)`

  Deklaracja tablicy zmiennych o długości *\<liczba_komórek\>* nazwie *\<etykieta\>* i wypełnienie wszystkich komórek wartością *\<wartość\>*
* `<etykieta> : DS INT`

  Deklaracja zmiennej o nazwie *\<etykieta\>* bez nadawania wartości początkowej  
* `<etykieta> : DS <liczba_komórek>*INT`

  Deklaracja tablicy zmiennych o długości *\<liczba_komórek\>* i nazwie *\<etykieta\>* bez nadawania wartości początkowyej komórkom 
  
## Odwołania do pamięci
Odwołanie do komórki pamięci może zachodzić na dwa różne sposoby:

**1. Poprzez użycie etykiety** (w przypadku pojedynczych zmiennych), np:  
* `A 2,TAMTALICZBA` Dodanie wartości komórki o etykiecie `TAMTALICZBA` do rejerestru nr 2
* `L 3,INNALICZBA` Załadowanie wartości komórki o etykiecie `INNALICZBA` do rejestru nr 3

**2. Odwołanie poprzez rejestr** - Odwołujemy się do konkretnej komórki korzystając z adresu zapisanego w rejestrze co przyjmuje postać `<przesunięcie>(<numer_rejestru>)`. Do wartości rejestru *\<numer_rejestru\>* dodawane jest *\<przesunięcie\>* i dopiera ta liczba jest adresem wykorzystywanym przez program, np:

* `S 4,0(12)` Jeśli rejestr 12 ma wartość 1048, to `0(12)` odwołuje się do komórki o adresie 1048   
* `LA 5,8(10)` Jeśli rejestr 10 ma wartość 1024, to `8(10)` odwołuje się do komórki o adresie 1032  
  
## Operacje na pamięci
Patrz: [rozkazy przesłania](https://github.com/Asiek777/hpa/wiki/Rozkazy-Przes%C5%82ania)