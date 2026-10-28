

## klasse og objekt
klassen er tegningen, og objektet er det konkrete"hus", der bygges ud fra tegningen(new).

##Mine Projkter
- https://github.com/Heidari40/OOP-P2

## De 4 søjler
 ### 1. **Indkapsling**:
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
 ### 2. **Arv**: En klasse arver fra en anden (`class Hund : Dyr`).
 ### 3. **Polymorfi:** Den sammen metode opfører sig forskelligt i forskellige klasser(`virtual / override`).
### Eksempel:
- **virtual** står i forældreklassen. Det betyder: “Denne metode MÅ ændres af klasser, der arver fra mig.”
- **override** står i barneklassen. Det betyder: “Jeg ændrer metoden til min egen version.”
``` csharp
//`public` er et nøgleord: alle må bruge metoden
public class Dyr
{    //virtual: er et nøgleord: metoden må overskrives
     // void: er et nøgleord og en returtype: metoden giver ingenting tilbage.
     //Vi bruger void, når metoden skal gøre noget, men ikke give et svar tilbage.
     // LavLyd: er metodens navn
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
### 4. **Abstraktion:**
```Abstraktion betyder at skjule detaljerne og kun vise det vigtige.
Det er ligesom en bil: man bruger rattet og speederen uden at vide, hvordan motoren virker.

I C# bruger man `abstract`. En abstrakt klasse er en skabelon, som man ikke kan lave objekter af.
En abstrakt metode har ingen kode, og klasser der arver, skal selv skrive koden med `override`.

```

**Abstraktion**Man skjuler detaljer, fx med `abstract` klasser og `interface`.

Abstraktion kan laves med både `interface` og `abstract class`.

**Et interface** er en ren kontrakt, der kun siger hvad en klasse skal kunne.

**En abstrakt klasse** kan både have krav (abstrakte metoder) og færdig kode, som alle barneklasser arver.
```csharp
public abstract class Dyr
{
    public abstract void LavLyd();
}

public class Hund : Dyr
{
    public override void LavLyd()
    {
        Console.WriteLine("Vov vov!");
    }
}
```
- **Interface = ren kontrakt**

Et interface siger kun hvad en klasse skal kunne, ikke hvordan:
```csharp
public interface IKanLaveLyd
{
    void LavLyd();   // kun løftet – ingen kode
}

public class Hund : IKanLaveLyd
{
    public void LavLyd()
    {
        Console.WriteLine("Vov vov!");
    }
}
```
- **Abstract class = kontrakt + fælles kode**

En abstrakt klasse kan både have krav (abstrakte metoder) og færdig kode, som alle barneklasser får gratis:
```csharp
public abstract class Dyr
{
    public string Navn;                 // felt – data

    public void Spis()                  // færdig kode – alle dyr spiser ens
    {
        Console.WriteLine(Navn + " spiser");
    }

    public abstract void LavLyd();      // krav – skal laves i barneklassen
}
```

## Constructor
En constructor er en særlig metode, der kører automatisk, når du laver et nyt objekt med new. Den bruges til at give objektet sine startværdier.

```
### *Eksempel fra hverdagen
Når du køber en ny telefon, bliver den sat op første gang: du vælger sprog, navn og kode. Det sker kun én gang, lige når telefonen “bliver født”.

Det er det, en constructor gør for et objekt.
```
### Eksempel i C#
```csharp
public class Hund
{
    private string navn;
    private int alder;

    // Constructor – samme navn som klassen, ingen returtype
    public Hund(string navn, int alder)
    {
       //this.navn er feltet i objektet (det private felt).
        this.navn = navn;
        this.alder = alder;
    }

    public void Præsenter()
    {
        Console.WriteLine("Jeg hedder " + navn + " og er " + alder + " år");
    }
}
```
