## 24. Windows LAPS: seadistus ja samm-sammuline juhend

**Windows LAPS** (*Local Administrator Password Solution*) haldab igas domeeniarvutis **kohaliku administraatori parooli**: teeb selle pikaks ja juhuslikuks, igas arvutis erinevaks, vahetab seda regulaarselt ja varundab Active Directorysse. Parooli saavad vaadata ainult volitatud administraatorid. Windows LAPS on Windows 11-sse ja Windows Server 2022-sse sisse ehitatud (2023. aasta aprilli kumulatiivsest uuendusest alates) – eraldi tarkvara pole vaja paigaldada.

**Miks see oluline on:** kui kõigis arvutites on sama kohaliku administraatori parool, piisab ühe arvuti murdmisest, et parooli (või selle räsi, *pass-the-hash*) abil pääseda kõigisse teistesse. LAPS katkestab selle ahela: iga arvuti parool on erinev ja kehtib piiratud aja.

> **NB!** Igas sammus on võimalusel kaks viisi: **A) GUI** ja **B) PowerShell**. Piisab ühest. Skeemi laiendamine ja AD-õigused tehakse ainult PowerShelliga (GUI-d selleks pole).

> Kui tegid peatüki 23 laboris juba seade 19 (LAPS), on sul põhiseadistus olemas. See peatükk lisab krüpteerimise, lugejate rühma, paroolide ajaloo, kasutusjärgse vahetuse, DSRM-i ja auditi.

> LAPS kaitseb sisseehitatud administraatori **parooli**. Seda, **kes üldse** on arvutis administraator, saab keskselt piirata peatüki 23 lisaseadega 21 ([kohalike administraatorite rühma haldus](23-turvalisuse-gpo-labor.md)). Need kaks täiendavad teineteist.

**Toimimisloogika ühe pildiga**

![LAPS: arvuti haldab oma admini parooli ise, AD hoiab krüpteeritud koopiat](joonised/24-tooskeem.png)

Mida joonis näitab (numbrid nagu joonisel):

1. **GPO annab reeglid.** AD1-l loodud rühmapoliitika `C_LAPS` ütleb arvutile: parooli haldab LAPS, varunda see AD-sse, pikkus 15 märki, kehtib 30 päeva, lahti krüpteerida tohib rühm `DL_LAPS_Lugejad`.
2. **Arvuti loob parooli ise.** Parooli ei mõtle välja administraator – WIN11-01 teenus (*SYSTEM*) genereerib juhusliku parooli. Seetõttu on igas arvutis erinev parool ja keegi ei pea seda teadma.
3. **Parool läheb krüpteeritult AD-sse.** Arvuti kirjutab parooli **oma** arvutiobjekti atribuuti `msLAPS-EncryptedPassword` (selleks on tal OU-l iseõigus). Koos sellega salvestatakse aegumisaeg ja eelmiste paroolide ajalugu.
4. **Alles siis muudetakse kohaliku konto parool.** Järjekord on oluline: kui AD-sse kirjutamine ebaõnnestub, jääb vana parool kehtima – parool ei lähe kunagi „kaotsi“.
5. **Admin loeb parooli AD-st.** Helpdesk (rühma `DL_LAPS_Lugejad` liige) avab ADUC-is arvuti omadustest vahekaardi **LAPS** või kasutab `Get-LapsADPassword`. AD kontrollib lugemisõigust ja parool dekrüpteeritakse ainult volitatud rühmale.
6. **Kasutamine → uus parool.** Kui parooliga logitakse sisse (`.\Administrator`), vahetab LAPS selle 8 tunni pärast ise ära – nähtud parool muutub kasutuks.

Põhimõte lühidalt: **iga arvuti on oma parooli peremees, AD on seif ja rühm `DL_LAPS_Lugejad` on seifi võti.** Sammud 2–4 korduvad iga 30 päeva järel automaatselt; arvuti kontrollib parooli vanust iga rühmapoliitika värskendusega (~90 min).

### 24.1 Mõisted

| Termin | Selgitus |
| --- | --- |
| Windows LAPS | Windowsi sisseehitatud LAPS (2023+). Asendab vana eraldi paigaldatavat **Microsoft LAPS**-i (*legacy LAPS*, AdmPwd). Ära kasuta mõlemat samale kontole. |
| Hallatav konto (*managed account*) | Kohalik konto, mille parooli LAPS haldab. Vaikimisi sisseehitatud **Administrator** (RID 500), soovi korral muu konto. |
| `msLAPS-Password` / `msLAPS-EncryptedPassword` | Arvutiobjekti atribuudid AD-s, kuhu parool salvestatakse (avatekstina või krüpteeritult). Lisanduvad skeemi laiendamisel. |
| Parooli krüpteerimine | Parool salvestatakse AD-sse krüpteeritult; dekrüpteerida saab ainult volitatud rühm. Nõuab **domeeni funktsionaaltaset 2016** või uuemat. |
| Volitatud dekrüpteerijad (*authorized password decryptors*) | Rühm, kes saab krüpteeritud parooli lahti teha. Vaikimisi *Domain Admins*. |
| Paroolide ajalugu | Eelmiste paroolide krüpteeritud koopiad (nt varukoopiast taastatud arvuti jaoks). Ainult koos krüpteerimisega. |
| Autentimisjärgsed toimingud (*post-authentication actions*) | Kui keegi on LAPS-i parooliga sisse loginud, vahetatakse parool pärast ooteaega ise ära (ja vajadusel logitakse konto välja). |
| DSRM-i parool | Domeenikontrolleri taasterežiimi administraatori parool. Windows LAPS saab ka seda hallata ja AD-sse varundada. |
| Iseõigus (*self permission*) | Õigus, millega arvuti kirjutab oma parooli oma AD-objekti. Antakse OU-le. |

### 24.2 Kuidas see töötab

(Sama loogika tekstina; vt ka joonist peatüki alguses.)

1. Rühmapoliitika (`C_LAPS`) ütleb arvutile, et parooli haldab LAPS ja see varundatakse AD-sse.
2. Arvuti (*SYSTEM*) genereerib uue juhusliku parooli, kirjutab selle **krüpteeritult oma AD-objekti** ja alles siis muudab kohaliku konto parooli.
3. LAPS kontrollib iga rühmapoliitika värskendamise ajal (~90 min) parooli vanust; kui see on aegumas, korratakse sammu 2.
4. Administraator vaatab parooli ADUC-i vahekaardilt **LAPS** või käsuga `Get-LapsADPassword` – ainult siis, kui ta kuulub volitatud rühma.
5. Kui parooliga on sisse logitud, vahetab LAPS selle pärast ooteaega uuesti (vana parool muutub kasutuks).

### 24.3 Eeldused

- AD1 ja AD2 on Windows Server 2022 domeenikontrollerid, uuendatud (vähemalt 2023. aasta aprilli kumulatiivne uuendus). Kontroll: `Get-Command -Module LAPS` näitab käske.
- Domeeni funktsionaaltase vähemalt **2016** (Server 2022 DC-de paigaldusel peatükis 5 valiti `WinThreshold` = 2016). Kontroll: `(Get-ADDomain).DomainMode` → `Windows2016Domain`.
- WIN11-01 ja WIN11-02 on uuendatud ja asuvad OU-s `Labor → Arvutid`.
- Skeemi laiendamiseks: konto rühmas **Schema Admins** (vaikimisi domeeni Administrator).
- Hetktõmmis AD1-st enne skeemi laiendamist (skeemimuudatust tagasi võtta ei saa).

### 24.4 Samm 1: AD skeemi laiendamine

Lisab arvutiobjektidele LAPS-i atribuudid. Tehakse **üks kord metsa kohta**. Ainult PowerShell (AD1, administraatorina):

```powershell
Update-LapsADSchema -Verbose
```

Kontroll:

- ADUC-is (`dsa.msc`) ava mõne arvuti omadused – juures on vahekaart **LAPS**.
- `Get-ADObject -SearchBase (Get-ADRootDSE).schemaNamingContext -Filter "name -like 'ms-LAPS*'" | Select-Object Name` näitab atribuute `ms-LAPS-Password`, `ms-LAPS-EncryptedPassword` jt.

### 24.5 Samm 2: lugejate rühm ja AD-õigused

Kes tohib parooli lugeda? Domeeniadministraatorid saavad seda alati. Lisaks loome helpdeski jaoks rühma `DL_LAPS_Lugejad` (AGDLP: liikmeks nt `GG_IT`).

**Rühm – Variant A: GUI**

1. `dsa.msc` → `Labor → Ryhmad` → *New → Group* → `DL_LAPS_Lugejad`, **Domain local**, **Security** → OK.
2. *Members → Add...* → `GG_IT` → OK.

**Rühm – Variant B: PowerShell**

```powershell
New-ADGroup DL_LAPS_Lugejad -GroupScope DomainLocal -GroupCategory Security -Path "OU=Ryhmad,OU=Labor,DC=perenimi,DC=local"
Add-ADGroupMember DL_LAPS_Lugejad -Members GG_IT
```

**AD-õigused (ainult PowerShell):**

```powershell
$ou = "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
# 1) Arvutid tohivad kirjutada oma parooli oma objekti
Set-LapsADComputerSelfPermission -Identity $ou
# 2) Lugejate rühm tohib parooli lugeda ja aegumist muuta (vahetust käivitada)
Set-LapsADReadPasswordPermission  -Identity $ou -AllowedPrincipals "PERENIMI\DL_LAPS_Lugejad"
Set-LapsADResetPasswordPermission -Identity $ou -AllowedPrincipals "PERENIMI\DL_LAPS_Lugejad"
# Kontroll: kellel on laiendatud õigused (ms-LAPS atribuutidele) selles OU-s
Find-LapsADExtendedRights -Identity $ou
```

Õigused päranduvad alam-OU-desse. Kui arvutid on mitmes OU-s, korda käske iga OU jaoks.

> **NB!** Lugemisõigus AD-s ja dekrüpteerimisõigus on kaks eri asja. Kuna parool on krüpteeritud (samm 3), peab rühm olema ka GPO seades *Configure authorized password decryptors* – muidu näeb ta krüpteeritud väärtust, kuid ei saa seda lahti teha.

### 24.6 Samm 3: GPO `C_LAPS`

**Variant A: GUI**

1. AD1: `gpmc.msc` → *Group Policy Objects* → *New* → `C_LAPS` → paremklikk → **Edit**.
2. *Computer Configuration → Policies → Administrative Templates → System → LAPS*:

![Skeem · GPME: C_LAPS seaded kaustas System → LAPS](joonised/24-skeem-gpo-laps.png)

Iga seade avatakse topeltklikiga → **Enabled** → täida *Options* → **OK**. Kaks olulisemat akent:

![Skeem · Password Settings: kõik märgitüübid, 15 märki, 30 päeva](joonised/24-skeem-password-settings.png)

![Skeem · Configure authorized password decryptors: PERENIMI\DL_LAPS_Lugejad](joonised/24-skeem-decryptors.png)

Kõik seaded koos:

| Seade | Väärtus | Selgitus |
| --- | --- | --- |
| **Configure password backup directory** | Enabled: **Active Directory** | Kuhu parool varundatakse |
| **Password Settings** | Enabled: *Password Complexity* **Large letters + small letters + numbers + special characters**; *Password Length* **15**; *Password Age (Days)* **30** | Parooli tugevus ja eluiga |
| **Enable password encryption** | Enabled | Parool krüpteeritakse AD-s |
| **Configure authorized password decryptors** | Enabled: `PERENIMI\DL_LAPS_Lugejad` | Kes saab parooli lahti krüpteerida (lisaks Domain Admins) |
| **Configure size of encrypted password history** | Enabled: **12** | Mitu eelmist parooli säilitatakse |
| **Do not allow password expiration time longer than required by policy** | Enabled | Kasutaja ei saa aegumist kaugele lükata |
| **Post-authentication actions** | Enabled: *Grace period (hours)* **8**; *Actions* **Reset password and logoff the managed account** | Pärast LAPS-i parooli kasutamist vahetatakse see 8 h pärast |
| **Name of administrator account to manage** | Not Configured | Hallatakse sisseehitatud *Administrator*-kontot |

3. Sulge redaktor. Paremklikk OU-l `Labor → Arvutid` → **Link an Existing GPO...** → `C_LAPS`.

Kui GPMC-s kausta **LAPS** pole: kopeeri AD1-lt `C:\Windows\PolicyDefinitions\LAPS.admx` ja `C:\Windows\PolicyDefinitions\en-US\LAPS.adml` keskhoidlasse `\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions\` (ja `...\en-US\`), kui keskhoidla on olemas; muidu näeb GPMC kohalikke malle.

**Variant B: PowerShell**

```powershell
$g = "C_LAPS"; $k = "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\LAPS"
New-GPO -Name $g | New-GPLink -Target "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
Set-GPRegistryValue -Name $g -Key $k -ValueName BackupDirectory               -Type DWord  -Value 2    # 2 = Active Directory
Set-GPRegistryValue -Name $g -Key $k -ValueName PasswordComplexity            -Type DWord  -Value 4    # suured+väikesed+numbrid+erimärgid
Set-GPRegistryValue -Name $g -Key $k -ValueName PasswordLength                -Type DWord  -Value 15
Set-GPRegistryValue -Name $g -Key $k -ValueName PasswordAgeDays               -Type DWord  -Value 30
Set-GPRegistryValue -Name $g -Key $k -ValueName ADPasswordEncryptionEnabled   -Type DWord  -Value 1
Set-GPRegistryValue -Name $g -Key $k -ValueName ADPasswordEncryptionPrincipal -Type String -Value "PERENIMI\DL_LAPS_Lugejad"
Set-GPRegistryValue -Name $g -Key $k -ValueName ADEncryptedPasswordHistorySize -Type DWord -Value 12
Set-GPRegistryValue -Name $g -Key $k -ValueName PasswordExpirationProtectionEnabled -Type DWord -Value 1
Set-GPRegistryValue -Name $g -Key $k -ValueName PostAuthenticationResetDelay  -Type DWord  -Value 8    # tundi
Set-GPRegistryValue -Name $g -Key $k -ValueName PostAuthenticationActions     -Type DWord  -Value 3    # 3 = vaheta parool ja logi välja
```

Kontroll: GPMC → `C_LAPS` → vahekaart *Settings* näitab kõiki seadeid kaustas *System/LAPS*.

### 24.7 Samm 4: rakendamine kliendis

1. WIN11-01-s (administraatorina):

   ```powershell
   gpupdate /force
   Invoke-LapsPolicyProcessing      # käivitab LAPS-i kohe, ootamata järgmist tsüklit
   ```

2. *Event Viewer → Applications and Services Logs → Microsoft → Windows → LAPS → Operational*. Otsi:
   - **10003 / 10004** – poliitika töötlemine algas / lõppes,
   - **10018** – parool varundati edukalt AD-sse,
   - **10020** – kohaliku konto parool muudeti.

   ![Skeem · Event Viewer: LAPS/Operational sündmused](joonised/24-skeem-sundmused.png)

   PowerShellis: `Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 10 | Format-Table TimeCreated, Id, Message -Wrap`
3. Korda WIN11-02-s.

### 24.8 Samm 5: parooli vaatamine

**Variant A: GUI (ADUC)**

1. AD1 (või haldusjaam RSAT-iga): `dsa.msc` → `Labor → Arvutid` → paremklikk **WIN11-01** → *Properties* → vahekaart **LAPS**.

   ![Skeem · ADUC: arvuti WIN11-01 omadused, vahekaart LAPS](joonised/24-skeem-aduc-laps.png)

2. Näed: *Current LAPS password expiration* (aegumise aeg), *LAPS local admin account name* ja *LAPS local admin account password* (vaikimisi peidetud).
3. **Show password** näitab parooli, **Copy password** kopeerib selle lõikelauale.
4. Nupp **Expire now** märgib parooli aegunuks – klient vahetab selle järgmisel LAPS-i tsüklil (või kohe pärast `Invoke-LapsPolicyProcessing`).

**Variant B: PowerShell**

```powershell
Get-LapsADPassword -Identity WIN11-01 -AsPlainText                  # praegune parool
Get-LapsADPassword -Identity WIN11-01 -AsPlainText -IncludeHistory  # koos ajalooga
Get-LapsADPassword -Identity WIN11-01                               # SecureString (turvalisem skriptides)
```

Väljundis näitab väli *Source* `EncryptedPassword` – parool on AD-s krüpteeritud ja `Get-LapsADPassword` dekrüpteeris selle sinu õigustega.

### 24.9 Samm 6: kasutamine ja vahetamine

1. **Logi LAPS-i parooliga sisse** (nt kui arvuti ei näe domeeni): WIN11-01 sisselogimisaknas kasutaja `.\Administrator` ja parool samm 5-st. Windows 11-s on sisseehitatud Administrator vaikimisi **keelatud** – laboris lülita see testiks sisse: `net user Administrator /active:yes` (ja pärast testi tagasi `/active:no`).
2. **Autentimisjärgne vahetus:** kuna parooliga logiti sisse, vahetab LAPS selle 8 tunni pärast ise ja logib konto välja. Laboris saad tulemust kiiremini näha, kui panna GPO-s *Grace period* testiks väiksemaks.
3. **Käsitsi vahetus:**
   - kliendis: `Reset-LapsPassword` (vahetab kohe ja varundab uue parooli AD-sse);
   - AD-st: `Set-LapsADPasswordExpirationTime -Identity WIN11-01` (sama mis *Expire now*) – vahetus toimub kliendi järgmisel tsüklil.
4. Kontroll: `Get-LapsADPassword -Identity WIN11-01 -AsPlainText -IncludeHistory` – vana parool on ajaloos, uus on praegune.

### 24.10 Samm 7 (valikuline): DSRM-i parool domeenikontrolleritel

Domeenikontrolleritel kohalikke kontosid pole, kuid on **DSRM-i** (*Directory Services Restore Mode*) administraatori parool (peatükk 5.3). Windows LAPS saab ka seda hallata.

1. Loo GPO `C_LAPS_DSRM`, lingi OU-le **Domain Controllers**.
2. *Administrative Templates → System → LAPS*:
   - **Configure password backup directory** = Enabled: **Active Directory**
   - **Enable password backup for DSRM accounts** = **Enabled**
   - **Enable password encryption** = Enabled (DSRM-i varundus nõuab krüpteerimist)
   - **Password Settings** = nagu samm 3
3. AD1 ja AD2: `gpupdate /force`, `Invoke-LapsPolicyProcessing`.
4. Kontroll: `Get-LapsADPassword -Identity AD1 -AsPlainText` ja `Get-LapsADPassword -Identity AD2 -AsPlainText`. DSRM-i parooli saavad dekrüpteerida ainult *Domain Admins*.

### 24.11 Samm 8: audit – kes parooli luges?

Lülita sisse AD-objekti lugemise audit LAPS-i atribuutidele:

```powershell
Set-LapsADAuditing -Identity "OU=Arvutid,OU=Labor,DC=perenimi,DC=local" -AuditedPrincipals "Everyone" -AuditType Success
```

Lisaks peab DC-del olema auditipoliitika *DS Access → Directory Service Access* = **Success** (peatükk 23, seade 3, või eraldi). Kui keegi loeb parooli, tekib DC turvalogisse sündmus **4662** (operatsioon objektil), kus on lugeja nimi ja arvutiobjekt.

### 24.12 Kontroll

1. `Get-LapsADPassword -Identity WIN11-01 -AsPlainText` näitab 15-märgilist parooli, *Source* = `EncryptedPassword`.
2. WIN11-01 ja WIN11-02 paroolid on erinevad.
3. ADUC-i vahekaart **LAPS** näitab aegumist ~30 päeva pärast.
4. Kasutaja, kes **ei** kuulu rühmadesse *Domain Admins* ega `DL_LAPS_Lugejad`, saab `Get-LapsADPassword` käivitades vea (õigused puuduvad).
5. `DL_LAPS_Lugejad` liige (`GG_IT` kaudu, pärast uut sisselogimist) näeb parooli.
6. `.\Administrator` + LAPS-i parool töötab WIN11-01-s; pärast `Reset-LapsPassword` vana parool enam ei tööta.
7. LAPS-i logis on sündmused 10018 ja 10020.
8. (Valikuline) `Get-LapsADPassword -Identity AD1` näitab DSRM-i parooli.

### 24.13 Tõrkeotsing

| Sündmus / sümptom | Põhjus ja lahendus |
| --- | --- |
| Vahekaarti **LAPS** ADUC-is pole | Skeem laiendamata (samm 1) või AD1 ei ole uuendatud (aprill 2023+) |
| Sündmus **10012** | AD skeemi pole Windows LAPS-i jaoks laiendatud → `Update-LapsADSchema` |
| Sündmus **10006** | Krüpteerimine on nõutud, kuid domeeni funktsionaaltase on alla 2016 → tõsta taset või lülita krüpteerimine välja |
| Sündmus **10013** | Hallatavat kontot ei leitud (vale nimi seades *Name of administrator account to manage*) |
| Sündmus **10017** | Parooli ei saanud AD-sse kirjutada: arvutil puudub iseõigus (`Set-LapsADComputerSelfPermission` vale OU-ga) või DC pole kättesaadav |
| Kausta *LAPS* pole GPMC-s | LAPS.admx/.adml puudub keskhoidlast (samm 3) |
| `Get-LapsADPassword` näitab parooli asemel viga dekrüpteerimisel | Kasutaja pole *authorized password decryptors* rühmas või pole pärast rühma lisamist uuesti sisse loginud |
| LAPS ei vaheta parooli | Arvuti pole OU-s, kuhu `C_LAPS` on lingitud; `gpresult /r /scope computer`; käivita `Invoke-LapsPolicyProcessing` ja vaata logi |
| Vana Microsoft LAPS (AdmPwd) on ka paigaldatud | Sündmus 10023 (*Policy source: Legacy LAPS*); eemalda vana LAPS või vana poliitika, et kaks lahendust ei halda sama kontot |

### 24.14 Kontrollküsimused

1. Millise ründe vastu LAPS kaitseb? Miks ei piisa sellest, et kohaliku administraatori parool on lihtsalt pikk?
2. Mis vahe on AD lugemisõigusel (`Set-LapsADReadPasswordPermission`) ja GPO seadel *Configure authorized password decryptors*?
3. Miks kirjutab arvuti parooli **enne** AD-sse ja alles siis muudab kohaliku konto parooli?
4. Milleks on paroolide ajalugu ja autentimisjärgsed toimingud?
5. Kuidas aitab peatüki 23 seade 20 (kohalike kontode võrgusisselogimise keeld) koos LAPS-iga külgliikumist takistada?

### Allikad

- Microsoft Learn: *What is Windows LAPS?*; *Get started with Windows LAPS and Windows Server Active Directory*; *Windows LAPS policy settings*; *Use Windows LAPS event logs*.
- Microsoft Learn: *Windows LAPS troubleshooting guidance*.
- Microsoft Learn: LAPS PowerShelli moodul (`Update-LapsADSchema`, `Set-LapsADComputerSelfPermission`, `Get-LapsADPassword`, `Reset-LapsPassword`, `Set-LapsADAuditing`).

---

[← 23. Labor: 20 olulisemat turvalisuse GPO-d](23-turvalisuse-gpo-labor.md) · [Sisukord](../README.md)
