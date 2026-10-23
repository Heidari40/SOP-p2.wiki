# [Grundlæggende programmering]
## Variabler og datatyper:
* En variabler er en navgiven "klasse" i hukommelsen.
* Typen bestemmer, hvad der kan kan ligge i den (int, double, bool, string, char).

## Værdityper og referencetyper:
værdityper: (int, bool, struct) gemmer selve værdien. Når du kopierer, får du en ny kopi.
Referencetyper (class, string, arrays) gemmer en adresse til objektet. Når du kopierer, pager begge variabler på det samme objekt. 
### Eksample
* int a = 5; int b = a; b = 10;        // a er stadig 5.
* int[] x = {1,2}; int[] y = x; y[0] = 99; // x[0] er nu også 99

## Kontrolsetrukturer: 
if/else, switch, løkker (for, while, foreach).
## Arrays og lister
Et array har en fast størrelse (int[] tal = new int[5];). En List<T> kan vokse.
## Metoder
De genbruger kode og kan have parametre og en returværdi. 
## Debugging
Breakpoints, step over/into og watch-vinduet. Med dem kan du følger koden linje for linje og se værdierne i dine variabler.

