# Serverteknologi (Niv. Rutineret)

Eksemplerne her er lavet med **Windows Server**.

---

### 01 Serversystem – DHCP, DNS og Firewall/Routing
En **server** er en computer, der leverer tjenester til andre computere (klienter) i netværket.

- **DHCP** giver automatisk IP-adresse, subnetmaske, gateway og DNS-server til klienterne. Processen kaldes **DORA**: *Discover, Offer, Request, Acknowledge*.
- **DNS** oversætter navne til IP-adresser (fx `server1.skole.local` → `192.168.1.10`).
- **Firewall** bestemmer, hvilken trafik der må komme ind og ud.
- **Routing** sender trafik mellem forskellige netværk. I Windows Server bruges rollen *Routing and Remote Access (RRAS)*.

Vigtige DNS-records:

| Record | Betyder |
|---|---|
| `A` | Navn → IPv4-adresse |
| `AAAA` | Navn → IPv6-adresse |
| `CNAME` | Et alias (et andet navn) |
| `MX` | Mailserver |
| `PTR` | IP-adresse → navn (reverse lookup) |

Installation med PowerShell:
```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Install-WindowsFeature DNS -IncludeManagementTools
```

*Fra min opgave: (indsæt skærmbillede af dit DHCP-scope og dine DNS-records)*

---

### 02 Delegering af DNS-zoner
En **zone** er en del af DNS, som en bestemt server har ansvaret for.
**Delegering** betyder, at en DNS-server giver ansvaret for en **underzone** videre til en anden DNS-server.

Eksempel:
- Server 1 har zonen `firma.dk`.
- Afdelingen *Salg* skal selv styre `salg.firma.dk`.
- Server 1 laver en **delegering** (en `NS`-record), der peger på Server 2.
- Spørger en klient efter `pc1.salg.firma.dk`, bliver den sendt videre til Server 2.

**Fordel:** Ansvaret bliver delt, og hver afdeling kan selv administrere sine navne.

---

### 03 Fjernadgang og VPN
- **Remote Desktop (RDP):** styr serveren fra en anden computer, som om man sad ved den.
- **VPN (Virtual Private Network):** en krypteret "tunnel" over internettet ind til firmaets netværk. Brugeren kan arbejde hjemmefra, som om han sad på kontoret.

I Windows Server sættes VPN op med rollen **Remote Access (RRAS)**.

| VPN-protokol | Beskrivelse |
|---|---|
| SSTP | Bruger HTTPS (port 443) – går nemt gennem firewalls |
| L2TP/IPsec | Sikker, men kræver flere åbne porte |
| IKEv2 | Hurtig og god til mobile enheder |

---

### 04 Netværkssikkerhed (PKI, IPSec, Radius)
- **PKI (Public Key Infrastructure):** et system med **certifikater**. En *Certificate Authority (CA)* udsteder certifikater, der beviser, hvem en server eller bruger er. Hver har en **offentlig nøgle** (må deles) og en **privat nøgle** (hemmelig).
- **IPSec:** krypterer og beskytter trafikken mellem computere på IP-niveau.
- **RADIUS:** en central server, der tjekker brugernavn og password, når nogen logger på netværket (fx VPN eller WiFi). I Windows hedder den **NPS** (*Network Policy Server*).

---

### 05 Storage management (disk quota, distribuerede filsystemer)
- **Disk quota:** en grænse for, hvor meget plads en bruger eller mappe må bruge. Laves med **FSRM** (*File Server Resource Manager*).
  - *Hard quota:* brugeren kan **ikke** gemme mere.
  - *Soft quota:* brugeren får kun en **advarsel**.
- **File screening:** forbyd bestemte filtyper, fx `.mp3` eller `.exe`.
- **DFS (Distributed File System):**
  - *DFS Namespace:* samler mapper fra flere servere under ét fælles sti-navn, fx `\\skole.local\filer`.
  - *DFS Replication:* kopierer mapper automatisk mellem servere, så der er en backup.

---

### 06 Printning og printkø
Med **Print Management** kan man styre alle printere centralt fra serveren.

- **Printkø:** de dokumenter, der venter på at blive printet. Man kan pause, slette eller flytte job.
- **Prioritering:** en printer kan have en prioritet fra 1 (lavest) til 99 (højest). Fx kan chefens job komme først.
- **Printerpool:** flere fysiske printere fungerer som én printer. Jobbet går til den, der er ledig.
- Printere kan **deles** og sendes ud til brugerne med **Group Policy**.

---

### 07 Brugertilladelser i filsystemet
Der findes to slags rettigheder på en delt mappe:

| Type | Gælder | Eksempler |
|---|---|---|
| **Share-rettigheder** | Kun når man går ind via netværket | Read, Change, Full Control |
| **NTFS-rettigheder** | Altid – både lokalt og via netværket | Read, Write, Modify, Full Control |

Regler:
- Når share og NTFS bruges sammen, gælder den **mest begrænsende**.
- **Deny** vinder over **Allow**.
- Rettigheder bliver **nedarvet** fra en mappe til dens undermapper.
- Giv rettigheder til **grupper**, ikke til enkelte brugere.

---

### 08 Administration, backup, overvågning og opdatering

| Værktøj | Bruges til |
|---|---|
| **Server Manager** | Installere roller og få overblik |
| **Event Viewer** | Se logs, fejl og advarsler |
| **Performance Monitor** | Overvåge CPU, RAM, disk og netværk |
| **Task Manager** | Se kørende processer |
| **Windows Server Backup** | Tage backup og gendanne |
| **WSUS** | Styre Windows-opdateringer centralt for alle computere |

---

### 09 Fejlsøgning og fejlretning
Fejlsøg **systematisk** – start nedefra (kabel og IP) og gå op mod tjenesten.

| Kommando | Bruges til |
|---|---|
| `ipconfig /all` | Se IP-adresse, gateway og DNS |
| `ping 192.168.1.1` | Er der forbindelse? |
| `tracert google.com` | Hvilken vej går trafikken? |
| `nslookup server1` | Virker DNS? |
| `ipconfig /release` + `/renew` | Hent ny IP fra DHCP |

Se også i **Event Viewer** efter fejlbeskeder.

*Fra min opgave: (beskriv en fejl du selv har løst)*

---

### 10 Cloudbaseret serverdrift
**Cloud** betyder, at serverne står hos en udbyder (fx **Microsoft Azure** eller **AWS**), og man betaler for det, man bruger.

| Model | Hvem styrer hvad? | Eksempel |
|---|---|---|
| **IaaS** | Du styrer styresystem og programmer – udbyderen har hardwaren | Virtuel maskine i Azure |
| **PaaS** | Du styrer kun din kode og data | Azure App Service |
| **SaaS** | Du bruger bare programmet | Microsoft 365 |

- **Public cloud:** delt hos en udbyder.
- **Private cloud:** kun for én virksomhed.
- **Hybrid cloud:** en blanding af egne servere og cloud.

**Fordele:** ingen hardware at købe, nemt at skalere, betaler kun for forbrug.
**Ulemper:** afhængig af internet og udbyder, data ligger hos en anden.