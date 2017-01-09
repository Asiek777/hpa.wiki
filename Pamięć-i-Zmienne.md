W HPA istnieje jeden typ zmiennej **INTEGER**. Wszystkie dane przechowywane są w 4-bajtowych komórkach pamięci. Obliczenia natomiast prowadzone są na 16, również 4-bajtowcyh, rejestrach.  
Każda komórka pamięci zawiera jedną zmienną INTEGER. Bajty tych komórek numerowane są od 1024. Numerem (i adresem) każdej z nich jest numer rozpoczynającego te komórkę bajtu. Tak więc pierwsza zmienna będzie miała adres 1024, a następne 1028, 1032, 1036, 1040 itd.
  
## Dyrektywy rezerwacji pamięci
  
UWAGA! występujący tu znak ":" wykracza poza dokumentację HPA  
* `<etykieta> : DC INT(<liczba_całkowita>)` deklaracja zmiennej całkowitej o nazwie <etykieta> i wartości <liczba_całkowita>  
* `<etykieta> : DC <liczba_komórek>*INT(<liczby_całkowita>)` deklaracja tablicy zmiennych nazwie <etykieta i określonej wartości (aktualnie niezaimplementowana)  
* `<etykieta> : DS INT` deklaracja zmiennej o nazwie <etykieta> bez wartości początkowej  
* `<etykieta> : DS <liczba_komórek>*int` deklaracja tablicy zmiennych o nazwie <etykieta> bez wartości początkowej  
  
## Odwołania do pamięci
Odwołanie do komórki pamięci może mieć miejsce na dwa sposoby:  
1. użycie etykiety w przypadku pojedynczych zmiennych. Np:  
    *     `A 2,TAMTALICZBA` lub  
    *     `L 3,INNALICZBA`  
2. Odwołanie poprzez rejestr. Odwołujemy się do konkretnej komórki przez adres zapisany w rejestrze w formacie `n(<numer_rejestru>)`. Do zawartości rejestru dodawane jest n i dopiera ta liczba jest adresem wykorzystywanym przez program. Np:  
    *     `S 4,0(12)` rejestr 12 ma wartość 1048, więc "0(12)" odwołuje się do komórki o adresie 1048   
    *     `LA 5,8(10)` rejestr 10 ma wartość 1024, więc "8(10)" odwołuje się do komórki o adresie 1032  
  
## Operacje na pamięci
[Patrz: rozkazy przesłania](https://github.com/Asiek777/hpa/wiki/Rozkazy-Przes%C5%82ania)
