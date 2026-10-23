## [Objektorienteret programmering(OOP)]

## klasse og objekt
klassen er tegningen, og objektet er det konkrete"hus", der bygges ud fra tegningen(new).

## De 4 søjler
 1. **Indkapsling:**
Data gemmes med Private, og der gives adgang via properties og metoder.
Indkapsling betyder, at man skjuler data inde i en klasse med `private`,
og giver adgang til dem gennem `public` properties og metoder.
På den måde kan klassen selv bestemme reglerne for, hvordan data bliver ændret.
### Eksempel
``` csharp
public class Person
{
    string navn;          // er private, selvom der ikke står noget
    private int alder;    // det samme – men tydeligere
}
```
 2. **Arv:** En klasse arver fra en anden (`class Hund : Dyr`).
 3. **Polymorfi:** Den sammen metode opfører sig forskelligt i forskellige klasser(`virtual / override`).
### Eksempel:
- **virtual** står i forældreklassen. Det betyder: “Denne metode MÅ ændres af klasser, der arver fra mig.”
- **override** står i barneklassen. Det betyder: “Jeg ændrer metoden til min egen version.”
``` csharp
//`public` er et nøgleord: alle må bruge metoden
public class Dyr
{    //virtual: er et nøgleord: metoden må overskrives
    // // void: er et nøgleord og en returtype: metoden giver ingenting tilbage
    //Lavlyd: er metoden(navnet)
    public virtual void LavLyd()
    {
        Console.WriteLine("Dyret laver en lyd");
    }
}

public class Hund : Dyr
{
    public override void LavLyd()
    {
        Console.WriteLine("Vov vov!");
    }
}

public class Kat : Dyr
{
    public override void LavLyd()
    {
        Console.WriteLine("Miav!");
    }
}


```
 4. **Abstraktion:** Man skjuler detaljer, fx med `abstract` klasser og `interface`.
Abstraktion kan laves med både `interface` og `abstract class`.
Et interface er en ren kontrakt, der kun siger hvad en klasse skal kunne.
En abstrakt klasse kan både have krav (abstrakte metoder) og færdig kode, som alle barneklasser arver.
## Constructor
Den kørern, når objektet oprettes, og sætter startværdier. 