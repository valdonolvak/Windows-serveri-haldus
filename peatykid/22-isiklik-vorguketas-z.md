## 22. Lisa: isiklik võrguketas Z: ühes juhendis

See peatükk on **iseseisev samm-sammuline juhend**: kõik vajalik on siin koos, ilma DFS-i ja kaustade ümbersuunamiseta. Tulemus: kui rühma `DL_Isiklik_Ketas` kuuluv kasutaja logib Windows 11 kliendis sisse, siis

1. kui CORE1-l pole kausta `F:\Kasutajad\<kasutajanimi>`, **luuakse see automaatselt**;
2. kaustale rakendub kohe **100 MB range kvoot**;
3. kaust kaardistatakse kasutajale võrgukettaks **`Z:`**, mille maht on Exploreris 100 MB;
4. kasutaja näeb ja avab ainult oma kausta.

> **NB!** Igas sammus on kaks samaväärset viisi: **A) GUI** ja **B) PowerShell**. Piisab ühest – kui teed GUI juhendi järgi, pole PowerShelli osa vaja (ja vastupidi). CORE1-l graafilist liidest pole, seega CORE1 GUI-sammud tehakse DC1-st.

> Kui oled teinud juba peatüki 15 (ketas `H:`), on sul sama kaust olemas. Siis ära kasuta mõlemat lahendust korraga, muidu saab kasutaja sama kausta kahe tähe alla.

> **Serverite nimed.** Selles peatükis on failiserver `CORE1` ja haldusserver `DC1` nagu peatükkides 8, 13 ja 15. Kui sinu laboris on masinad nimega `AD1`/`AD2` (peatükk 1), kasuta `CORE1` asemel oma failiserveri nime (Server Core, `AD2`) ja `DC1` asemel `AD1`.

### 22.1 Kuidas see töötab

| Osa | Kus | Mida teeb |
| --- | --- | --- |
| Jagamine `Kasutajad$` | CORE1, `F:\Kasutajad` | Peidetud jagamine, mille kaudu kliendid kausta näevad |
| NTFS-õigused | `F:\Kasutajad` | Rühma liige võib luua **oma** alamkausta, kuid ei saa avada teiste omi (CREATOR OWNER + „This folder only“) |
| FSRM automaatkvoot | `F:\Kasutajad` | Iga uus alamkaust saab kohe malli „Kasutaja 100 MB“ |
| Arvuti-GPO `C_Sisselogimine` | OU Arvutid | Arvuti ootab sisselogimisel võrku ja käivitab sisselogimisskripti viivituseta |
| Kasutaja-GPO `U_Isiklik_Ketas_Z` | OU Kasutajad, turvafilter `DL_Isiklik_Ketas` | Sisselogimisskript loob puuduva kausta ja kaardistab selle `Z:`-ks |

**Miks sisselogimisskript, mitte ainult GPP Drive Maps?** Rühmapoliitika laiendused töötavad kindlas järjekorras ja *Drive Maps* töötab enne *Folders* üksust. Kui kausta veel pole, ebaõnnestub esimesel sisselogimisel kaardistamine ja `Z:` ilmub alles järgmisel korral. Peatükis 15 loob kausta enne kaardistamist kaustade ümbersuunamine, siin teeb seda skript, mis loob kausta ja kaardistab ketta üksäranis õiges järjekorras.

### 22.2 Eeldused

- Domeen `perenimi.local`, DC1 ja CORE1 töötavad (peatükk 5), OU-d `Labor → Kasutajad`, `Arvutid`, `Ryhmad` on olemas.
- CORE1-l on andmeketas `F:` (peatükk 3.6).
- Windows 11 klient on domeenis ja asub OU-s `Arvutid`; testkasutaja asub OU-s `Kasutajad`.

### 22.3 Samm 1: failiserveri ja FSRM-i roll CORE1-le

**Variant A: GUI**

1. DC1 *Server Manager → Manage → Add Roles and Features* → *Role-based or feature-based installation* → server **CORE1**.
2. *Server Roles → File and Storage Services → File and iSCSI Services* → märgi **File Server** ja **File Server Resource Manager** → *Add Features* → *Install*.
3. FSRM-i konsool DC1-le: *Add Roles and Features* → server **DC1** → *Features → Remote Server Administration Tools → Role Administration Tools → File Services Tools* → **File Server Resource Manager Tools** → *Install*.

**Variant B: PowerShell**

```powershell
Invoke-Command -ComputerName CORE1 -ScriptBlock {
  Install-WindowsFeature FS-FileServer, FS-Resource-Manager -IncludeManagementTools
}
Install-WindowsFeature RSAT-FSRM-Mgmt     # DC1-l: fsrm.msc
```

### 22.4 Samm 2: turvarühm

**Variant A: GUI**

1. DC1: `dsa.msc` → paremklikk `Labor → Ryhmad` → *New → Group* → `DL_Isiklik_Ketas`, **Domain local**, **Security** → OK.
2. Topeltklikk rühmal → *Members → Add...* → globaalrühmad `GG_IT; GG_Raamatupidamine; GG_Myyk` (või testiks üks kasutaja) → *Check Names* → OK.

**Variant B: PowerShell**

```powershell
New-ADGroup -Name DL_Isiklik_Ketas -GroupScope DomainLocal -GroupCategory Security `
  -Path "OU=Ryhmad,OU=Labor,DC=perenimi,DC=local" -Description "Isiklik võrguketas Z:"
Add-ADGroupMember DL_Isiklik_Ketas -Members GG_IT, GG_Raamatupidamine, GG_Myyk
```

Rühma liikmesus jõustub kasutaja **järgmisel sisselogimisel**.

> **Kus rühm asub ja kes võivad olla liikmed?** Rühma asukoht AD-s (OU) ei mõjuta, kellele see kehtib – loeb ainult **liikmesus**. Loo rühm OU-sse `Ryhmad`, kus on kõik rühmad koos. Domeenilokaalse rühma liikmeteks võivad olla kasutajad ja globaalrühmad **mis tahes OU-st** (nt `Kasutajad → Õpilased` ja `Kasutajad → Õpetajad`). GPO seevastu lingitakse kasutajate OU-le `Kasutajad` ja see päritakse automaatselt alam-OU-desse `Õpilased` ja `Õpetajad` (kui neil pole *Block Inheritance*). Kontroll: GPMC-s vali alam-OU → vahekaart *Group Policy Inheritance* – `U_Isiklik_Ketas_Z` peab seal olema. Eri kvoodid õpilastele ja õpetajatele: vt 22.12.

### 22.5 Samm 3: kaust ja jagamine `Kasutajad$`

**Variant A: GUI**

1. DC1 *Server Manager → File and Storage Services → Shares → TASKS → New Share...* → **SMB Share – Quick**.
2. *Server*: CORE1, **Type a custom path** `F:\Kasutajad` (kausta puudumisel loob viisard selle).
3. *Share name*: `Kasutajad$` (lõpus `$` = peidetud jagamine).
4. *Other Settings*: märgi **Enable access-based enumeration**.
5. *Permissions → Customize permissions... →* vahekaart *Share*: eemalda *Everyone*, lisa **Authenticated Users: Full Control** (tegeliku ligipääsu piiravad NTFS-õigused) → OK → *Create*.

![Skeem · New Share Wizard: Kasutajad$](joonised/22-skeem-jagamine.png)

*Skeem · New Share Wizard: Kasutajad$*

**Variant B: PowerShell**

```powershell
Invoke-Command -ComputerName CORE1 -ScriptBlock {
  New-Item F:\Kasutajad -ItemType Directory -Force | Out-Null
  New-SmbShare -Name 'Kasutajad$' -Path F:\Kasutajad -FullAccess 'Authenticated Users' -FolderEnumerationMode AccessBased
}
```

### 22.6 Samm 4: juurkausta NTFS-õigused

| Kellele | Õigus | Kehtib |
| --- | --- | --- |
| SYSTEM | Full control | See kaust, alamkaustad ja failid |
| PERENIMI\\Domain Admins | Full control | See kaust, alamkaustad ja failid |
| CREATOR OWNER | Full control | **Ainult alamkaustad ja failid** |
| PERENIMI\\DL\_Isiklik\_Ketas | Traverse folder, List folder / read data, Read attributes, Create folders / append data | **Ainult see kaust** |

Need õigused lubavad sisselogimisskriptil (22.9) kasutaja esimesel sisselogimisel tema kausta **automaatselt luua**. Skript töötab kasutaja nimel, seega saab loodud kausta omanikuks see kasutaja ja CREATOR OWNER annab talle sellele kaustale täieliku õiguse. Teiste kasutajate kaustadele tal õigust pole ja ABE peidab need ka nimekirjast. Kasutaja ise ega administraator ei pea kausta käsitsi looma.

**Variant A: GUI**

1. DC1 File Exploreris ava `\\CORE1\F$` → paremklikk `Kasutajad` → *Properties → Security → Advanced*.
2. **Disable inheritance** → **Remove all inherited permissions from this object**.
3. *Add* → *Select a principal* `SYSTEM` → **Full control**, *Applies to*: *This folder, subfolders and files* → OK.
4. *Add* → `Domain Admins` → **Full control**, *This folder, subfolders and files* → OK.
5. *Add* → `CREATOR OWNER` → **Full control**, *Applies to*: **Subfolders and files only** → OK.
6. *Add* → `DL_Isiklik_Ketas` → *Applies to*: **This folder only** → *Show advanced permissions* → jäta märgituks ainult **Traverse folder / execute file**, **List folder / read data**, **Read attributes**, **Create folders / append data** → OK.
7. *Apply* → OK. Kontroll: aknas on täpselt neli kirjet, *Inherited from* = None (vt skeemid peatükis 15.3).

![Skeem · NTFS: Permission Entry, DL_Isiklik_Ketas](joonised/22-skeem-ntfs-ryhm.png)

*Skeem · NTFS: Permission Entry, DL_Isiklik_Ketas*

**Variant B: PowerShell (icacls)**

```powershell
Invoke-Command -ComputerName CORE1 -ScriptBlock {
  icacls F:\Kasutajad /inheritance:r
  icacls F:\Kasutajad /grant:r "SYSTEM:(OI)(CI)F" "PERENIMI\Domain Admins:(OI)(CI)F" "CREATOR OWNER:(OI)(CI)(IO)F"
  icacls F:\Kasutajad /grant "PERENIMI\DL_Isiklik_Ketas:(RD,AD,X,RA)"
  icacls F:\Kasutajad
}
```

### 22.7 Samm 5: 100 MB automaatkvoot

**Variant A: GUI**

1. DC1: *Tools → File Server Resource Manager* → paremklikk *File Server Resource Manager (Local)* → **Connect to Another Computer** → `CORE1`.
2. *Quota Management → Quota Templates* → paremklikk **Create Quota Template...** → *Template name* `Kasutaja 100 MB`, *Limit* **100 MB**, **Hard quota** → soovi korral *Add...* lävi 85% (*Event Log → Send warning to event log*) → OK.
3. *Quota Management → Quotas* → paremklikk **Create Quota...** → *Quota path* `F:\Kasutajad` → **Auto apply template and create quotas on existing and new subfolders** → *Derive properties from this quota template*: `Kasutaja 100 MB` → *Create* (vt skeem peatükis 13.4).

![Skeem · FSRM: Create Quota (automaatkvoot)](joonised/13-skeem-fsrm-kvoot.png)

*Skeem · FSRM: Create Quota (automaatkvoot)*

**Variant B: PowerShell**

```powershell
Invoke-Command -ComputerName CORE1 -ScriptBlock {
  $hoiatus = New-FsrmAction -Type Event -EventType Warning -Body "[Source Io Owner] on täitnud [Quota Used Percent]% kvoodist: [Quota Path]"
  $t85 = New-FsrmQuotaThreshold -Percentage 85 -Action $hoiatus
  New-FsrmQuotaTemplate -Name "Kasutaja 100 MB" -Size 100MB -Threshold $t85
  New-FsrmAutoQuota -Path F:\Kasutajad -Template "Kasutaja 100 MB"
}
```

### 22.8 Samm 6: arvuti-GPO `C_Sisselogimine`

Kaks seadet: arvuti ootab sisselogimisel võrku (muidu ei pruugi GPO esimesel korral rakenduda) ja sisselogimisskript käivitub kohe. Windows käivitab sisselogimisskripte vaikimisi **5-minutilise viivitusega**, mis tuleb nulliks seada. Kui peatüki 15 GPO `C_Oota_Vorku` on olemas, lisa teine seade sinna.

**Variant A: GUI**

1. DC1: `gpmc.msc` → *perenimi.local → Group Policy Objects* → *New* → `C_Sisselogimine` → paremklikk → **Edit**.
2. *Computer Configuration → Policies → Administrative Templates → System → Logon* → **Always wait for the network at computer startup and logon** → *Enabled*.
3. *Computer Configuration → Policies → Administrative Templates → System → Group Policy* → **Configure Logon Script Delay** → *Enabled*, *minutes* **0**.
4. Sulge redaktor → paremklikk OU-l `Labor → Arvutid` → **Link an Existing GPO...** → `C_Sisselogimine`.

![Skeem · GPO: Configure Logon Script Delay](joonised/22-skeem-skripti-viivitus.png)

*Skeem · GPO: Configure Logon Script Delay*

**Variant B: PowerShell**

```powershell
New-GPO -Name C_Sisselogimine | New-GPLink -Target "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
Set-GPRegistryValue -Name C_Sisselogimine -Key "HKLM\Software\Policies\Microsoft\Windows NT\CurrentVersion\Winlogon" `
  -ValueName SyncForegroundPolicy -Type DWord -Value 1
Set-GPRegistryValue -Name C_Sisselogimine -Key "HKLM\Software\Policies\Microsoft\Windows\System" `
  -ValueName EnableLogonScriptDelay -Type DWord -Value 1
Set-GPRegistryValue -Name C_Sisselogimine -Key "HKLM\Software\Policies\Microsoft\Windows\System" `
  -ValueName AsyncScriptDelay -Type DWord -Value 0
```

### 22.9 Samm 7: kasutaja-GPO `U_Isiklik_Ketas_Z` ja skript

Skript `Isiklik_Z.cmd` (salvesta Notepadis, *Save as type: All Files*, kodeering ANSI):

```bat
@echo off
rem Isiklik võrguketas Z: – loob puuduva kausta ja kaardistab selle
set "JUUR=\\core1.perenimi.local\Kasutajad$"
if not exist "%JUUR%\%USERNAME%\" mkdir "%JUUR%\%USERNAME%"
net use Z: /delete /y >nul 2>&1
net use Z: "%JUUR%\%USERNAME%" /persistent:no
```

Kasutaja ei pea ise midagi tegema: skript käivitub **automaatselt igal sisselogimisel**. Kui kasutaja logib domeeni esimest korda ja kausta `F:\Kasutajad\<kasutajanimi>` veel pole, loob skript selle; järgmistel kordadel on kaust olemas ja skript ainult kaardistab `Z:`. Skript töötab sisse loginud kasutaja nimel (tema õigustega), seetõttu saab loodud kausta omanikuks see kasutaja ja CREATOR OWNER reegel annab talle kaustale täisõiguse. FSRM märkab uue kausta ja paneb sellele kohe 100 MB kvoodi.

**Variant A: GUI**

1. `gpmc.msc` → *Group Policy Objects* → *New* → `U_Isiklik_Ketas_Z` → paremklikk → **Edit**.
2. *User Configuration → Policies → Windows Settings → Scripts (Logon/Logoff)* → topeltklikk **Logon** → **Show Files...** → avanevasse SYSVOL-i kausta kopeeri `Isiklik_Z.cmd` → sulge kaust.
3. Samas aknas **Add...** → *Browse...* → vali `Isiklik_Z.cmd` → OK → OK. Sulge redaktor.
4. **Turvafilter:** vali GPO → vahekaart *Scope* → *Security Filtering*: eemalda *Authenticated Users* → *Add...* `DL_Isiklik_Ketas`.
5. Vahekaart **Delegation** → *Add...* → `Authenticated Users` → **Read** (MS16-072 järel loeb kasutaja GPO-d arvutikonto kaudu; ilma selleta ei rakendu GPO kellelegi).
6. Paremklikk OU-l `Labor → Kasutajad` → **Link an Existing GPO...** → `U_Isiklik_Ketas_Z`.

![Skeem · GPO: Logon Properties (skript)](joonised/22-skeem-logon-skript.png)

*Skeem · GPO: Logon Properties (skript)*

![Skeem · GPMC: Scope ja turvafilter](joonised/22-skeem-turvafilter.png)

*Skeem · GPMC: Scope ja turvafilter*

**Variant B: PowerShell**

```powershell
$gpo = New-GPO -Name U_Isiklik_Ketas_Z
$gpo | New-GPLink -Target "OU=Kasutajad,OU=Labor,DC=perenimi,DC=local"
# Skript GPO kausta SYSVOL-is
$kaust = "\\perenimi.local\SYSVOL\perenimi.local\Policies\{$($gpo.Id)}\User\Scripts\Logon"
New-Item $kaust -ItemType Directory -Force | Out-Null
Copy-Item C:\Install\Isiklik_Z.cmd $kaust
# Turvafilter: Authenticated Users ainult Read, rühm Apply
Set-GPPermission -Name U_Isiklik_Ketas_Z -TargetName "Authenticated Users" -TargetType Group -PermissionLevel GpoRead -Replace
Set-GPPermission -Name U_Isiklik_Ketas_Z -TargetName "DL_Isiklik_Ketas" -TargetType Group -PermissionLevel GpoApply
```

Skripti **registreerimine** GPO-s (samm 3 GUI-s) on lihtsaim teha GPMC-s: PowerShelli moodulil sisselogimisskripti lisamise käsku pole.

### 22.10 Kontroll

1. Kliendil (administraatorina): `gpupdate /force` ja **taaskäivita** (arvuti-GPO).
2. Logi sisse rühma liikmena, kes pole varem sisse loginud. Mõne sekundi jooksul ilmub Exploreris **`Z:`**; selle omadustes on maht **100 MB**.
3. Kliendil: `whoami /groups | findstr DL_Isiklik_Ketas` (rühm tokenis), `gpresult /r` (*Applied GPOs*: `U_Isiklik_Ketas_Z`), `net use` (`Z:` → `\\core1.perenimi.local\Kasutajad$\<nimi>`).
4. CORE1-l: `Get-FsrmQuota -Path F:\Kasutajad\*` näitab uut kausta 100 MB piiranguga.
5. Kopeeri `Z:`-le üle 100 MB faile – kopeerimine katkeb teatega, et ruumi pole.
6. Ava `\\core1.perenimi.local\Kasutajad$` – näha on ainult oma kaust; teise kasutaja kaust annab *Access denied*.
7. Logi sisse kasutajana, kes **ei** kuulu rühma: `Z:` ei teki ja `gpresult /r` näitab GPO-d *Denied GPOs* all (*Security Filtering*).

![Skeem · Tulemus: Z: ketas Exploreris](joonised/22-skeem-tulemus-z.png)

*Skeem · Tulemus: Z: ketas Exploreris*

### 22.11 Tõrkeotsing

| Sümptom | Põhjus ja lahendus |
| --- | --- |
| `Z:` tekib alles \~5 minuti pärast | *Configure Logon Script Delay* puudub või arvuti pole pärast `C_Sisselogimine` loomist taaskäivitunud |
| `Z:` ei teki üldse | Kasutaja pole rühmas (või pole pärast lisamist uuesti sisse loginud); *Delegation* all puudub *Authenticated Users: Read*; GPO pole lingitud kasutaja OU-le |
| Skript käivitub, kuid kausta ei teki (*Access is denied*) | Juurkaustal puudub rühmale „Create folders / append data“ (22.6) või jagamisõigus |
| Kasutaja näeb teiste kaustu | Rühma õigus pole „This folder only“ või pärimine on sees; ABE väljas |
| `Z:` maht pole 100 MB | Automaatkvoot puudub või on vale teega (peab olema `F:\Kasutajad`, mitte kasutaja kaust). Loo see 22.7 järgi – automaatkvoot rakendub ka juba olemasolevatele alamkaustadele. Kontroll: `Get-FsrmAutoQuota` |
| Skript ei käivitu üldse | Fail pole GPO *Logon* kaustas või pole *Add...* kaudu registreeritud; vaata kliendil `gpresult /h C:\gp.html` → *Scripts* |

**Kontrollküsimused:** miks kasutatakse siin skripti, mitte ainult GPP *Drive Maps*-i? Mis tagab, et kasutaja ei näe teiste kaustu? Miks on GPO vahekaardil *Delegation* vaja *Authenticated Users: Read* õigust?

### 22.12 Lisavõimalus: õpilased 100 MB, õpetajad 200 MB

FSRM-i kvoot on seotud **kaustaga**, mitte kasutaja ega rühmaga. Seetõttu ei saa üks automaatkvoot anda eri rühmadele eri mahtu. Lahendus: kaks juurkausta, kummalgi oma automaatkvoot, ja skript valib kasutaja rühma järgi õige juurkausta.

| Kaust | Kes saab sinna oma kausta luua | Automaatkvoot |
| --- | --- | --- |
| `F:\Kasutajad` | mitte keegi (ainult läbimine) | puudub |
| `F:\Kasutajad\Opilased` | `DL_Isiklik_Opilased` | mall „Opilane 100 MB“ |
| `F:\Kasutajad\Opetajad` | `DL_Isiklik_Opetajad` | mall „Opetaja 200 MB“ |

Rühmad (AGDLP): kasutajad on globaalrühmades `GG_Opilased` ja `GG_Opetajad` (kasutajad võivad asuda OU-des `Õpilased` ja `Õpetajad`), need on vastavalt rühmades `DL_Isiklik_Opilased` ja `DL_Isiklik_Opetajad`, ning mõlemad DL-rühmad on rühma `DL_Isiklik_Ketas` liikmed. Nii jääb GPO turvafilter (22.9) samaks.

> **NB!** Kui oled 22.7 järgi juba teinud automaatkvoodi kaustale `F:\Kasutajad`, eemalda see **enne** alamkaustade loomist. Muidu saaks kaust `Opilased` ise 100 MB kvoodi, mis oleks kõigi õpilaste peale kokku. Kui seal on juba kasutajakaustu, tõsta need õigesse alamkausta.

**Variant A: GUI**

1. **Rühmad:** `dsa.msc` → `Labor → Ryhmad` → *New → Group*: `GG_Opilased` ja `GG_Opetajad` (**Global**, Security; kui neid veel pole) ning `DL_Isiklik_Opilased` ja `DL_Isiklik_Opetajad` (**Domain local**, Security). Liikmed (*Members → Add...*): `GG_Opilased` ← õpilased; `GG_Opetajad` ← õpetajad; `DL_Isiklik_Opilased` ← `GG_Opilased`; `DL_Isiklik_Opetajad` ← `GG_Opetajad`; `DL_Isiklik_Ketas` ← `DL_Isiklik_Opilased`, `DL_Isiklik_Opetajad`.
2. **Vana automaatkvoot maha:** `fsrm.msc` (CORE1) → *Quotas* → paremklikk `F:\Kasutajad` automaatkvoodil → **Delete**.
3. **Kaustad:** `\\CORE1\F$\Kasutajad` alla loo kaustad `Opilased` ja `Opetajad`.
4. **Juurkausta õigus:** `F:\Kasutajad` → *Security → Advanced* → kirje `DL_Isiklik_Ketas` → *Edit* → eemalda linnuke **Create folders / append data** (jäävad Traverse, List folder, Read attributes) → OK.
5. **Alamkaustade õigused:** `Opilased` → *Security → Advanced → Add* → `DL_Isiklik_Opilased` → *Applies to*: **This folder only** → *Show advanced permissions*: **Traverse folder**, **List folder / read data**, **Read attributes**, **Create folders / append data** → OK. Sama kaustal `Opetajad` rühmaga `DL_Isiklik_Opetajad`. SYSTEM, Domain Admins ja CREATOR OWNER päranduvad juurkaustast.
6. **Kvoodimallid:** *Quota Templates* → *Create Quota Template*: `Opilane 100 MB` (100 MB, Hard) ja `Opetaja 200 MB` (200 MB, Hard).
7. **Automaatkvoodid:** *Quotas → Create Quota* → `F:\Kasutajad\Opilased` → **Auto apply template...** → `Opilane 100 MB` → *Create*; sama `F:\Kasutajad\Opetajad` → `Opetaja 200 MB`.
8. **Skript:** asenda GPO `U_Isiklik_Ketas_Z` kaustas (*Logon → Show Files...*) fail `Isiklik_Z.cmd` allpool oleva uue versiooniga. GPO-s endas midagi muuta pole vaja.

**Variant B: PowerShell**

```powershell
# Rühmad
$ou = "OU=Ryhmad,OU=Labor,DC=perenimi,DC=local"
"GG_Opilased","GG_Opetajad" | ForEach-Object { New-ADGroup $_ -GroupScope Global -GroupCategory Security -Path $ou }
"DL_Isiklik_Opilased","DL_Isiklik_Opetajad" | ForEach-Object { New-ADGroup $_ -GroupScope DomainLocal -GroupCategory Security -Path $ou }
Add-ADGroupMember DL_Isiklik_Opilased -Members GG_Opilased
Add-ADGroupMember DL_Isiklik_Opetajad -Members GG_Opetajad
Add-ADGroupMember DL_Isiklik_Ketas    -Members DL_Isiklik_Opilased, DL_Isiklik_Opetajad
# Kasutajad globaalrühmadesse otse OU-de järgi
Get-ADUser -SearchBase "OU=Õpilased,OU=Kasutajad,OU=Labor,DC=perenimi,DC=local" -Filter * | ForEach-Object { Add-ADGroupMember GG_Opilased -Members $_ }
Get-ADUser -SearchBase "OU=Õpetajad,OU=Kasutajad,OU=Labor,DC=perenimi,DC=local" -Filter * | ForEach-Object { Add-ADGroupMember GG_Opetajad -Members $_ }

# CORE1: kvoodid, kaustad ja õigused
Invoke-Command -ComputerName CORE1 -ScriptBlock {
  Remove-FsrmAutoQuota -Path F:\Kasutajad -Confirm:$false -ErrorAction SilentlyContinue
  New-Item F:\Kasutajad\Opilased, F:\Kasutajad\Opetajad -ItemType Directory -Force | Out-Null
  icacls F:\Kasutajad /remove:g "PERENIMI\DL_Isiklik_Ketas"
  icacls F:\Kasutajad /grant "PERENIMI\DL_Isiklik_Ketas:(RD,X,RA)"
  icacls F:\Kasutajad\Opilased /grant "PERENIMI\DL_Isiklik_Opilased:(RD,AD,X,RA)"
  icacls F:\Kasutajad\Opetajad /grant "PERENIMI\DL_Isiklik_Opetajad:(RD,AD,X,RA)"
  New-FsrmQuotaTemplate -Name "Opilane 100 MB" -Size 100MB
  New-FsrmQuotaTemplate -Name "Opetaja 200 MB" -Size 200MB
  New-FsrmAutoQuota -Path F:\Kasutajad\Opilased -Template "Opilane 100 MB"
  New-FsrmAutoQuota -Path F:\Kasutajad\Opetajad -Template "Opetaja 200 MB"
}
```

OU nimes on täpitäht (`Õpilased`). Kui sinu OU on nimega `Opilased`, muuda `-SearchBase` vastavalt.

**Uus skript `Isiklik_Z.cmd`** (asendab 22.9 versiooni):

```bat
@echo off
rem Isiklik võrguketas Z: – õpilased 100 MB, õpetajad 200 MB
set "JUUR=\\core1.perenimi.local\Kasutajad$"
set "ALAM=Opilased"
whoami /groups | find /i "DL_Isiklik_Opetajad" >nul && set "ALAM=Opetajad"
set "KAUST=%JUUR%\%ALAM%\%USERNAME%"
if not exist "%KAUST%\" mkdir "%KAUST%"
net use Z: /delete /y >nul 2>&1
net use Z: "%KAUST%" /persistent:no
```

`whoami /groups` näitab ka pesastatud rühmi, seega leiab skript rühma `DL_Isiklik_Opetajad` ka siis, kui kasutaja on sinna lisatud `GG_Opetajad` kaudu. Kui kasutaja on mõlemas rühmas, saab ta õpetaja kausta (200 MB).

**Kontroll:** logi sisse õpilasena – `Z:` maht on 100 MB ja kaust tekib `F:\Kasutajad\Opilased` alla; õpetajana – 200 MB ja `F:\Kasutajad\Opetajad` alla. CORE1-l: `Get-FsrmQuota -Path F:\Kasutajad\Opilased\*` ja `Get-FsrmQuota -Path F:\Kasutajad\Opetajad\*`. Õpilane ei näe kausta `Opetajad` sisu (ABE peidab kausta, millele tal õigust pole).

---

[← 21. WiFi ja 802.1X: NPS ja RADIUS](21-wifi-8021x-nps.md) · [Sisukord](../README.md) · [Osa II allikad →](22-osa-2-allikad.md)
