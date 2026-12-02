## 26. Tarkvara paigaldus GPO-ga: 7-Zip, Chrome Enterprise ja brauserite ADMX-mallid

**Eesmärk:** paigaldada rühmapoliitikaga domeeni tööjaamadesse 7-Zip ja Google Chrome Enterprise, seadistada Chrome ADMX-mallide abil ning (iseseisvas laboris 26B) seadistada samamoodi Microsoft Edge.

**Õpiväljundid.** Labori lõpuks õppija:

- valmistab ette tarkvara jagatud kausta, millest arvutid saavad MSI-paketi lugeda;
- loob GPO-ga arvutipõhise paigalduse (*Assigned*) ja oskab seda turvafiltriga piirata ning eemaldada;
- loob ADMX-mallide keskhoidla ja lisab sinna tootja mallid;
- seadistab brauseri poliitikad GPO-ga ja kontrollib tulemust (`chrome://policy`, `edge://policy`, register).

**Aeg:** labor 26A umbes 3 akadeemilist tundi, labor 26B umbes 2 akadeemilist tundi. **Masinad:** AD1 (failid, GPMC), WIN11-01, WIN11-02. **Eeldused:** AD1-l on andmeketas `F:` (peatükk 3.6), WIN11-01 ja WIN11-02 asuvad OU-s `Labor → Arvutid` (kui tõstsid peatükis 25 WIN11-02 OU-sse `Serverid`, tõsta see tagasi), haldusarvutil on internet failide allalaadimiseks.

> **NB!** Kus võimalik, on juures **A) GUI** ja **B) PowerShell**. Piisab ühest. Tarkvara paigalduse paketi lisamine (*Software installation*) tehakse ainult GUI-s, sest PowerShellis selleks käsku pole.

![MSI-pakett paigaldab programmi, ADMX-mall annab sellele seaded](joonised/26-tooskeem.png)

**Kuidas see töötab (numbrid nagu joonisel):**

1. Arvuti käivitub, ootab võrku (`C_Oota_Vorku`) ja loeb oma OU-le lingitud GPO-d.
2. Kui GPO-s on *Software installation* pakett, paigaldab arvuti (konto *SYSTEM*) MSI-paketi jagatud kaustast `\\AD1\Tarkvara` **enne kasutaja sisselogimist**. Arvutipõhine paigaldus toimub ainult käivitumisel – mitte `gpupdate`-iga töö käigus.
3. Administrative Templates seaded (ADMX) kirjutatakse registrisse kausta `HKLM\SOFTWARE\Policies\...`.
4. Brauser loeb need registrist käivitumisel ja iga natukese aja järel; tulemust näeb lehel `chrome://policy` või `edge://policy`.

Need on kaks eri tööriista: **Software installation paigaldab programmi**, **ADMX-mall seadistab programmi**. Microsoft Edge on Windows 11-s juba olemas, seega tema jaoks on vaja ainult malle.

### 26.1 Mõisted

| Termin | Selgitus |
| --- | --- |
| MSI (*Windows Installer package*) | Paigalduspakett, mida Windows Installer oskab vaikselt paigaldada, parandada ja eemaldada. GPO *Software installation* toetab **ainult MSI-pakette** (EXE-paigaldajaid mitte). |
| *Software installation* | GPO laiendus, mis paigaldab MSI-paketi arvutile (*Computer Configuration*) või kasutajale (*User Configuration*). |
| Assigned | Pakett paigaldatakse kohustuslikult. Arvutile määratud pakett paigaldub käivitumisel. |
| Published | Kasutaja saab paketi ise paigaldada (*Control Panel → Programs → Install a program from the network*). Ainult kasutajapoliitikas. |
| ADMX / ADML | Haldusmalli fail (ADMX) kirjeldab seaded ja registrivõtmed, keelefail (ADML) seadete nimed ja selgitused. Iga ADMX vajab oma ADML-i. |
| Keskhoidla (*Central Store*) | Kaust `\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions`. Kui see on olemas, võtavad kõik GPO redaktorid mallid sealt; see replikeerub kõigile DC-dele. |
| Kohustuslik ja soovituslik poliitika | Kohustuslik (*Mandatory*) seade on brauseris lukus. Soovituslik (*Recommended*, kaust *Default Settings (users can override)*) annab vaikeväärtuse, mida kasutaja saab muuta. |
| Google Update / Microsoft Edge Update | Brauserite oma uuendusteenused. Chrome ja Edge uuendavad end ise; GPO-ga juhitakse uuenduste poliitikat, mitte ei paigaldata iga uut versiooni MSI-na. |

### 26.2 Failide allalaadimine

Laadi haldusarvutis alla ja paki lahti:

| Fail | Kust | Märkus |
| --- | --- | --- |
| 7-Zip MSI x64 (nt `7z2603-x64.msi`) | `https://www.7-zip.org/download.html`, rida *.msi · 64-bit Windows x64* | Sait soovitab tavakasutajale EXE-d, kuid GPO vajab MSI-d. |
| Chrome Enterprise Bundle 64-bit (`GoogleChromeEnterpriseBundle64.zip`) | `https://chromeenterprise.google/download/` | Sisaldab MSI-faili `GoogleChromeStandaloneEnterprise64.msi` ja kausta `Configuration\admx` mallidega `chrome.admx`, `google.admx`, `GoogleUpdate.admx` (+ `en-US\*.adml`). |
| Microsoft Edge mallid (`MicrosoftEdgePolicyTemplates.cab`) – labor 26B | `https://www.microsoft.com/edge/business/download` → *Get policy files* | CAB-is on ZIP, selles kaust `windows\admx` mallidega `msedge.admx`, `msedgeupdate.admx`, `msedgewebview2.admx`. |

Versiooninumbrid muutuvad; kasuta uusimat. Kontrolli faili päritolu: `Get-AuthenticodeSignature .\7z2603-x64.msi` ja `Get-AuthenticodeSignature .\GoogleChromeStandaloneEnterprise64.msi` – *Status* peab olema **Valid** (Chrome'il allkirjastaja Google LLC).

---

### Labor 26A. 7-Zip ja Chrome Enterprise GPO-ga

#### Ülesanne 1. Tarkvara jagatud kaust

***Variant A: GUI***

1. AD1: loo kaust `F:\Tarkvara` ja kopeeri sinna `7z2603-x64.msi` ning `GoogleChromeStandaloneEnterprise64.msi`.
2. *Server Manager → File and Storage Services → Shares → Tasks → New Share...* → **SMB Share – Quick** → kaust `F:\Tarkvara` → nimi `Tarkvara` → *Next* → *Customize permissions...*:
   - **Jagamisõigused:** *Everyone* eemalda; lisa *Authenticated Users* – **Read**, *Domain Admins* – **Full Control**.
   - **NTFS:** *Disable inheritance* → *Convert*; jäta *SYSTEM* ja *Administrators* (Full Control); lisa *Authenticated Users* – **Read & execute**; eemalda *Users*.
3. *Create* → *Close*.

***Variant B: PowerShell***

```powershell
New-Item F:\Tarkvara -ItemType Directory | Out-Null
icacls F:\Tarkvara /inheritance:r /grant "SYSTEM:(OI)(CI)F" "Administrators:(OI)(CI)F" "Authenticated Users:(OI)(CI)RX"
New-SmbShare -Name Tarkvara -Path F:\Tarkvara -ReadAccess "Authenticated Users" -FullAccess "PERENIMI\Domain Admins"
```

*Authenticated Users* hõlmab ka **arvutikontosid**: arvutipõhise paigalduse ajal loeb paketti arvuti ise (*SYSTEM* esineb võrgus arvutikontona `WIN11-01$`), mitte kasutaja. Paketi tee peab GPO-s olema **UNC-tee** (`\\AD1\Tarkvara\...`), mitte `F:\Tarkvara\...` – kohalik tee AD1-l ei tähenda kliendis midagi.

**Kontroll:** WIN11-01-s tavakasutajana `dir \\AD1\Tarkvara` näitab mõlemat MSI-faili; faili kustutamine annab vea *Access is denied*.

#### Ülesanne 2. Keskhoidla ja Chrome'i mallid

1. Kontrolli, kas keskhoidla on olemas: ava `\\perenimi.local\SYSVOL\perenimi.local\Policies`. Kui kausta `PolicyDefinitions` pole, kopeeri AD1-lt kogu kaust `C:\Windows\PolicyDefinitions` sinna (koos alamkaustaga `en-US`).
2. Chrome'i bundle'ist kopeeri:
   - `Configuration\admx\chrome.admx`, `google.admx`, `GoogleUpdate.admx` → `...\Policies\PolicyDefinitions\`
   - `Configuration\admx\en-US\chrome.adml`, `google.adml`, `GoogleUpdate.adml` → `...\Policies\PolicyDefinitions\en-US\`

   `google.admx` loob ühise kausta **Google**, mille alla teised kaks mallid paigutuvad – ilma selleta annab redaktor vea.

```powershell
$kh = "\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions"
if (-not (Test-Path $kh)) { Copy-Item C:\Windows\PolicyDefinitions -Destination $kh -Recurse }
$b = "C:\Install\GoogleChromeEnterpriseBundle64\Configuration\admx"   # lahtipakitud bundle
Copy-Item "$b\chrome.admx", "$b\google.admx", "$b\GoogleUpdate.admx" -Destination $kh
Copy-Item "$b\en-US\chrome.adml", "$b\en-US\google.adml", "$b\en-US\GoogleUpdate.adml" -Destination "$kh\en-US"
```

![Skeem · keskhoidla PolicyDefinitions koos Chrome'i ja Edge'i mallidega](joonised/26-skeem-keskhoidla.png)

**Kontroll:** ava mis tahes GPO redaktoris → *Computer Configuration → Policies*. Kirje *Administrative Templates* juures on tekst **Policy definitions (ADMX files) retrieved from the central store** ja selle all on kaust **Google** (alamkaustad *Google Chrome*, *Google Chrome – Default Settings (users can override)*, *Google Update*).

#### Ülesanne 3. Arvuti ootab võrku

Kui `C_Oota_Vorku` on juba olemas (peatükk 15) ja lingitud OU-le `Arvutid`, jäta see ülesanne vahele.

1. Loo GPO `C_Oota_Vorku`, lingi OU-le `Labor → Arvutid`.
2. *Computer Configuration → Policies → Administrative Templates → System → Logon* → **Always wait for the network at computer startup and logon** = *Enabled*.

Ilma selleta käivitub Windows 11 kiiresti enne, kui võrk on valmis, ja tarkvara paigaldus lükkub edasi järgmisele (või ülejärgmisele) taaskäivitusele.

#### Ülesanne 4. 7-Zip paigaldus

1. GPMC → paremklikk OU `Labor → Arvutid` → **Create a GPO in this domain, and Link it here...** → `C_Tarkvara_7Zip` → paremklikk → **Edit**.
2. *Computer Configuration → Policies → Software Settings → **Software installation*** → paremklikk → **New → Package...** (vt skeem):
   - *File name*: `\\AD1\Tarkvara\7z2603-x64.msi` (1) → *Open*;
   - *Select deployment method*: **Assigned** (2) → **OK** (3).

   ![Skeem · Software installation: pakett UNC-teelt ja Assigned](joonised/26-skeem-software-installation.png)

3. Paremal paanil topeltklikk paketil `7-Zip 26.03 (x64 edition)` → vaheleht **Deployment** → märgi **Uninstall this application when it falls out of the scope of management** → OK.
4. Sulge redaktor.

**Rakendamine ja kontroll WIN11-01-s:**

1. `gpupdate /force` → küsimusele *Certain Computer policies are enabled that can only run during startup. OK to restart? (Y/N)* vasta **Y**.
2. Pärast taaskäivitust on Start-menüüs **7-Zip File Manager**. Kui ei ole, taaskäivita veel kord.
3. Kontroll PowerShellis:

   ```powershell
   gpresult /r /scope computer          # Applied Group Policy Objects: C_Tarkvara_7Zip
   Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
     Where-Object DisplayName -like '7-Zip*' | Select-Object DisplayName, DisplayVersion
   Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'MsiInstaller'; Id = 11707 } -MaxEvents 5 |
     Format-List TimeCreated, Message
   ```

   MsiInstaller sündmus **11707** – *Installation completed successfully*. Paigalduse käiku GPO poolt näeb samast logist allikaga **Application Management Group Policy**.

#### Ülesanne 5. Chrome Enterprise paigaldus

1. Loo samamoodi GPO `C_Tarkvara_Chrome`, lingi OU-le `Labor → Arvutid`.
2. *Software installation → New → Package...* → `\\AD1\Tarkvara\GoogleChromeStandaloneEnterprise64.msi` → **Assigned** → OK.
3. Paketi omadused → **Deployment** → märgi **Uninstall this application when it falls out of the scope of management**.
4. WIN11-01 ja WIN11-02: `gpupdate /force` → **Y** (taaskäivitus).

**Kontroll:** Chrome on Start-menüüs mõlemas arvutis; `chrome://settings/help` näitab versiooni.

> **Chrome'i uuendamine.** Chrome uuendab end ise teenusega Google Update – uut MSI-faili ei pea GPO-sse iga kord lisama. Uuenduste käitumist juhitakse mallist `GoogleUpdate.admx` (ülesanne 6). MSI-paketti GPO-s uuendatakse ainult siis, kui on vaja muuta uute arvutite algversiooni.

#### Ülesanne 6. Chrome'i seaded ADMX-malliga

1. Loo GPO `C_Chrome_Seaded`, lingi OU-le `Labor → Arvutid` → **Edit**.
2. *Computer Configuration → Policies → Administrative Templates → **Google → Google Chrome***. Kui seadet kaustast ei leia, ava sama malli kaust **All Settings** (või *Google Chrome* juurkaust) ja sorteeri nime järgi.

| Seade GPO redaktoris | Väärtus | Poliitika nimi (`chrome://policy`) |
| --- | --- | --- |
| *Startup, Home page and New Tab page* → **Configure the home page URL** | Enabled: `https://veeb.perenimi.local` | `HomepageLocation` |
| *Startup, Home page and New Tab page* → **Use New Tab Page as homepage** | Disabled | `HomepageIsNewTabPage` |
| **Show Home button on toolbar** | Enabled | `ShowHomeButton` |
| *Startup, Home page and New Tab page* → **Action on startup** | Enabled: *Open a list of URLs* | `RestoreOnStartup` = 4 |
| *Startup, Home page and New Tab page* → **URLs to open on startup** | Enabled → *Show...* → `https://veeb.perenimi.local` | `RestoreOnStartupURLs` |
| *Password manager* → **Enable saving passwords to the password manager** | Disabled | `PasswordManagerEnabled` = false |
| **Browser sign in settings** | Enabled: *Disable browser sign-in* | `BrowserSignin` = 0 |
| *Extensions* → **Configure extension installation blocklist** | Enabled → *Show...* → `*` | `ExtensionInstallBlocklist` |
| **Google → Google Update → Applications → Google Chrome** → **Update policy override** | Enabled: *Automatic silent updates only* | (Google Update, mitte `chrome://policy`) |

`https://veeb.perenimi.local` on peatükkide 17–18 veebisait. Kui seda pole, kasuta mõnda muud aadressi.

Laiendite keelunimekiri `*` keelab kõik laiendid. Lubatud laiendid lisatakse eraldi seadega *Configure extension installation allow list* (laiendi ID järgi).

***Variant B: PowerShell***

```powershell
$g = "C_Chrome_Seaded"; $k = "HKLM\Software\Policies\Google\Chrome"; $url = "https://veeb.perenimi.local"
New-GPO -Name $g | New-GPLink -Target "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
Set-GPRegistryValue -Name $g -Key $k -ValueName HomepageLocation       -Type String -Value $url
Set-GPRegistryValue -Name $g -Key $k -ValueName HomepageIsNewTabPage   -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key $k -ValueName ShowHomeButton         -Type DWord  -Value 1
Set-GPRegistryValue -Name $g -Key $k -ValueName RestoreOnStartup       -Type DWord  -Value 4
Set-GPRegistryValue -Name $g -Key "$k\RestoreOnStartupURLs"      -ValueName 1 -Type String -Value $url
Set-GPRegistryValue -Name $g -Key $k -ValueName PasswordManagerEnabled -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key $k -ValueName BrowserSignin          -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key "$k\ExtensionInstallBlocklist" -ValueName 1 -Type String -Value "*"
# Google Update: Chrome'i rakenduse ID; 3 = ainult automaatsed vaiksed uuendused
Set-GPRegistryValue -Name $g -Key "HKLM\Software\Policies\Google\Update" `
  -ValueName "Update{8A69D345-D564-463C-AFF1-A69D9E530F96}" -Type DWord -Value 3
```

Loendiga seaded (*URLs to open on startup*, *blocklist*) on registris alamvõtmed, kus iga rida on eraldi väärtus nimega `1`, `2`, `3` jne.

#### Ülesanne 7. Kontroll kliendis

1. WIN11-01: `gpupdate /force`, ava Chrome → `chrome://policy` → **Reload policies**. Kõik seaded on olekus **OK**, *Source* = *Platform*, *Level* = *Mandatory*.

   ![Skeem · chrome://policy rakendunud poliitikatega](joonised/26-skeem-chrome-policy.png)

2. Testid:
   - Chrome avaneb lehega `https://veeb.perenimi.local`, tööriistaribal on kodunupp.
   - *Settings → Autofill and passwords → Google Password Manager*: paroolide salvestamine on hall ja märgitud *managed by your organization*.
   - Chrome Web Store'is laiendi lisamine annab teate, et administraator on selle blokeerinud.
   - *Settings → You and Google*: sisselogimine pole võimalik.
3. Registris: `reg query HKLM\SOFTWARE\Policies\Google\Chrome /s`.

#### Ülesanne 8. Paigaldus ainult valitud arvutitele (turvafilter) ja eemaldamine

Chrome peab jääma ainult WIN11-01-le.

1. Loo rühm `DL_Tarkvara_Chrome` (`Labor → Ryhmad`, *Domain local*, *Security*). *Members → Add... → Object Types...* → märgi **Computers** → lisa `WIN11-01`.
2. GPMC → `C_Tarkvara_Chrome` → vaheleht **Scope** → *Security Filtering*: eemalda *Authenticated Users*, lisa `DL_Tarkvara_Chrome`.
3. Vaheleht **Delegation** → kontrolli, et *Authenticated Users* oleks loetelus õigusega **Read** (GPMC pakub selle ise lisada; kui mitte, *Add...* → *Authenticated Users* → *Read*). Ilma selleta ei saa arvutid GPO-d lugeda.
4. Taaskäivita **WIN11-01 kaks korda**: esimesel käivitusel saab arvuti oma uue rühmaliikmesuse, teisel rakendub GPO juba selle järgi.
5. Taaskäivita WIN11-02: GPO ei rakendu enam ja kuna märgitud on *Uninstall this application when it falls out of the scope of management*, eemaldatakse Chrome.

**Kontroll:** WIN11-01-s on Chrome alles; WIN11-02-s on Chrome kadunud ja `gpresult /r /scope computer` näitab `C_Tarkvara_Chrome` all *Denied (Security)*.

> **Eemaldamine kõigilt arvutitelt:** paketi peal paremklikk → *All Tasks → Remove...* → **Immediately uninstall the software from users and computers**. Valik *Allow users to continue to use the software, but prevent new installations* jätab paigalduse alles. Ainult GPO lingi kustutamine **ei** eemalda programmi, kui eemaldamise märge pole sees.

> **7-Zip'i uuendamine, kui tuleb uus versioon:** kopeeri uus MSI kausta `\\AD1\Tarkvara`, lisa see samasse GPO-sse uue paketina (**Assigned**), ava uue paketi omadused → vaheleht **Upgrades** → *Add...* → vali vana pakett → **Package can upgrade over the existing package** → OK. Arvutid paigaldavad järgmisel käivitusel uue versiooni vana peale. Vana MSI-faili ära kustuta enne, kui kõik arvutid on uuendatud.

#### Ülesanne 9. Kontrollskript

Käivita WIN11-01-s ja WIN11-02-s administraatorina:

```powershell
# Kontrolli-Tarkvara.ps1 – labor 26A
$uninst = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
          'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
$prog = Get-ItemProperty $uninst -ErrorAction SilentlyContinue
foreach ($n in '7-Zip', 'Google Chrome') {
  $p = $prog | Where-Object DisplayName -like "$n*" | Select-Object -First 1
  "{0,-15} {1}" -f $n, $(if ($p) { "OK  $($p.DisplayVersion)" } else { 'PUUDUB' })
}
$c = Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Google\Chrome' -ErrorAction SilentlyContinue
"{0,-15} {1}" -f 'Kodulehekülg', $(if ($c.HomepageLocation) { $c.HomepageLocation } else { 'PUUDUB' })
"{0,-15} {1}" -f 'Paroolihaldur', $(if ($c.PasswordManagerEnabled -eq 0) { 'OK keelatud' } else { 'VIGA' })
gpresult /r /scope computer | Select-String 'C_Tarkvara|C_Chrome|C_Oota'
```

#### Tõrkeotsing

| Sümptom | Põhjus ja lahendus |
| --- | --- |
| `gpupdate` ütleb, et vaja taaskäivitust, kuid pärast seda programmi pole | Arvuti ei oodanud võrku: kontrolli `C_Oota_Vorku`, taaskäivita veel kord. Kiire käivitus (*Fast startup*) ei loe väljalülitamist taaskäivituseks – kasuta **Restart**. |
| *Application* logis viga, *Application Management Group Policy*: *the installation source for this product is not available* | Paketi tee on kohalik (`F:\...`) või arvutikontol pole jagamisele lugemisõigust. Kasuta UNC-teed, kontrolli jagamis- ja NTFS-õigusi. |
| GPO redaktoris pole kausta **Google** | ADMX/ADML pole keskhoidlas või puudub `google.admx`. Kontrolli, et `en-US\*.adml` oleks olemas. |
| GPO redaktor annab ADMX-i laadimisel vea | Keskhoidlas on erinevate versioonide failid või puudub ADML. Kopeeri sama bundle'i kõik kolm ADMX- ja ADML-faili korraga. |
| `chrome://policy` on tühi | `gpupdate /force` ja *Reload policies*. Kontrolli `reg query HKLM\SOFTWARE\Policies\Google\Chrome`. Kui register on tühi, ei rakendunud GPO (`gpresult /h`). |
| Poliitika olek *Error* | Vale väärtuse tüüp, nt URL-i loend sisestatud ühe tekstina. Loendi seadetes (*Show...*) iga URL eraldi reale. |
| Turvafiltriga GPO ei rakendu kellelegi | *Delegation* vahekaardil puudub *Authenticated Users – Read* või arvutit pole pärast rühma lisamist taaskäivitatud. |

#### Esitamine ja hindamine (labor 26A)

| Kriteerium | Punktid |
| --- | --- |
| Jagatud kaust ja õigused (UNC, arvutikontod saavad lugeda) | 10 |
| Keskhoidla ja Chrome'i mallid (GPMC kuvatõmmis: *retrieved from the central store* + kaust Google) | 15 |
| 7-Zip ja Chrome paigaldatud GPO-ga (kontrollskripti väljund mõlemast kliendist) | 25 |
| `C_Chrome_Seaded`: `chrome://policy` kuvatõmmis, kõik olekus OK | 25 |
| Turvafilter ja eemaldamine WIN11-02-st (`gpresult` + kuvatõmmis) | 15 |
| Kontrollküsimused | 10 |

---

### Labor 26B (iseseisev). Microsoft Edge ADMX-mallid ja seaded

**Eesmärk:** lisada Microsoft Edge'i haldusmallid keskhoidlasse ja seadistada Edge GPO-ga ilma samm-sammulise juhendita. Kasuta labori 26A oskusi.

**Ülesanded:**

1. **Mallid.** Laadi alla Microsoft Edge'i poliitikamallid (26.2), paki CAB ja selles olev ZIP lahti. Kopeeri kaustast `windows\admx` failid `msedge.admx`, `msedgeupdate.admx`, `msedgewebview2.admx` keskhoidlasse ja vastavad `en-US\*.adml` failid keskhoidla kausta `en-US`.
   **Kontroll:** GPO redaktoris on *Administrative Templates* all kaustad **Microsoft Edge**, **Microsoft Edge – Default Settings (users can override)**, **Microsoft Edge Update** ja **Microsoft Edge WebView2**.
2. **GPO.** Loo `C_Edge_Seaded`, lingi OU-le `Labor → Arvutid`, ja määra **kohustuslikud** seaded (*Microsoft Edge* kaust):

   | Seade | Väärtus | Poliitika nimi |
   | --- | --- | --- |
   | Configure the home page URL | `https://veeb.perenimi.local` | `HomepageLocation` |
   | Show Home button on toolbar | Enabled | `ShowHomeButton` |
   | Action to take on startup | Open a list of URLs | `RestoreOnStartup` = 4 |
   | Sites to open when the browser starts | `https://veeb.perenimi.local` | `RestoreOnStartupURLs` |
   | Hide the First-run experience and splash screen | Enabled | `HideFirstRunExperience` |
   | Enable saving passwords to the password manager | Disabled | `PasswordManagerEnabled` |
   | *SmartScreen settings* → Configure Microsoft Defender SmartScreen | Enabled | `SmartScreenEnabled` |
   | *SmartScreen settings* → Prevent bypassing Microsoft Defender SmartScreen prompts for sites | Enabled | `PreventSmartScreenPromptOverride` |
   | Configure InPrivate mode availability | InPrivate mode disabled | `InPrivateModeAvailability` = 1 |
   | *Extensions* → Control which extensions cannot be installed | `*` | `ExtensionInstallBlocklist` |
   | *Microsoft Edge Update → Applications → Microsoft Edge* → Update policy override | Always allow updates (recommended) | (Edge Update) |

3. **Soovituslik seade.** Kaustas *Microsoft Edge – Default Settings (users can override)* määra **Set download directory** = `C:\Allalaadimised` (või muu kaust). Näita, et kasutaja saab seda Edge'i seadetes muuta, kuid kohustuslikku kodulehte mitte.
4. **Kontroll WIN11-01-s:**
   - `edge://policy` → *Reload policies*: kõik seaded olekus OK; vaata veergu *Level* (*Mandatory* / *Recommended*).
   - Ctrl+Shift+N ei ava InPrivate-akent.
   - SmartScreeni testleht `https://demo.smartscreen.msft.net/` → hoiatust ei saa mööda minna (*Continue to the unsafe site* puudub).
   - Laiendi lisamine Edge Add-ons lehelt on keelatud.
   - `reg query HKLM\SOFTWARE\Policies\Microsoft\Edge /s`.
5. **Võrdlus.** Pane kõrvuti `chrome://policy` ja `edge://policy`. Millised poliitikanimed on samad? Miks? (Vihje: mõlemad brauserid on ehitatud Chromiumi baasil.)
6. **Lisaülesanne (valikuline): Microsofti turvabaasjoon.** Laadi alla *Microsoft Security Compliance Toolkit* paketist Edge'i baasjoon (*Microsoft Edge v… Security Baseline*). Loo tühi GPO `C_Edge_Baasjoon`, paremklikk → **Import Settings...** → vali baasjooni kaust `GPOs`. Võrdle GPMC *Settings* aruandes, millised seaded baasjoon määrab ja kas mõni läheb vastuollu `C_Edge_Seaded`-iga. Kumb võidab ja miks (*Link Order*)?

**Esitamine (labor 26B):** GPMC kuvatõmmis Edge'i kaustadest redaktoris, `edge://policy` kuvatõmmis, testide kuvatõmmised (InPrivate, SmartScreen, laiend), vastus ülesandele 5.

| Kriteerium | Punktid |
| --- | --- |
| Mallid keskhoidlas, kõik neli Edge'i kausta nähtavad | 20 |
| `C_Edge_Seaded`: kõik kohustuslikud seaded olekus OK | 40 |
| Soovitusliku seade erinevus kohustuslikust näidatud | 15 |
| Testid (InPrivate, SmartScreen, laiend) tõendatud | 15 |
| Võrdlus Chrome'iga | 10 |

---

### 26.3 Kontrollküsimused

1. Miks peab paketi tee GPO-s olema UNC-tee ja kellel peab olema jagamisele lugemisõigus arvutipõhise paigalduse korral?
2. Mis vahe on *Assigned* ja *Published* paigaldusel? Miks ei saa arvutile tarkvara avaldada (*Published*)?
3. Miks ei paigaldu arvutipõhine tarkvara `gpupdate /force`-iga ilma taaskäivituseta?
4. Mis vahe on *Software installation*-il ja *Administrative Templates*-il? Too näide mõlema kohta.
5. Mis on keskhoidla ja mis juhtub, kui seda pole?
6. Mis vahe on kohustuslikul ja soovituslikul brauseri poliitikal? Kuidas need `edge://policy` lehel erinevad?
7. Miks ei lisata Chrome'i iga uut versiooni GPO-sse uue MSI-paketina? Kuidas Chrome'i uuendusi siis juhitakse?
8. Mis juhtub programmiga, kui arvuti eemaldatakse GPO turvafiltrist? Millest see sõltub?

### Allikad

- 7-Zip: Download (`https://www.7-zip.org/download.html`) – MSI-paigaldaja x64.
- Google: *Download Chrome Enterprise Bundle* ja *Set Chrome browser policies on managed PCs* (Chrome Enterprise ja Education Help).
- Google: *Chrome Enterprise policy list* (`https://chromeenterprise.google/policies/`).
- Microsoft Learn: *Configure Microsoft Edge policy settings on Windows devices* ja *Microsoft Edge – Policies*, *Microsoft Edge – Update policies*.
- Microsoft Learn: *Use Group Policy to remotely install software* ja *Create and manage the Central Store for Group Policy Administrative Templates in Windows*.
- Microsoft: *Security Compliance Toolkit* (Microsoft Edge Security Baseline).

---

[← 25. Administraatorite tasemed](25-administraatorite-tasemed.md) · [Sisukord](../README.md)
