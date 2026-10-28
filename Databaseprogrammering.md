# Avancerede SQL-kommandoer (parametre, kontrolstrukturer, rettigheder)
 SQL kan mere end bare SELECT og INSERT. Man kan bruge variabler, if/else, løkker og styre hvem der må hvad.

```sql
-- Variabel og if/else
DECLARE @Antal INT;
SELECT @Antal = COUNT(*) FROM Elev;

IF @Antal > 10
    PRINT 'Mange elever';
ELSE
    PRINT 'Få elever';
```
Rettighedsstyring handler om at bestemme, hvad en bruger må gøre i databasen:
```sql
GRANT SELECT ON Elev TO LæreBruger;    -- må læse
DENY DELETE ON Elev TO LæreBruger;     -- må ikke slette
REVOKE SELECT ON Elev FROM LæreBruger; -- fjern rettigheden igen
```
## Konsistens, referenceintegritet, relationer og constraints

* Konsistens: Dataene i databasen er altid korrekte og passer sammen.
* Referenceintegritet: En foreign key må kun pege på noget, der findes. Man kan fx ikke give en elev en klasse med Id 99, hvis klasse 99 ikke eksisterer.
* Constraints: Regler på kolonnerne, som databasen selv tjekker.

| Constraint | Betyder |
|---|---|
| `PRIMARY KEY` | Unik og må ikke være tom |
| `FOREIGN KEY` | Skal pege på en eksisterende række |
| `NOT NULL` | Må ikke være tom |
| `UNIQUE` | Ingen dubletter |
| `CHECK` | Værdien skal opfylde en regel |
| `DEFAULT` | Standardværdi, hvis man ikke skriver noget |

```sql
CREATE TABLE Elev (
    Id INT PRIMARY KEY,
    Navn NVARCHAR(50) NOT NULL,
    Email NVARCHAR(100) UNIQUE,
    Alder INT CHECK (Alder >= 15),
    KlasseId INT FOREIGN KEY REFERENCES Klasse(Id)
);
```
## Stored Procedures

En Stored Procedure er SQL-kode, der er gemt i databasen med et navn. Den kan kaldes igen og igen, ligesom en metode i C#.

Fordele: genbrug, bedre sikkerhed (beskytter mod SQL Injection) og ofte bedre performance.

```sql
-- Opret
CREATE PROCEDURE HentElev @Id INT
AS
BEGIN
    SELECT * FROM Elev WHERE Id = @Id;
END;

-- Kald
EXEC HentElev @Id = 1;

-- Rediger
ALTER PROCEDURE HentElev @Id INT
AS
BEGIN
    SELECT Navn, Alder FROM Elev WHERE Id = @Id;
END;

-- Slet
DROP PROCEDURE HentElev;
```

## Triggers
En trigger er kode, der kører automatisk, når der sker noget i en tablel(`INSERT`, `UPDATE` eller `DELETE`).
Den bruges til at holde databasen konsistent eller til at logge ændringer.

Inde ie en tirgger findes to "skjulte" tabeller:
* `inserted` indeholder de nye data.
* `deleted` indeholder de gamle data. 
## SQL Injection
SQL Injection er et angreb, hvor en hacker skriver SQL- kode ind i et inputfelt, fx et login. Hvis programmet bare sætter teksten direkte ind i SQL'en , kan hackeren snyd databasen.
### Farligt(sæt aldrig tekst direkte sammen):
```sql
string sql = "SELECT * FROM Bruger WHERE Navn = '" + txtNavn.Text + "'";
```
Hvis havckeren skriver `OR 1=1 --`, bliver SQL'en til:
```sql
SELECT * FROM Bruger WHERE Navn = '' OR 1=1 --'
```
`1=1` er altid sandt, så hackeren får alle brugere.
Sikkert(brug parametre):
```csharp
string sql = "SELECT * FROM Bruger WHERE Navn = @Navn";
SqlCommand cmd = new SqlCommand(sql, conn);
cmd.Parameters.AddWithValue("@Navn", txtNavn.Text);
```
Med parametre bliver input altid behandlet som tekst, aldrig som SQL-kode. Stored Procedures med parametre beskytter også.

## Indexes
Et index fungerer ligesom stikordsregistret bag i en bog.  I stedet for at læse hele bogen for at finde et ord, slår du op i registret og går direkte til siden.

uden index skal dataasen lede i alle rækker. Med index finder den data meget hurtigere.
- **Clustered index:** Bestemmer, hvordan rækkerne er sorteret fysisk. Der kan kun være et per tabel, og primary key bliver det normalt automatisk.
- **Non-clustered index:** en ekstra "opslagsliste". Der kan være flere.
```sql
CREATE NONCLUSTERED INDEX IX_Elev_Navn
ON Elev (Navn);
```
**Ulempe:** Indexes gør `SELECT` hurtigere, men `INSERT`, `UPDATE` og `DELETE` lidt langsommere, 
fordi indexet også skal opdateres. Lav derfor kun index på klonner, men ofte søger i.
# Performance-måling
For at se om en query er hurtig eller langsom, kan man måle den. Det gør man især på store databaser.
```sql
SET STATISTICS TIME ON;   -- viser hvor lang tid det tager
SET STATISTICS IO ON;     -- viser hvor mange data der bliver læst

SELECT * FROM Elev WHERE Navn = 'Mads';
```
I SQL Server Management Studio kan du også trykke Ctrl + M (Include Actual Execution Plan) for at se, hvordan databasen finder dataene.

En god øvelse til Wikien: kør den samme query før og efter du laver et index, og skriv tiderne ned. Så viser du både målpind 15 og 16.

# Normalisering
Normalisering betyder at dele data op i flere tabeller, så man undgår at gemme det samme flere gange (redundans). Det gør databasen mere konsistent.

Før normalisering (dårligt):

| **ElevId** | **Navn** | **Klasse** | **Lærer** |
|--|--|--|--|
1 | Mads | H2A | Jens |
2 | Sara | H2A | Jens |

Hvis læreren skifter, skal det rettes mange steder.

Efter normalisering (godt):

**Elev**
| **Id** | **Navn** | **KlasseId** |
|--|--|--|
1 | Mads | 1 | 
2 | Sara | 1 |

Nu skal læreren kun rettes et sted.

De tre normalformer:
1. **1NF:** hver celle har jun en værdi, og der  er ingen gentagne kolonner.
2. **2NF:** Alle kolonner afhænger af hele primary key.
3. **3NF:** ingen kolonne afhænger af en anden kolonne, der ikke er nøglen.
