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
  
## Etykieta
  
Każda instrukcja w języku HPA może zostać poprzedzona etykietą. Etykieta ta będzie potem argumentem dla rozkazu wskazującym mu miejsce docelowe skoku w programie.  
Etykieta zapisywana jest w ten sposób (UWAGA! występujący tu znak ":" wykracza poza dokumentację HPA)  
`<etykieta> : <instrukcja>`  
Np.  
`DODAJ : AR 2,4`  
`SKOCZTU : LA 5,K`  
  
## Przykłady
  
`J SKOCZTU` bezwarunkowy skok do etykiety SKOCZTU  
`JP GDYDODATNIE` skok do etykiety GDYDODATNIE, jeśli rejestr stanu programu ma wartość P  

