## 25. Administraatorikontode eraldamine: tööjaamade, serverite ja domeeni administraatorid

**Eesmärk:** luua igale administraatorile eraldi kontod tööjaamade, serverite ja domeeni haldamiseks, anda igale kontole õigused ainult oma taseme masinatele ning keelata rühmapoliitikaga kõrgema taseme kontode sisselogimine madalama taseme masinatesse.

**Miks see oluline on.** Kui administraator logib arvutisse sisse, jäävad tema mandaadid (Kerberose piletid, NTLM-räsi) selle arvuti mällu. Kui sama konto on **Domain Admins** rühmas ja administraator logib sellega helpdeski töö käigus kasutaja tööjaama, piisab ühest nakatunud tööjaamast: ründaja loeb mälust domeeniadministraatori mandaadid (nt Mimikatziga) ja saab kogu domeeni. Ka igapäevase kontoga, millega loetakse e-posti ja avatakse veebilehti, ei tohi olla administraatoriõigusi – üks pahatahtlik manus töötaks siis administraatori õigustega.

Lahendus on **tasemete mudel** (*tiered administration*): masinad ja kontod jagatakse kolme tasemesse ning iga konto logib sisse ainult oma taseme masinatesse.

![Kolm administraatori taset: iga konto haldab ja logib sisse ainult oma tasemel](joonised/25-tooskeem.png)

Joonise lugemine:

- **Tase 0 – domeen ja identiteet.** Domeenikontrollerid AD1 ja AD2 (koos DNS-i ja AD CS-iga) ning kõik, mis neid kontrollib: *Domain Admins*, *Enterprise Admins*, *Schema Admins*. Kes kontrollib taset 0, kontrollib kõike.
- **Tase 1 – serverid ja rakendused.** Liikmesserverid (failiserver, veebiserver, andmebaas). Laboris on mõlemad serverid domeenikontrollerid, seetõttu mängib selles peatükis liikmesserveri rolli **WIN11-02**. Eraldi serverite OU-d meie struktuuris pole: WIN11-02 jääb OU-sse `Arvutid` ja taseme 1 GPO-d sihitakse talle rühmaga `DL_Tase1_Serverid` (turvafilter).
- **Tase 2 – tööjaamad ja kasutajad.** Tööjaamad OU-s `Arvutid` (WIN11-01) ja kasutajakontod. Siin töötab helpdesk.
- **Tavakonto** `mari.maasikas` on igapäevaseks tööks ega ole kuskil administraator.

Iga taseme GPO keelab teiste tasemete administraatoritel selle taseme masinatesse sisse logida. Kõige olulisem on keelata **alla** minek: domeeniadministraator ei logi kunagi tööjaama ega liikmesserverisse. Ülespoole minek (helpdesk domeenikontrollerisse) on niikuinii keelatud, sest seal pole helpdeskil õigusi; GPO lisab sellele teise kaitsekihi.

> **NB!** Igas sammus on võimalusel kaks viisi: **A) GUI** ja **B) PowerShell**. Piisab ühest. Kasutajaõiguste (*User Rights Assignment*) seaded tehakse GUI-s.

### 25.1 Mõisted

| Termin | Selgitus |
| --- | --- |
| Tasemete mudel (*tiered administration model*) | Masinad ja kontod jagatakse tasemetesse 0, 1, 2. Konto haldab ja logib sisse ainult oma taseme masinatesse. Microsofti uuem nimetus on *Enterprise Access Model* (*control plane*, *management plane*, *user access*), põhimõte on sama. |
| Adminkonto | Eraldi kasutajakonto ainult haldustööks, nt `wa.mari.maasikas`. Sellega ei loeta e-posti ega sirvita veebi. |
| Tavakonto | Inimese igapäevane konto (`mari.maasikas`) ilma administraatoriõigusteta. |
| Kasutajaõiguste määramine (*User Rights Assignment*) | GPO jaotis, mis määrab, kes tohib arvutisse sisse logida ja kuidas. *Deny*-õigus on tugevam kui *Allow*. |
| Sisselogimise viisid | Lokaalne (klaviatuuri taga, ka `runas`), kaugtöölaud (RDP), võrgu kaudu (SMB, WinRM, `\\arvuti\C$`), pakktöö (*Scheduled Task*) ja teenus. Iga viisi jaoks on eraldi *Deny*-õigus. |
| Protected Users | Sisseehitatud turvarühm. Liikmel ei toimi NTLM, mandaate ei salvestata vahemällu (*cached logon*), konto ei ole delegeeritav ja Kerberose pilet kehtib 4 tundi. |
| *Account is sensitive and cannot be delegated* | Konto märge: ükski teenus ei saa selle konto nimel teistele serveritele edasi pöörduda (Kerberose delegeerimine on keelatud). |
| Delegeerimine AD-s (*Delegation of Control*) | Kitsa õiguse andmine AD objektidele ilma administraatoriks tegemata, nt paroolide lähtestamine ühes OU-s. |

### 25.2 Plaan

| | Tase 0 | Tase 1 | Tase 2 |
| --- | --- | --- | --- |
| Masinad | OU `Domain Controllers` (AD1, AD2) | rühm `DL_Tase1_Serverid` (laboris WIN11-02, asub OU-s `Arvutid`) | OU `Arvutid` (WIN11-01) |
| Adminkonto | `da.mari.maasikas` | `sa.mari.maasikas` | `wa.mari.maasikas` |
| Konto asukoht | vaikekonteiner `Users` | vaikekonteiner `Users` | vaikekonteiner `Users` |
| Rühm | `Domain Admins` + `Protected Users` | `GG_SA_Adminid` → `DL_Serverite_Adminid` | `GG_WA_Adminid` → `DL_Kohalikud_Adminid` |
| Õigused | kogu domeen | serverite kohalik Administrators, serveriobjektid AD-s | tööjaamade kohalik Administrators, kasutajate paroolid, arvutiobjektid AD-s, LAPS |
| Piirangu-GPO | `C_Tase0_Piirangud` | `C_Tase1_Piirangud` | `C_Tase2_Piirangud` |
| Keelatud sisse logima | `sa` ja `wa` kontod | `da` ja `wa` kontod | `da` ja `sa` kontod |
| Kust hallatakse | otse AD1-lt (laboris), tootmises eraldi haldusjaamast (PAW) | serverist endast või taseme 1 haldusserverist | oma tööjaamast `runas`-iga (RSAT) |

Adminkonto nime eesliide näitab rolli: **wa** – *workstation admin* (tööjaamade administraator), **sa** – *server admin* (serverite administraator), **da** – *domain admin* (domeeni administraator). Sama eesliide on rühmade nimedes (`GG_WA_Adminid`, `GG_SA_Adminid`), nii et nimest on kohe näha, mis tasemega on tegu.

Rühmad järgivad AGDLP põhimõtet: konto → globaalrühm (`GG_`) → domeenilokaalne rühm (`DL_`) → õigus. Domeenilokaalne rühm `DL_Kohalikud_Adminid` on tehtud peatükis 23 (seade 21).

### 25.3 Eeldused

- AD1, AD2, WIN11-01, WIN11-02 töötavad; OU-d `Kasutajad` ja `Arvutid` on olemas (peatükk 5.5).
- Peatüki 23 GPO-d on tehtud, eriti `C_Turva_Kliendid` (seade 20) ja `C_Kohalikud_Adminid` (seade 21). Soovitatav on ka peatükk 24 (LAPS).
- Domeeni funktsionaaltase vähemalt 2012 R2 (rühma Protected Users jaoks). Laboris on 2016.
- Hetktõmmis kõigist masinatest, nt `enne-tasemed`. Vale *Deny*-seade võib administraatorid masinast välja lukustada.

### 25.4 Samm 1: rühmad ja adminkontod

***Variant A: GUI***

1. **Adminrühmad.** `dsa.msc` → paremklikk vaikekonteineril `Users` → *New → Group* → `GG_SA_Adminid`, **Global**, **Security**. Korda: `GG_WA_Adminid`.
2. **Rühmad OU-s `Kasutajad`.**
   - `Kasutajad` → *New → Group* → `DL_Serverite_Adminid`, **Domain local**, **Security**.
   - `Kasutajad` → *New → Group* → `DL_Tase1_Serverid`, **Domain local**, **Security** → *Members → Add... → Object Types...* → märgi **Computers** → `WIN11-02` → OK.
3. **Kontod.** Paremklikk vaikekonteineril `Users` → *New → User*:
   - *First name* `Mari`, *Last name* `Maasikas`, *Full name* `Mari Maasikas (tööjaama admin)`, *User logon name* `wa.mari.maasikas` → *Next*;
   - tugev algparool, märgi **User must change password at next logon** → *Next* → *Finish*.

   Korda samas konteineris (`sa.mari.maasikas`, *Full name* `Mari Maasikas (serveri admin)`) ja (`da.mari.maasikas`, `Mari Maasikas (domeeni admin)`). *Full name* peab olema erinev, sest sama nimega objekte ei saa ühes domeenis eristada.
4. **Konto märge.** Iga adminkonto → *Properties* → vaheleht **Account** → *Account options*: märgi **Account is sensitive and cannot be delegated** (1) → **OK** (2). AES 256 märkeruut on valikuline.

   ![Skeem · konto omadused: Account is sensitive and cannot be delegated](joonised/25-skeem-konto-valikud.png)

5. **Rühmaliikmesus.**

   | Kes | Kuhu (*Member Of → Add...*) |
   | --- | --- |
   | `da.mari.maasikas` | `Domain Admins`, `Protected Users` |
   | `sa.mari.maasikas` | `GG_SA_Adminid` |
   | `wa.mari.maasikas` | `GG_WA_Adminid` |
   | `GG_SA_Adminid` | `DL_Serverite_Adminid` |
   | `GG_WA_Adminid` | `DL_Kohalikud_Adminid`, `DL_LAPS_Lugejad` |

6. **Tavakontod välja.** Ava `DL_Kohalikud_Adminid` ja `DL_LAPS_Lugejad` → *Members*: eemalda `GG_IT` (selles on inimeste tavakontod). Kui laboris on peatükkide 7 ja 11 GPO `C_KohalikudAdminid`, mis lisab `GG_IT` tööjaamade administraatoriks, eemalda see GPO lingilt või asenda seal `GG_IT` rühmaga `DL_Kohalikud_Adminid`.

***Variant B: PowerShell***

```powershell
$lab = "DC=perenimi,DC=local"
$adm = "CN=Users,$lab"   # adminkontod ja -rühmad vaikekonteineris Users

New-ADGroup GG_SA_Adminid -GroupScope Global -GroupCategory Security -Path $adm
New-ADGroup GG_WA_Adminid -GroupScope Global -GroupCategory Security -Path $adm
New-ADGroup DL_Serverite_Adminid -GroupScope DomainLocal -GroupCategory Security -Path "OU=Kasutajad,$lab"
New-ADGroup DL_Tase1_Serverid    -GroupScope DomainLocal -GroupCategory Security -Path "OU=Kasutajad,$lab"
Add-ADGroupMember DL_Tase1_Serverid -Members (Get-ADComputer WIN11-02)

$pw = Read-Host "Algparool" -AsSecureString
$kontod = @(
  @{ Eesliide = 'da'; Nimi = 'domeeni admin' },
  @{ Eesliide = 'sa'; Nimi = 'serveri admin' },
  @{ Eesliide = 'wa'; Nimi = 'tööjaama admin' }
)
foreach ($k in $kontod) {
  $n = "$($k.Eesliide).mari.maasikas"
  New-ADUser -Name "Mari Maasikas ($($k.Nimi))" -SamAccountName $n -UserPrincipalName "$n@perenimi.local" `
    -GivenName Mari -Surname Maasikas -Path $adm `
    -AccountPassword $pw -Enabled $true -ChangePasswordAtLogon $true
  Set-ADAccountControl $n -AccountNotDelegated $true
}

Add-ADGroupMember "Domain Admins"   -Members da.mari.maasikas
Add-ADGroupMember "Protected Users" -Members da.mari.maasikas
Add-ADGroupMember GG_SA_Adminid -Members sa.mari.maasikas
Add-ADGroupMember GG_WA_Adminid -Members wa.mari.maasikas
Add-ADGroupMember DL_Serverite_Adminid -Members GG_SA_Adminid
Add-ADGroupMember DL_Kohalikud_Adminid -Members GG_WA_Adminid
Add-ADGroupMember DL_LAPS_Lugejad      -Members GG_WA_Adminid
Remove-ADGroupMember DL_Kohalikud_Adminid -Members GG_IT -Confirm:$false
Remove-ADGroupMember DL_LAPS_Lugejad      -Members GG_IT -Confirm:$false
```

> **NB! Protected Users.** Rühma liikmele ei salvestata mandaate vahemällu: kui domeenikontroller pole kättesaadav, ei saa ta sisse logida. Kaugtöölaud toimib ainult nimega (Kerberos), mitte IP-aadressiga (NTLM). Sisseehitatud domeeni kontot **Administrator** sinna ära pane – see jääb hädaolukorra kontoks (*break glass*): väga pikk parool, hoitakse turvaliselt ja kasutatakse ainult siis, kui muu ei tööta.

**Kus kontod ja rühmad asuvad?** OU ei anna ega võta õigusi – õigused tulevad rühmaliikmesusest. Adminkontod pannakse vaikekonteinerisse `Users`, mitte OU-sse `Kasutajad`: helpdesk saab paroolide lähtestamise õiguse ainult OU-s `Kasutajad` (25.7), seega ei saa ta lähtestada adminkontode paroole. Samuti ei rakendu adminkontodele OU `Kasutajad` U_ GPO-d. Rühmade `Domain Admins` jt liikmeid kaitseb lisaks AD mehhanism *AdminSDHolder*, mis taastab nende objektide õigused iga tunni järel.

### 25.5 Samm 2: tööjaamade ja serverite administraatorid

**Tööjaamad (tase 2).** Peatüki 23 GPO `C_Kohalikud_Adminid` paneb igasse OU `Arvutid` arvutisse kohalikku rühma Administrators ainult `Domain Admins` ja `DL_Kohalikud_Adminid`. Nüüd on `DL_Kohalikud_Adminid` liige `GG_WA_Adminid`, seega on `wa.mari.maasikas` kõigi tööjaamade administraator. Tasemete mudelis ei pea `Domain Admins` tööjaamades administraator olema; selle võib `C_Kohalikud_Adminid` liikmete loetelust eemaldada, kui `wa` kontod toimivad.

**Serverid (tase 1).**

1. WIN11-02 jääb OU-sse `Arvutid` ja on rühma `DL_Tase1_Serverid` liige (samm 1). Taaskäivita WIN11-02, et arvuti saaks uue rühmaliikmesuse.
2. Loo GPO `C_Serverite_Adminid` ja lingi see OU-le `Arvutid`. Sisu on sama nagu peatüki 23 seades 21: *Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups → New → Local Group* → *Action* **Update**, *Group name* **Administrators (built-in)**, märgitud **Delete all member users** ja **Delete all member groups**, *Members*: `PERENIMI\DL_Serverite_Adminid`.
3. **Turvafilter:** GPMC → `C_Serverite_Adminid` → vahekaart *Scope* → *Security Filtering*: eemalda `Authenticated Users`, lisa `DL_Tase1_Serverid`. Vahekaardil *Delegation* lisa `Authenticated Users` õigusega **Read** (ilma selleta ei saa arvutid GPO-d lugeda).
4. **Lingi järjekord:** GPMC → OU `Arvutid` → vahekaart *Linked Group Policy Objects* → tõsta `C_Serverite_Adminid` noolega **Link Order 1** peale. Nii rakendub see WIN11-02-s pärast `C_Kohalikud_Adminid`-i ja selle *Delete all members* kirjutab tööjaamade administraatorid üle. WIN11-01-le see GPO turvafiltri tõttu ei rakendu. WIN11-02 saab edasi ka OU `Arvutid` teised GPO-d (`C_Turva_Baas`, `C_Turva_Kliendid`, `C_LAPS`).

### 25.6 Samm 3: piirangu-GPO-d (kes kuhu sisse ei logi)

Igale tasemele tehakse eraldi GPO. Kõik viis *Deny*-õigust asuvad kohas *Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → **User Rights Assignment***. Iga õiguse juures: topeltklikk → märgi **Define these policy settings** (1) → **Add User or Group...** (2) → *Browse...* → sisesta rühm → *Check Names* → OK → **OK** (3).

![Skeem · Deny log on locally: tasemete 0 ja 1 rühmad tööjaamade GPO-s](joonised/25-skeem-deny-logon.png)

**`C_Tase2_Piirangud`** – lingi OU-le `Arvutid`:

| Õigus | Rühmad |
| --- | --- |
| Deny access to this computer from the network | `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `GG_SA_Adminid`, **`Local account and member of Administrators group`** |
| Deny log on as a batch job | `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `GG_SA_Adminid` |
| Deny log on as a service | `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `GG_SA_Adminid` |
| Deny log on locally | `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `GG_SA_Adminid` |
| Deny log on through Remote Desktop Services | `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `GG_SA_Adminid`, **`Local account`** |

> **Miks on loetelus ka `Local account…`?** Kasutajaõigused **ei liitu** eri GPO-de vahel: kui kaks samale OU-le lingitud GPO-d määravad sama õiguse, kehtib ainult kõrgema prioriteediga GPO loetelu tervikuna. Peatüki 23 GPO `C_Turva_Kliendid` (seade 20) määrab samad kaks õigust kohalikele kontodele. Et kumbki seade kaotsi ei läheks, on kõik nimed ühes loetelus. Teine võimalus on teha seaded 20 ja 25 samas GPO-s.

**`C_Tase1_Piirangud`** – lingi OU-le `Arvutid`, turvafilter ja lingi järjekord nagu `C_Serverite_Adminid`-il (25.5, sammud 3–4): ainult `DL_Tase1_Serverid`, Link Order kõrgem kui `C_Tase2_Piirangud`-il. Kuna kasutajaõigused ei liitu, võidab WIN11-02-s `C_Tase1_Piirangud` loetelu tervikuna. Samad viis õigust, loetelus `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `GG_WA_Adminid` (ning võrgu ja RDP õiguse juures `Local account and member of Administrators group` / `Local account`).

**`C_Tase0_Piirangud`** – lingi OU-le `Domain Controllers`. **Ainult kaks õigust:**

| Õigus | Rühmad |
| --- | --- |
| Deny log on locally | `GG_SA_Adminid`, `GG_WA_Adminid` |
| Deny log on through Remote Desktop Services | `GG_SA_Adminid`, `GG_WA_Adminid` |

> **Väga oluline – domeenikontrolleritel ära keela võrgu kaudu sisselogimist.** Iga kasutaja ja arvuti loeb sisselogimisel domeenikontrolleri jagatud kaustast `SYSVOL` rühmapoliitikaid ja skripte. See on võrgu kaudu sisselogimine. Kui keelad selle rühmale, ei rakendu selle liikmetele enam GPO-d ega sisselogimisskriptid. Samuti ei tohi `C_Tase0_Piirangud` loetelus olla `Domain Admins` – siis ei pääse ükski domeeniadministraator domeenikontrollerisse.

Kõik kolm GPO-d PowerShellis (tühjad GPO-d ja lingid; õigused määratakse GUI-s):

```powershell
$lab = "DC=perenimi,DC=local"
New-GPO C_Tase2_Piirangud | New-GPLink -Target "OU=Arvutid,$lab"
New-GPO C_Tase1_Piirangud | New-GPLink -Target "OU=Arvutid,$lab" -Order 1
# Tase 1 GPO-d ainult rühmale DL_Tase1_Serverid (WIN11-02)
"C_Tase1_Piirangud","C_Serverite_Adminid" | ForEach-Object {
  Set-GPPermission -Name $_ -TargetName "Authenticated Users" -TargetType Group -PermissionLevel GpoRead -Replace
  Set-GPPermission -Name $_ -TargetName "DL_Tase1_Serverid"  -TargetType Group -PermissionLevel GpoApply
}
New-GPO C_Tase0_Piirangud | New-GPLink -Target "OU=Domain Controllers,DC=perenimi,DC=local"
```

### 25.7 Samm 4: delegeerimine AD-s

Tasemete administraatorid ei ole *Domain Admins* liikmed, seega peavad nad saama AD-s kitsad õigused oma töö tegemiseks.

***Variant A: GUI***

1. **Paroolid (tase 2).** `dsa.msc` → paremklikk `Kasutajad` → **Delegate Control...** → *Next* → *Add...* → `GG_WA_Adminid` → *Next* → märgi **Reset user passwords and force password change at next logon** (1) → **Next** (2) → *Finish*.

   ![Skeem · Delegation of Control Wizard: paroolide lähtestamine GG_WA_Adminid-le](joonised/25-skeem-delegeerimine.png)

2. **Tööjaamade objektid (tase 2).** Paremklikk `Arvutid` → **Delegate Control...** → `GG_WA_Adminid` → **Create a custom task to delegate** → *Only the following objects in the folder* → märgi **Computer objects** ning all **Create selected objects in this folder** ja **Delete selected objects in this folder** → *Next* → *Permissions*: **Full Control** → *Next* → *Finish*. Nüüd saab `wa` liita arvuteid domeeni otse sellesse OU-sse ja neid hallata.

> Serverite objektide haldust eraldi ei delegeerita, sest serverid ei asu eraldi OU-s. Laboris haldab WIN11-02 arvutiobjekti AD-s `da` konto.

***Variant B: PowerShell (`dsacls`)***

```powershell
$lab = "DC=perenimi,DC=local"
# Tase 2: paroolide lähtestamine, "muuda parooli järgmisel sisselogimisel", lukust vabastamine
dsacls "OU=Kasutajad,$lab" /I:S /G "PERENIMI\GG_WA_Adminid:CA;Reset Password;user" "PERENIMI\GG_WA_Adminid:WP;pwdLastSet;user" "PERENIMI\GG_WA_Adminid:WP;lockoutTime;user"
# Tase 2: tööjaamade objektide loomine, kustutamine ja haldus
dsacls "OU=Arvutid,$lab" /I:T /G "PERENIMI\GG_WA_Adminid:CCDC;computer"
dsacls "OU=Arvutid,$lab" /I:S /G "PERENIMI\GG_WA_Adminid:GA;;computer"
```

Kontroll: paremklikk OU → *Properties* → *Security* → *Advanced* näitab uusi kirjeid rühmadele `GG_WA_Adminid` ja `GG_SA_Adminid` (vahekaart *Security* on nähtav, kui ADUC-is on sisse lülitatud *View → Advanced Features*).

### 25.8 Samm 5: rakendamine

1. AD1-l ja AD2-l: `gpupdate /force`. WIN11-01 ja WIN11-02: `gpupdate /force` ja **taaskäivitus**.
2. Igas masinas: `gpresult /r /scope computer` → *Applied Group Policy Objects*:
   - AD1, AD2: `C_Tase0_Piirangud`;
   - WIN11-01: `C_Tase2_Piirangud`;
   - WIN11-02: `C_Tase1_Piirangud`, `C_Serverite_Adminid` (lisaks OU `Arvutid` teised GPO-d, ka `C_Tase2_Piirangud`; kasutajaõigustes on *Winning GPO* `C_Tase1_Piirangud`, vt `gpresult /h`).
3. Adminkonto peab enne esimest kasutamist parooli muutma: logi iga kontoga **oma taseme** masinasse (wa → WIN11-01, sa → WIN11-02, da → AD1) ja muuda parool.

### 25.9 Kuidas adminkontoga igapäevaselt töötada

- **Tase 2 (helpdesk).** Mari logib WIN11-01-sse oma tavakontoga. Haldusvahendi käivitab ta adminkontoga: *Shift + paremklikk* otseteel → **Run as different user** → `PERENIMI\wa.mari.maasikas`. Käsureal: `runas /user:PERENIMI\wa.mari.maasikas "mmc dsa.msc"`. ADUC ja GPMC jaoks paigalda tööjaamale RSAT: `Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0`. UAC-aknas, kui see küsib administraatorit, sisesta samuti `wa` konto.
- **Tase 1 (serverid).** `runas` WIN11-01-s `sa` kontoga **ei tööta** – see on lokaalne sisselogimine tööjaama ja `C_Tase2_Piirangud` keelab selle. Nii peabki olema: serveriadministraatori mandaadid ei tohi sattuda tööjaama. Serverit hallatakse serverisse endasse sisse logides või tootmises eraldi taseme 1 haldusserverilt.
- **Tase 0 (domeen).** Domeeni hallatakse ainult domeenikontrolleril või eraldi kaitstud haldusjaamast (*Privileged Access Workstation*, PAW), mis on ise tase 0. Laboris logib `da.mari.maasikas` otse AD1-sse.
- Ükski adminkonto ei loe e-posti ega sirvi veebi.

### 25.10 Kontroll

**Testimaatriks.** Proovi iga kontoga lokaalset sisselogimist igasse masinasse ja täida tabel.

| Konto | WIN11-01 (tase 2) | WIN11-02 (tase 1) | AD1 (tase 0) |
| --- | --- | --- | --- |
| `mari.maasikas` | logib sisse, ei ole administraator | logib sisse, ei ole administraator | keelatud (DC vaikimisi poliitika) |
| `wa.mari.maasikas` | **logib sisse, on administraator** | keelatud | keelatud |
| `sa.mari.maasikas` | keelatud | **logib sisse, on administraator** | keelatud |
| `da.mari.maasikas` | keelatud | keelatud | **logib sisse, domeeni administraator** |

Keelatud sisselogimisel näitab Windows teadet *The sign-in method you're trying to use isn't allowed*. Sihtmasina turvalogis on sündmus **4625**, *Failure Reason*: *The user has not been granted the requested logon type at this machine*, *Status* `0xC000015B`.

**Võrgu kaudu.** AD1-l `da` kontoga: `dir \\WIN11-01\C$` → *Logon failure: the user has not been granted the requested logon type at this computer*. WIN11-01-s `wa` kontoga (`runas`) sama käsk WIN11-01 enda vastu töötab.

**Kontrollskript AD1-l** (`da` kontoga):

```powershell
$lab = "DC=perenimi,DC=local"
# Adminkontod, nende rühmad ja delegeerimise keeld
Get-ADUser -Filter "SamAccountName -like '*a.mari.maasikas'" -SearchBase "CN=Users,$lab" -Properties MemberOf, AccountNotDelegated |
  Select-Object SamAccountName, AccountNotDelegated,
    @{ n = 'Rühmad'; e = { ($_.MemberOf | ForEach-Object { ($_ -split ',')[0] -replace 'CN=' }) -join ', ' } } |
  Format-Table -AutoSize
# Kes on Domain Admins ja Protected Users
Get-ADGroupMember "Domain Admins"   | Select-Object Name
Get-ADGroupMember "Protected Users" | Select-Object Name
# GPO lingid kolmel tasemel
"OU=Arvutid,$lab", "OU=Domain Controllers,DC=perenimi,DC=local" | ForEach-Object {
  (Get-GPInheritance $_).GpoLinks | Select-Object Target, DisplayName
}
```

**Kontrollskript igas masinas** (administraatorina): näitab, kellele *Deny*-õigused on määratud.

```powershell
$null = secedit /export /cfg "$env:TEMP\ura.inf" /areas USER_RIGHTS
$ura = Get-Content "$env:TEMP\ura.inf"
'SeDenyNetworkLogonRight', 'SeDenyBatchLogonRight', 'SeDenyServiceLogonRight',
'SeDenyInteractiveLogonRight', 'SeDenyRemoteInteractiveLogonRight' | ForEach-Object {
  $rida = $ura | Select-String "^$_\s*="
  $nimed = if ($rida) {
    ($rida.Line -replace '.*=\s*', '').Split(',') | ForEach-Object {
      $s = $_.Trim().TrimStart('*')
      try { (New-Object Security.Principal.SecurityIdentifier $s).Translate([Security.Principal.NTAccount]).Value } catch { $s }
    }
  } else { '(määramata)' }
  [pscustomobject]@{ Oigus = $_; Kellele = $nimed -join ', ' }
} | Format-Table -Wrap
Remove-Item "$env:TEMP\ura.inf"
```

### 25.11 Tõrkeotsing

| Sümptom | Põhjus ja lahendus |
| --- | --- |
| `wa` ei saa WIN11-01-s administraatoriks (UAC keeldub) | `GG_WA_Adminid` pole `DL_Kohalikud_Adminid` liige või `C_Kohalikud_Adminid` pole rakendunud. Kontrolli `Get-LocalGroupMember -SID S-1-5-32-544`. Kasutaja peab pärast rühma lisamist uuesti sisse logima. |
| `da` saab ikka WIN11-01-sse sisse | WIN11-01 pole taaskäivitatud või `C_Tase2_Piirangud` pole OU `Arvutid` all. `gpresult /h` → *User Rights Assignment*: kas *Winning GPO* on `C_Tase2_Piirangud`? |
| Peatüki 23 seade 20 lakkas töötamast | Kasutajaõigused ei liitu: kõrgema prioriteediga GPO loetelu võitis. Lisa `Local account…` kirjed samasse loetellu (25.6). |
| `sa` ei saa WIN11-02-s midagi teha | WIN11-02 pole rühmas `DL_Tase1_Serverid` (või pole pärast lisamist taaskäivitatud), `C_Serverite_Adminid` pole OU-le `Arvutid` lingitud või selle Link Order on madalam kui `C_Kohalikud_Adminid`-il. |
| `wa` ei saa parooli lähtestada | Delegeerimine pole tehtud OU-l, kus kasutaja asub, või kasutaja on `Domain Admins` liige (AdminSDHolder kaitse – nii peabki olema). |
| `da` ei saa AD1-sse RDP-ga | Protected Users: kasuta nime `ad1.perenimi.local`, mitte IP-aadressi. |
| Kõik on lukus | Taasta Proxmoxi hetktõmmis või logi AD1 konsooli sisseehitatud kontoga `Administrator` ja eemalda vigase GPO link. |

### 25.12 Kontrollküsimused

1. Miks ei tohi domeeniadministraator logida kasutaja tööjaama, isegi kui ta tahab ainult ühe probleemi kiiresti lahendada?
2. Milliseid viit sisselogimise viisi *Deny*-õigused katavad? Too iga kohta näide.
3. Miks keelatakse domeenikontrolleril tasemete 1 ja 2 administraatoritele ainult lokaalne ja RDP sisselogimine, aga mitte võrgu kaudu sisselogimine?
4. Kaks GPO-d on lingitud samale OU-le ja mõlemad määravad *Deny log on through Remote Desktop Services*. Mis tulemus on arvutis?
5. Miks ei saa serveriadministraator `runas`-iga oma tööjaamas serveri haldusvahendit käivitada? Kas see on viga või eesmärk?
6. Mida muudavad kontol rühm Protected Users ja märge *Account is sensitive and cannot be delegated*? Miks ei panda sisseehitatud kontot Administrator rühma Protected Users?
7. Kuidas on see peatükk seotud LAPS-iga (peatükk 24) ja kohalike administraatorite rühma haldusega (peatükk 23, seade 21)?

### Allikad

- Microsoft Learn: *Enterprise access model* (tasemete mudeli järeltulija) ja *Securing privileged access*.
- Microsoft Learn: *Appendix F: Securing Domain Admins Groups in Active Directory* – soovitatud *Deny*-õigused liikmesserveritel ja tööjaamadel.
- Microsoft Learn: *Protected Users Security Group*.
- Microsoft Learn: *Privileged Access Workstations*.
- Microsoft Learn: *User Rights Assignment* (Deny access to this computer from the network, Deny log on locally jt).

---

[← 24. Windows LAPS](24-windows-laps.md) · [Sisukord](../README.md) · [26. Tarkvara paigaldus GPO-ga →](26-tarkvara-paigaldus-gpo.md)
