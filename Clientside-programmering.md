# Clientside-programmering (Niv. Rutineret)

## Mine projekter
- [TEC-P2-databas-GUI-JavaScript-](https://github.com/Heidari40/TEC-P2-databas-GUI-JavaScript-)

---

### 10 Grundlæggende JavaScript
JavaScript er det sprog, der gør en webside levende. Det kører i brugerens browser.

De vigtigste ting er:
- **Variabler:** `let` (kan ændres) og `const` (kan ikke ændres). `var` er den gamle måde.
- **Datatyper:** tal (`number`), tekst (`string`), sand/falsk (`boolean`), `array` og `object`.
- **Kontrolstrukturer:** `if/else`, `for`, `while` og `forEach`.

```javascript
let alder = 20;
const navn = "Hamid";
let frugter = ["æble", "banan", "pære"];

if (alder >= 18) {
    console.log(navn + " er voksen");
}

for (let i = 0; i < frugter.length; i++) {
    console.log(frugter[i]);
}
```

*Fra mit projekt: (indsæt link eller kodestykke)*

---

### 11 Funktioner og parameteroverførsel
En **funktion** er et stykke kode med et navn, som man kan genbruge. Man kan sende værdier ind som **parametre** og få en værdi tilbage med `return`.

```javascript
// Almindelig funktion
function lægSammen(a, b) {
    return a + b;
}

// Arrow function (kort måde)
const gangMedTo = (tal) => tal * 2;

// Standardværdi for en parameter
function sigHej(navn = "gæst") {
    console.log("Hej " + navn);
}

console.log(lægSammen(2, 3)); // 5
console.log(gangMedTo(4));    // 8
sigHej();                     // Hej gæst
```

**Parameteroverførsel:**
- Simple værdier (tal, tekst, boolean) bliver **kopieret** ind i funktionen.
- Objekter og arrays bliver sendt som en **reference**. Ændrer funktionen i objektet, ændres det originale objekt også.

*Fra mit projekt: (indsæt link eller kodestykke)*

---

### 12 JavaScript-objekter
Et **objekt** samler data (egenskaber) og funktioner (metoder) ét sted.

```javascript
const bil = {
    mærke: "Toyota",
    år: 2020,
    start: function () {
        console.log(this.mærke + " starter");
    }
};

console.log(bil.mærke); // Toyota
bil.start();            // Toyota starter
```

Man kan også bruge `class`, ligesom i C#:

```javascript
class Person {
    constructor(navn) {
        this.navn = navn;
    }
    præsenter() {
        console.log("Jeg hedder " + this.navn);
    }
}

const p = new Person("Hamid");
p.præsenter();
```

**JSON** ligner et JavaScript-objekt og bruges til at sende data mellem browser og server.

*Fra mit projekt: (indsæt link eller kodestykke)*

---

### 13 Forskelle mellem JavaScript og et OOP-sprog (C#)

| | JavaScript | C# |
|---|---|---|
| Typer | Dynamisk (typen bestemmes mens programmet kører) | Statisk (typen skal skrives, fx `int`) |
| Hvor kører det? | I browseren (eller Node.js) | På .NET (computer eller server) |
| Klasser | Valgfrit – bygger på *prototyper* | Alt skal ligge i klasser |
| Access modifiers | Kun `#` til private felter | `public`, `private`, `protected`, `internal` |
| Overload af metoder | Nej | Ja |
| Fejl | Opdages tit først når koden kører | Mange fejl fanges af compileren |

```javascript
let x = 5;      // JavaScript: x er et tal
x = "hej";      // nu er x tekst – det er tilladt
```
```csharp
int x = 5;      // C#: x er et tal
x = "hej";      // FEJL – x skal være int
```

---

### 14 JavaScript på en webside
JavaScript arbejder med **DOM** (Document Object Model). DOM er HTML-siden set som objekter, som JavaScript kan læse og ændre.

```html
<p id="tekst">Antal klik: 0</p>
<button id="knap">Klik</button>

<script>
    let antal = 0;
    const knap = document.getElementById("knap");
    const tekst = document.getElementById("tekst");

    knap.addEventListener("click", () => {
        antal++;
        tekst.textContent = "Antal klik: " + antal;
    });
</script>
```

- `getElementById` / `querySelector` finder et element på siden.
- `addEventListener` reagerer på noget brugeren gør (klik, tast osv.).
- `textContent` ændrer teksten på siden.

*Fra mit projekt: (indsæt link eller skærmbillede)*

---

### 17 Best practice – sikkerhed og performance

#### Sikkerhed
- **Stol aldrig på input** fra brugeren. Valider på klienten, men **altid også på serveren**.
- Brug `textContent` i stedet for `innerHTML`, når du viser brugerens tekst.
- Brug ikke `eval()`, fordi den kører tekst som kode.
- Gem aldrig passwords eller hemmelige nøgler i JavaScript. Alle kan se koden i browseren.
- Brug **HTTPS**.

#### Performance
- Brug `defer` på script-tagget, så siden kan vises, før scriptet er hentet:
  ```html
  <script src="app.js" defer></script>
  ```
- Ændr DOM'en så lidt som muligt, fordi det er langsomt.
- Gem elementer i en variabel i stedet for at finde dem igen og igen.
- Brug `async/await` til at hente data, så siden ikke fryser.
- Gør filerne mindre (minify) før de bliver lagt online.

---

### 18 Sikkerhedsproblemer (fx cross-site scripting)
**Cross-site scripting (XSS)** er et angreb, hvor en hacker får sin egen JavaScript-kode til at køre på en anden persons side. Det sker, når brugerens input bliver vist direkte som HTML.

**Farligt:**
```javascript
kommentar.innerHTML = input.value;
```
Hvis hackeren skriver `<img src="x" onerror="alert('Hacket!')">`, bliver koden kørt.

**Sikkert:**
```javascript
kommentar.textContent = input.value;
```
Med `textContent` bliver input altid vist som almindelig tekst og aldrig kørt som kode.

Andre beskyttelser:
- **Content Security Policy (CSP):** en regel fra serveren om, hvilke scripts siden må køre.
- **Validering** af input på serveren.
- **CSRF** er et andet angreb, hvor en hacker får brugeren til at sende en forespørgsel uden at vide det. Det beskytter man mod med tokens.

---

### 19 Test af webapplikation
Test viser, at programmet virker, som det skal. Der er to måder:

#### Manuel test med testcases
| Nr. | Test | Forventet resultat | Resultat |
|---|---|---|---|
| 1 | Klik på "Gem" med tomt navn | Fejlbesked vises | ✅ |
| 2 | Skriv gyldigt navn og klik "Gem" | Data bliver gemt | ✅ |
| 3 | Skriv `<script>` i navnefeltet | Vises som tekst, køres ikke | ✅ |

#### Automatisk test
Man kan skrive kode, der tester koden, fx med **Jest**:

```javascript
test("lægSammen giver 5", () => {
    expect(lægSammen(2, 3)).toBe(5);
});
```

**Browserens DevTools** (F12) er også et vigtigt værktøj. I *Console* kan man se fejl, og i *Network* kan man se, hvilke data siden henter.

*Fra mit projekt: (indsæt dine egne testcases)*