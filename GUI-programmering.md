# GUI-programmering (Niv. Avanceret)

GUI betyder *Graphical User Interface* – den grafiske brugergrænseflade, som brugeren ser og klikker på.
Eksemplerne her er lavet i **WPF** (C# og XAML).

## Mine projekter
- [TEC-P2-databas-GUI-JavaScript-](https://github.com/Heidari40/TEC-P2-databas-GUI-JavaScript-)

---

### 2 Grafisk brugergrænseflade der understøtter funktionelle krav
Et **funktionelt krav** beskriver, hvad programmet skal kunne. GUI'en skal bygges, så brugeren kan løse kravet nemt.

| Funktionelt krav | Løsning i GUI |
|---|---|
| Brugeren skal kunne oprette en elev | TextBox til navn + knap "Opret" |
| Brugeren skal kunne se alle elever | DataGrid med en liste |
| Brugeren skal kunne vælge en klasse | ComboBox med klasser |

*Fra mit projekt: (indsæt skærmbillede af din GUI)*

---

### 3 Layout containers
En **layout container** bestemmer, hvordan kontrollerne bliver placeret i vinduet.

| Container | Hvad gør den? |
|---|---|
| `Grid` | Rækker og kolonner – den mest brugte |
| `StackPanel` | Lægger elementer under eller ved siden af hinanden |
| `WrapPanel` | Som StackPanel, men går videre på næste linje, når der ikke er plads |
| `DockPanel` | Placerer elementer i top, bund, venstre eller højre |
| `Canvas` | Fast placering med koordinater |

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>

    <StackPanel Grid.Row="0" Orientation="Horizontal">
        <TextBox Width="200"/>
        <Button Content="Søg"/>
    </StackPanel>

    <DataGrid Grid.Row="1"/>
</Grid>
```

---

### 4 Valg og konfiguration af kontroller
Man skal vælge den **rigtige kontrol** til opgaven:

| Behov | Kontrol |
|---|---|
| Skrive tekst | `TextBox` |
| Udføre en handling | `Button` |
| Vælge én ting fra en liste | `ComboBox` |
| Vise en tabel | `DataGrid` |
| Ja/nej-valg | `CheckBox` |
| Vælge en dato | `DatePicker` |

Kontroller bliver **konfigureret** med egenskaber:

```xml
<TextBox x:Name="txtNavn" Width="200" MaxLength="50" ToolTip="Skriv elevens navn"/>
```

---

### 5 Event-handling
Et **event** er noget, der sker, fx at brugeren klikker på en knap. **Event-handling** betyder, at koden reagerer på det.

```xml
<Button Content="Gem" Click="BtnGem_Click"/>
```
```csharp
private void BtnGem_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("Data er gemt!");
}
```

- `sender` er den kontrol, der lavede eventet.
- `e` indeholder information om eventet.

---

### 6 UI Design pattern (MVVM)
Et **design pattern** er en kendt og god måde at opbygge koden på. I WPF bruges **MVVM**:

| Del | Opgave |
|---|---|
| **Model** | Data og regler (fx klassen `Elev`) |
| **View** | Det brugeren ser (XAML) |
| **ViewModel** | Bindeleddet mellem View og Model |

View og ViewModel er forbundet med **data binding**. Når data ændres i ViewModel, opdateres skærmen automatisk.

```csharp
public class ElevViewModel : INotifyPropertyChanged
{
    private string navn;

    public string Navn
    {
        get { return navn; }
        set
        {
            navn = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Navn)));
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;
}
```
```xml
<TextBox Text="{Binding Navn}"/>
```

**Fordel:** GUI og logik er adskilt, så koden er nemmere at teste og ændre (løs kobling).

---

### 7 Custom controls
En **custom control** er en kontrol, man selv laver, når de indbyggede ikke er nok. Den kan genbruges mange steder.

- **UserControl:** man samler flere eksisterende kontroller til én ny. Den nemmeste måde.
- **Custom control:** en helt ny kontrol, der arver fra en eksisterende og kan få et nyt udseende.

```xml
<!-- SøgeBoks.xaml – en UserControl -->
<UserControl x:Class="MitProjekt.SøgeBoks">
    <StackPanel Orientation="Horizontal">
        <TextBox Width="150"/>
        <Button Content="Søg"/>
    </StackPanel>
</UserControl>
```
```xml
<!-- Brug den i et vindue -->
<local:SøgeBoks/>
```

---

### 8 Application-klassen og lifetime-events
`App.xaml` og `App.xaml.cs` indeholder **Application-klassen**. Den styrer hele programmet fra start til slut.

| Event | Hvornår? |
|---|---|
| `Startup` | Når programmet starter |
| `Exit` | Når programmet lukker |
| `Activated` | Når programmet får fokus |
| `Deactivated` | Når programmet mister fokus |
| `DispatcherUnhandledException` | Når der sker en fejl, som ikke er fanget |

```csharp
public partial class App : Application
{
    private void Application_Startup(object sender, StartupEventArgs e)
    {
        // fx forbind til databasen
    }

    private void Application_Exit(object sender, ExitEventArgs e)
    {
        // fx gem indstillinger
    }
}
```

---

### 9 Multitrådet applikation
GUI'en kører på **UI-tråden**. Hvis man laver noget langsomt der (fx henter data fra databasen), **fryser** vinduet.

Løsningen er at lave det langsomme arbejde på en **anden tråd** med `async/await`:

```csharp
private async void BtnHent_Click(object sender, RoutedEventArgs e)
{
    lblStatus.Content = "Henter...";
    var elever = await Task.Run(() => HentEleverFraDatabase());
    dgElever.ItemsSource = elever;
    lblStatus.Content = "Færdig";
}
```

Kun UI-tråden må ændre kontrollerne. Fra en anden tråd skal man bruge `Dispatcher`:

```csharp
Dispatcher.Invoke(() => lblStatus.Content = "Opdateret");
```

---

### 10 Usability-test
En **usability-test** undersøger, om programmet er **nemt at bruge** for rigtige brugere.

Sådan gør man:
1. Find 3-5 testpersoner.
2. Giv dem opgaver, fx *"Opret en ny elev"*.
3. Bed dem **tænke højt**, mens de løser opgaven.
4. Observer – men hjælp ikke.
5. Skriv problemerne ned, og forbedr GUI'en.

| Opgave | Testperson | Problem | Forbedring |
|---|---|---|---|
| Opret elev | Person 1 | Kunne ikke finde "Gem"-knappen | Gør knappen større |

*Fra mit projekt: (indsæt resultatet af din egen usability-test)*