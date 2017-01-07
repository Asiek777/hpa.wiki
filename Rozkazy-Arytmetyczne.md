**Rozkazy Arytmetyczne** w HPA służą do wykonywania podstawowych operacji arytmetycznych.  
Dzielą się na dwa typy:  

## Rejestr-Pamięć 
Argumentami działania są kolejno rejestr i komórka pamięci, a wynik zapisywany jest w rejestrze
  
* `A <numer_rejestru>,<adres_komórki_pamięci>`   dodawania  
* `S <numer_rejestru>,<adres_komórki_pamięci>`   odejmowanie  
* `M <numer_rejestru>,<adres_komórki_pamięci>`   mnożenie  
* `D <numer_rejestru>,<adres_komórki_pamięci>`   dzielenie (całkowite zaokrąglane w dół)  
* `C <numer_rejestru>,<adres_komórki_pamięci>`   porównanie (działa jak odejmowanie bez zapisywania wyniku)
  
## Rejestr-Rejestr
Działają analogicznie do poleceń rejestr pamięć, ale zamiast komórki pamięci wykorzystywany jest jeden z rejestrów  
  
* `AR <numer_rejestru>,<numer_rejestru>`   dodawania  
* `SR <numer_rejestru>,<numer_rejestru>`   odejmowanie  
* `MR <numer_rejestru>,<numer_rejestru>`   mnożenie  
* `DR <numer_rejestru>,<numer_rejestru>`   dzielenie (całkowite zaokrąglane w dół)  
* `CR <numer_rejestru>,<numer_rejestru>`   porównanie (działa jak odejmowanie bez zapisywania wyniku)  
  
## Przykłady
* `A 4,N`   dodaje do rejestru 4 wartość komórki N  
* `MR 1,2`   mnoży wartość rejestru 1 razy wartość rejestru 2  
* `DR 10,14`   dzieli wartość rejestru 10 przez wartość rejestru 14  
* `S 5,12(14)`   odejmuje od wartości rejestru 5 wartość komórki wskazanej przez 12(14)  
* `C 3,LICZBA`   zapisuje znak odejmowania wartości komórki N od wartości rejestru 3 w _rejestrze stanu programu_  