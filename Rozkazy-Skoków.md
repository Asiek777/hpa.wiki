**Rozkazy Skoków** są to rozkazy służące przenoszenia się pomiędzy rozkazami w programie. Są to jedyne zaimplementowane w HPA instrukcje warunkowe. Pozwalają one na tworzenie bardziej zawiłych instrukcji takich jak np. pętle.

## Rejestr stanu programu

W rejestrze stanu programu przechowywane są dwa bity zawierające informacje o ostatniej wykonanej operacji. Informacja ta stanowi argument wszystkich instrukcji warunkowych w obrębie języka.
* "P", jeśli wynik był dodatni
* "Z", jeśli wynik był równy zero
* "N", jeśli wynik był ujemny
* "~", jeśli wystąpił błąd

## Instrukcje skoków
  
* `J <etykieta>` skok bezwarunkowy do etykiety  
* `JP <etykieta>` skok do etykiety, gdy rejestr stanu programu pokazuje P  
* `JZ <etykieta>` skok do etykiety, gdy rejestr stanu programu pokazuje Z  
* `JN <etykieta>` skok do etykiety, gdy rejestr stanu programu pokazuje N  
