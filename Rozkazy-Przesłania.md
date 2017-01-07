**Rozkazy Przesłania** służą do przenoszenia danych pomiędzy rejestrami, lub rejestrami i pamięcią.  
Są to:  
  
* `L <numer_rejestru>,<adres_komórki_pamięci>` wczytuje wartość komórki pamięci do rejestru  
* `LR <numer_rejestru>,<numer_rejestru>` kopiuje wartość drugiego rejestru do pierwszego  
* `ST <numer_rejestru>,<adres_komórki_pamięci>` zapisuje wartość rejestru w komórce pamięci, jest to jedyne polecenie w języku przenoszące jakiekolwiek dane do drugiego argumentu  
* `LA <numer_rejestru>,<adres_komórki_pamięci>` zapisuje adres komórki pamięci w rejestrze  