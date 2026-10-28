# Serveradministration og sikkerhed (Niv. Rutineret)

Eksemplerne her er lavet med **Windows Server**.

---

### Client-serversystem
I et **client-serversystem** leverer **serveren** tjenester (fx login, filer, DNS, DHCP), og **klienterne** (brugernes computere) bruger dem.

**Fordele:**
- Alt styres centralt ét sted.
- Brugere kan logge på alle computere i netværket.
- Nemmere backup og sikkerhed.

*Fra min opgave: (indsæt tegning af dit netværk med server og klienter)*

---

### Active Directory, DHCP og DNS
**Active Directory Domain Services (AD DS)** er en central database med alle brugere, computere og grupper i et netværk.
En server med AD DS kaldes en **Domain Controller (DC)**.

- **DNS** er nødvendig for AD, fordi klienterne bruger DNS til at finde domain controlleren.
- **DHCP** giver klienterne IP-adresser. I et domæne skal DHCP-serveren **autoriseres** i AD, før den må dele adresser ud.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "skole.local"
```

---

### Domæner, domæneskove, trusts og sites

| Begreb | Forklaring |
|---|---|
| **Domæne** | En samling af brugere og computere, der administreres sammen (fx `skole.local`) |
| **Træ (tree)** | Flere domæner med samme navn-rod (fx `skole.local` og `it.skole.local`) |
| **Skov (forest)** | Det øverste niveau – et eller flere træer |
| **Trust** | En tillid mellem domæner, så brugere fra ét domæne kan bruge ressourcer i et andet |
| **Site** | En fysisk placering (fx en afdeling i en anden by). Bruges til at styre replikering mellem domain controllere |

---

### Bruger- og gruppekonti og rettigheder
Objekter i Active Directory:
- **Brugere** – personer der logger på
- **Computere**
- **Grupper** – samler brugere, så man kan give rettigheder til mange på én gang
- **OU (Organizational Unit)** – en mappe i AD til at organisere objekter, fx *Elever* og *Lærere*

Gruppetyper:
- **Security group:** bruges til rettigheder.
- **Distribution group:** bruges kun til e-mail.

Gruppe-scopes:
| Scope | Bruges til |
|---|---|
| **Global** | Samle brugere fra samme domæne |
| **Domain Local** | Give rettigheder til en ressource |
| **Universal** | Bruges på tværs af domæner i skoven |

**AGDLP** er best practice:
**A**ccounts → **G**lobal group → **D**omain **L**ocal group → **P**ermissions
Altså: brugere i en global gruppe, den globale gruppe i en domain local gruppe, og rettigheden gives til domain local gruppen.

```powershell
New-ADUser -Name "Hamid Heidari" -SamAccountName "hamid" -Path "OU=Elever,DC=skole,DC=local"
New-ADGroup -Name "Elever" -GroupScope Global
Add-ADGroupMember -Identity "Elever" -Members "hamid"
```

---

### Member Server, gruppepolitikker og auditering
- **Member Server:** en server i domænet, som **ikke** er domain controller, fx en filserver eller printserver.
- **Group Policy (GPO):** regler, der automatisk bliver sendt ud til brugere og computere. Fx: password-krav, skrivebordsbaggrund, forbyd USB, installer printer.
  - *Computer Configuration* gælder computeren.
  - *User Configuration* gælder brugeren.
  - GPO'er bliver lagt på i rækkefølgen **LSDOU**: Local → Site → Domain → OU. Den sidste vinder.
- **Lokale sikkerhedspolitikker:** regler på én bestemt computer (`secpol.msc`).
- **Auditering:** registrerer, hvad der sker, fx hvem der logger på, eller hvem der åbner en bestemt mappe. Slås til med en **audit policy** og ses i **Event Viewer → Security**.

---

### Windows Firewall og krypteret filsystem

#### Windows Firewall
Windows Firewall har tre **profiler**:
- **Domain** – når computeren er på firmaets domæne
- **Private** – hjemmenetværk
- **Public** – offentligt netværk (strengest)

Man laver **regler** for indgående (*inbound*) og udgående (*outbound*) trafik:

```powershell
New-NetFirewallRule -DisplayName "Tillad RDP" -Direction Inbound -Protocol TCP -LocalPort 3389 -Action Allow
```

#### Krypteret filsystem
- **EFS (Encrypting File System):** krypterer enkelte filer og mapper. Kun brugeren, der krypterede dem, kan åbne dem.
- **BitLocker:** krypterer **hele drevet**. Hvis computeren bliver stjålet, kan data ikke læses.

---

### Hyper-V (virtuelle maskiner, switche og harddiske)
**Hyper-V** er Microsofts program til at køre **virtuelle maskiner (VM)** – flere "computere" inde i én fysisk computer.

**Virtuelle switche:**
| Type | Forbindelse |
|---|---|
| **External** | VM'erne kan komme på det fysiske netværk og internettet |
| **Internal** | VM'erne og den fysiske computer kan tale sammen |
| **Private** | Kun VM'erne kan tale sammen |

**Virtuelle harddiske (.vhdx):**
- **Dynamically expanding:** vokser, når der kommer mere data. Sparer plads.
- **Fixed size:** fylder det hele med det samme. Hurtigere.

**Checkpoint:** et "billede" af VM'en på et bestemt tidspunkt. Man kan gå tilbage, hvis noget går galt.

*Fra min opgave: (indsæt skærmbillede af dine VM'er i Hyper-V Manager)*