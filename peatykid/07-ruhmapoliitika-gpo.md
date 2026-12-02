## 7. Rühmapoliitika (GPO)

Rühmapoliitika lubab ühe muudatusega seadistada sadu arvuteid ja kasutajaid. Selle asemel, et iga arvuti juurde minna, kirjeldab administraator soovitud seisundi GPO-s, lingib selle õigesse kohta AD-s ja kliendid rakendavad selle ise.

### 7.1 GPO ülesehitus

- **Group Policy Container (GPC)** asub AD andmebaasis (`CN=Policies,CN=System`) ning hoiab GPO nime, versiooni ja õigusi.
- **Group Policy Template (GPT)** asub kaustas `\\perenimi.local\SYSVOL\perenimi.local\Policies\{GUID}` ning hoiab seadeid ennast (`Registry.pol`, skriptid, turvaseaded).

Mõlemad replikeeritakse kõigile DC-dele (GPC AD replikatsiooniga, GPT DFSR-iga). Kui need lahku lähevad, tekivad imelikud vead – seetõttu kontrollib `dcdiag` ka SYSVOL-i.

Igal GPO-l on kaks poolt:

| Pool | Rakendub | Millal | Näited |
| --- | --- | --- | --- |
| Computer Configuration | Arvutiobjektidele OU-s | Arvuti käivitumisel ja iga 90 ± 30 min tagant | Tulemüür, BitLocker, tarkvara paigaldus, kohalikud administraatorid, auditeerimine |
| User Configuration | Kasutajaobjektidele OU-s | Sisselogimisel ja iga 90 ± 30 min tagant | Töölaua taust, draivide kaardistamine, juhtpaneeli keelamine, kaustade ümbersuunamine |

DC-del värskenevad poliitikad iga 5 minuti tagant. Kohe rakendamiseks: `gpupdate /force` kliendil või GPMC-s OU paremklikk → *Group Policy Update*.

### 7.2 Rakendamise järjekord ja pärimine

Poliitikad rakenduvad järjekorras **L → S → D → OU** (vt skeem allpool). Kui kaks GPO-d seavad sama seade erinevalt, võidab **viimasena rakendunud**, st arvutile või kasutajale lähim OU. Ühe lingi juures olevate GPO-de puhul rakendatakse esmalt suurima *Link Order* numbriga ja viimasena nr 1, seega nr 1 võidab.

![GPO rakendamise järjekord LSDOU · 5 tasandit, 2 erandit](joonised/07-gpo-lsdou.png)

*Joonis: GPO rakendamise järjekord LSDOU · 5 tasandit, 2 erandit*

Mida lähemal objektile GPO on lingitud, seda hiljem see rakendub ja seda suurem on tema sõna konflikti korral.

> **Interaktiivne harjutus:** [GPO rakendamise simulaator](https://valdonolvak.github.io/Windows-serveri-haldus/interaktiivne/gpo-simulaator.html) – lülita linke, *Enforced*, *Block Inheritance* ja turvafiltrit, käi rakendamine samm-sammult läbi ja lahenda kuus stsenaariumiülesannet.

Erandid tavajärjekorrast:

1. **Block Inheritance** OU-l – ülemate GPO-sid ei pärita (v.a jõustatud).
2. **Enforced** lingil – GPO ei ole blokeeritav ja võidab ka alumisi GPO-sid.
3. **Security filtering** – GPO rakendub ainult valitud kasutajatele/arvutitele/rühmadele. Kui eemaldad *Authenticated Users*, lisa *Delegation* vahekaardil *Domain Computers* lugemisõigus, muidu GPO ei rakendu (MS16-072 muudatus).
4. **WMI-filter** – tingimus arvuti omaduste põhjal.
5. **Loopback processing** – kasutajaseaded tulevad arvuti OU-st (arvutiklassid).

### 7.3 Vaikimisi GPO-d

| GPO | Lingitud | Mida sisaldab | Soovitus |
| --- | --- | --- | --- |
| Default Domain Policy | Domeen | Paroolipoliitika, konto lukustus, Kerberose seaded | Muuda **ainult** konto- ja paroolipoliitikat; muud seaded tee eraldi GPO-sse |
| Default Domain Controllers Policy | OU `Domain Controllers` | DC-de kasutajaõigused ja auditeerimine | Ära kasuta üldiseks seadistuseks |

Oluline: domeeni kasutajate paroolipoliitika (pikkus, keerukus, vanus) saab kehtida **ainult domeeni tasandil lingitud GPO-st**. OU-le lingitud paroolipoliitika mõjutab vaid selle OU arvutite kohalikke kontosid. Erinevate paroolinõuete jaoks eri rühmadele kasuta **Fine-Grained Password Policy** (ADAC → *System → Password Settings Container*).

### 7.4 Levinud GPO-d, mida laboris tehakse

| GPO nimi | Link | Seade (asukoht) |
| --- | --- | --- |
| `Default Domain Policy` (muuda) | Domeen | *Computer → Policies → Windows Settings → Security Settings → Account Policies*: min parool 12 märki, lukustus 10 vale katse järel 15 min |
| `U_Draivid` | OU Kasutajad | *User → Preferences → Windows Settings → Drive Maps*: `H:` = `\\perenimi.local\Andmed\Kasutajad\%LogonUser% (vt ptk 15)`, `S:` = `\\core1\Osakonnad` |
| `U_Piirangud` | OU Kasutajad | *User → Policies → Administrative Templates → Control Panel*: *Prohibit access to Control Panel and PC settings* |
| `U_Taust` | OU Kasutajad | *User → Policies → Admin Templates → Desktop → Desktop*: *Desktop Wallpaper* = `\\perenimi.local\NETLOGON\taust.jpg` |
| `C_Tulemyyr` | OU Arvutid | *Computer → Policies → Windows Settings → Security Settings → Windows Defender Firewall*: domeeniprofiil sees, ICMP lubatud |
| `C_KohalikudAdminid` | OU Arvutid | *Computer → Preferences → Control Panel Settings → Local Users and Groups*: rühma *Administrators* lisatakse `PERENIMI\GG_IT` |
| `C_Uuendused` | OU Arvutid | *Computer → Policies → Admin Templates → Windows Components → Windows Update*: automaatne paigaldus kell 03:00 |

### 7.5 GPO-de loomine ja haldus

> **NB!** Allpool on sama töö kahel viisil: **A) GUI** ja **B) PowerShell**. Piisab ühest – kui teed GUI juhendi järgi, pole PowerShelli osa vaja (ja vastupidi).

#### Variant A: GUI (samm-sammult)

1. DC1: *Server Manager → Tools → Group Policy Management* (`gpmc.msc`) → *Forest → Domains → perenimi.local*.
2. **Loo GPO:** paremklikk *Group Policy Objects* → **New** → *Name* `U_Piirangud` → OK.
3. **Seade:** paremklikk `U_Piirangud` → **Edit** → *User Configuration → Policies → Administrative Templates → Control Panel* → **Prohibit access to Control Panel and PC settings** → *Enabled* → OK. Kommentaari saab lisada redaktoris: paremklikk GPO nimel puu tipus → *Properties → Comment*. Sulge redaktor.
4. **Lingi:** paremklikk OU-l *Labor → Kasutajad* → **Link an Existing GPO...** → `U_Piirangud` → OK.
5. **Pärimine:** vali OU *Kasutajad* → vahekaart **Group Policy Inheritance** näitab kõiki sinna mõjuvaid GPO-sid järjekorras.
6. **Varundus:** paremklikk *Group Policy Objects* → **Back Up All...** → kaust `C:\GPO-varukoopia` → *Back Up*.
7. **Aruanne:** vali GPO → vahekaart **Settings** (või paremklikk GPO → *Save Report...* → HTML).

![Skeem · GPMC: Link an Existing GPO](joonised/07-skeem-gpmc-link.png)

*Skeem · GPMC: Link an Existing GPO*

#### Variant B: PowerShell

```powershell
New-GPO -Name "U_Piirangud" -Comment "Keelab juhtpaneeli tavakasutajatel"
New-GPLink -Name "U_Piirangud" -Target "OU=Kasutajad,OU=Labor,DC=perenimi,DC=local"
Set-GPRegistryValue -Name "U_Piirangud" -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
  -ValueName NoControlPanel -Type DWord -Value 1

Get-GPInheritance -Target "OU=Kasutajad,OU=Labor,DC=perenimi,DC=local"   # mis sinna päritakse
Backup-GPO -All -Path C:\GPO-varukoopia                                # varunda kõik GPO-d
Get-GPOReport -Name "U_Piirangud" -ReportType Html -Path C:\aruanne.html
```

### 7.6 Tõrkeotsing

1. **Kas GPO üldse rakendus?** Kliendil `gpresult /r` (kokkuvõte) või `gpresult /h C:\gp.html` (täielik HTML-aruanne). Vaata *Applied GPOs* ja *Denied GPOs* (põhjus, nt *Security filtering* või *Empty*).
2. **Kas objekt on õiges OU-s?** Kasutajaseadega GPO arvutite OU-l ei mõju (v.a loopback).
3. **Kas link on lubatud ja GPO pool sisse lülitatud?** GPMC → GPO → *Details* → *GPO Status*.
4. **Kas replikatsioon on lõppenud?** `repadmin /showrepl`.
5. **Mudeldamine ette:** GPMC → *Group Policy Modeling* (mis juhtuks) ja *Group Policy Results* (mis juhtus).
6. **Logid:** Event Viewer → *Applications and Services Logs → Microsoft → Windows → GroupPolicy → Operational*.

### 7.7 Lisaharjutused

Harjutused eeldavad, et labor 6 (peatükk 11) on tehtud: olemas on GPO-d `U_Piirangud` ja `U_Taust` ning kasutajad `kati.karu` (IT) ja `liis.lepp` (Müük). Iga harjutuse lõpus on kontroll – tee sellest kuvatõmmis.

#### Harjutus 1. Block Inheritance ja Enforced

1. Loo OU `Labor → Kasutajad → Praktikandid` ja loo sinna kasutaja `pille.praktikant`.
2. Paremklikk OU-l `Praktikandid` → **Block Inheritance**. OU ikoonile ilmub sinine hüüumärk.
3. Logi WIN11-02-sse sisse kui `pille.praktikant`. Juhtpaneel avaneb, sest `U_Piirangud` on lingitud OU-le `Kasutajad` ja blokeeritud OU seda ei päri.
4. GPMC-s paremklikk `U_Piirangud` lingil OU `Kasutajad` all → **Enforced**. Logi Pille välja ja uuesti sisse (`gpupdate /force` enne väljalogimist).

**Kontroll:** GPMC → OU `Praktikandid` → vahekaart *Group Policy Inheritance* näitab `U_Piirangud` (*Enforced*), aga mitte `U_Taust`. Pillel on juhtpaneel keelatud, kuid taust on Windowsi oma. Lõpus eemalda *Enforced*.

#### Harjutus 2. WMI-filter: ainult Windows 11

1. GPMC → **WMI Filters** → paremklikk → **New...** → nimi `Ainult_Win11_kliendid` → *Add* → *Namespace* `root\CIMV2`, päring:

   ```text
   SELECT * FROM Win32_OperatingSystem WHERE Version LIKE "10.0.2%" AND ProductType = "1"
   ```

   `ProductType = 1` on tööjaam (2 = domeenikontroller, 3 = liikmesserver), versioon `10.0.22xxx` või `10.0.26xxx` on Windows 11.
2. Loo GPO `C_Win11_Teade`: *Computer → Policies → Windows Settings → Security Settings → Local Policies → Security Options* → **Interactive logon: Message title for users attempting to log on** = `Labor`, **Message text...** = `Ainult õppetööks`.
3. GPO vahekaart *Scope* → **WMI Filtering** → vali `Ainult_Win11_kliendid`. Lingi GPO domeenile (`perenimi.local`).
4. Testimiseks katsu enne linkimist päringut kliendis: `Get-CimInstance -Query 'SELECT * FROM Win32_OperatingSystem WHERE Version LIKE "10.0.2%" AND ProductType = "1"'` tagastab rea, DC1-l mitte midagi.

**Kontroll:** WIN11-01 sisselogimisel kuvatakse teade. DC1-l `gpresult /r /scope computer` → `C_Win11_Teade` on all *The following GPOs were not applied because they were filtered out*, põhjus **Denied (WMI Filter)**. Lõpus eemalda link domeenilt.

#### Harjutus 3. Item-level targeting: draiv ainult ühele rühmale

Eeldab laborit 7 (jagamine `\\core1\Osakonnad`).

1. Ava GPO `U_Draivid` (peatükk 7.4) → *User → Preferences → Windows Settings → Drive Maps* → *New → Mapped Drive*.
2. *Action* **Update**, *Location* `\\core1\Osakonnad\Raamatupidamine`, *Drive Letter* **R:**, *Label as* `Raamatupidamine`.
3. Vahekaart **Common** → märgi **Item-level targeting** → *Targeting...* → *New Item* → **Security Group** → `PERENIMI\GG_Raamatupidamine`, *User in group* → OK. Märgi ka **Remove this item when it is no longer applied**.

**Kontroll:** `mari.maasikas` (Raamatupidamine) näeb sisselogimisel ketast `R:`, `liis.lepp` ei näe. Eemalda Mari rühmast, logi ta välja ja sisse – ketas kaob. Pane Mari rühma tagasi.

#### Harjutus 4. Loopback: klassiarvuti seaded

Klassiarvutis peavad kõik kasutajad, ka IT, saama samad piirangud – olenemata sellest, mis OU-s nende konto asub.

1. Loo OU `Labor → Arvutid → Klass` ja tõsta sinna WIN11-02. Taaskäivita WIN11-02.
2. Loo GPO `C_Klass_Loopback` ja lingi OU-le `Klass`:
   - *Computer → Policies → Administrative Templates → System → Group Policy* → **Configure user Group Policy loopback processing mode** = *Enabled*, *Mode*: **Replace**.
   - *User → Policies → Administrative Templates → Start Menu and Taskbar* → **Remove Run menu from Start Menu** = *Enabled*.
   - *User → Policies → Administrative Templates → Desktop* → **Hide and disable all items on the desktop** = *Enabled*.
3. WIN11-02: `gpupdate /force` ja taaskäivitus.

**Kontroll:** `kati.karu` logib WIN11-02-sse: töölaud on tühi, `U_Taust` ega `U_Piirangud` ei rakendu (*Replace* asendab kasutaja OU poliitikad arvuti OU omadega). WIN11-01-s on Kati seaded tavalised. `gpresult /r /scope user` WIN11-02-s näitab kasutaja GPO-de all `C_Klass_Loopback`. Proovi ka režiimi **Merge** – mis muutus? Lõpus tõsta WIN11-02 tagasi OU-sse `Arvutid`.

#### Harjutus 5. Kustutatud GPO taastamine varukoopiast

1. Veendu, et varukoopia on olemas (`C:\GPO-varukoopia`, labor 6 samm 10).
2. GPMC → *Group Policy Objects* → paremklikk `U_Taust` → **Delete** → *Yes*. GPO ja kõik selle lingid kustutatakse.
3. Paremklikk *Group Policy Objects* → **Manage Backups...** → kaust `C:\GPO-varukoopia` → vali `U_Taust` → **Restore** → *OK*.
   PowerShellis: `Restore-GPO -Name U_Taust -Path C:\GPO-varukoopia`
4. Vaata OU `Kasutajad` vahekaarti *Linked Group Policy Objects*: `U_Taust` **pole** seal. Taastamine taastab GPO sisu ja turvafiltri, kuid **mitte linke** – lingid on OU atribuut, mitte GPO osa. Lingi GPO uuesti.

**Kontroll:** `Get-GPO U_Taust` näitab GPO-d sama GUID-iga nagu enne kustutamist; Liisi taust on taas õige.

#### Harjutus 6. Group Policy Modeling ja Results

1. GPMC → **Group Policy Modeling** → paremklikk → *Group Policy Modeling Wizard...* → *User information*: `liis.lepp`, *Computer information*: konteiner `Labor/Arvutid` → läbi viisardi → *Finish*.
2. Vaata vahekaarti *Details* → *User Configuration → Group Policy Objects → Applied GPOs* ja *Denied GPOs*. Kirjuta üles, millised GPO-d **peaksid** Liisile rakenduma.
3. **Group Policy Results** → paremklikk → *Group Policy Results Wizard...* → arvuti WIN11-02, kasutaja `liis.lepp` (Liis peab olema seal vähemalt korra sisse loginud).
4. Võrdle tulemust modelleerimisega.

**Kontroll:** kaks aruannet langevad kokku. Kui ei lange, leia põhjus (nt arvuti on teises OU-s, GPO pole veel rakendunud, turvafilter, WMI-filter).

**Küsimused:**

1. Mis vahe on *Block Inheritance*-il ja *Enforced*-il? Kumb võidab, kui mõlemad on kasutusel?
2. Miks ei taasta `Restore-GPO` GPO linke?
3. Millal kasutada loopback-režiimi *Replace* ja millal *Merge*?
4. Mis vahe on WMI-filtril ja item-level targetingul? Kumb on kiirem ja miks?

---

[← 6. DHCP](06-dhcp.md) · [Sisukord](../README.md) · [8. Failiteenused ja õigused →](08-failiteenused-ja-oigused.md)
