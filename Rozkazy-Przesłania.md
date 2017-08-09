**Rozkazy Przesłania** służą do przenoszenia danych pomiędzy rejestrami, lub rejestrami i pamięcią.  
Są to:  
  
* `L <numer_rejestru>,<adres_komórki_pamięci>` wczytuje wartość komórki pamięci do rejestru  
* `LR <numer_rejestru>,<numer_rejestru>` kopiuje wartość drugiego rejestru do pierwszego  
* `ST <numer_rejestru>,<adres_komórki_pamięci>` zapisuje wartość rejestru w komórce pamięci, jest to jedyne polecenie w języku przenoszące jakiekolwiek dane do drugiego argumentu  
* `LA <numer_rejestru>,<adres_komórki_pamięci>` zapisuje adres komórki pamięci w rejestrze  
  
## Przykłady
`L 2,DWA` wczytuje komórkę pamięci DWA do rejestru 2

`LR 5,9` wczytuje wartość rejestru 9 do rejestru 5

`ST 6,0(12)` zapisuje wartość rejestru 6 w komórce pamięci o adresie 0(12)

`LA 3,N` zapisuje adres komórki N w rejestrze 3