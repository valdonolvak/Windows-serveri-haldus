## 26. Tarkvara paigaldus GPO-ga: 7-Zip, Chrome Enterprise ja brauserite ADMX-mallid

**Eesmärk:** paigaldada rühmapoliitikaga domeeni tööjaamadesse 7-Zip ja Google Chrome Enterprise, seadistada Chrome ADMX-mallide abil ning (iseseisvas laboris 26B) seadistada samamoodi Microsoft Edge.

**Õpiväljundid.** Labori lõpuks õppija:

- valmistab ette tarkvara jagatud kausta, millest arvutid saavad MSI-paketi lugeda;
- loob GPO-ga arvutipõhise paigalduse (*Assigned*) ja oskab seda turvafiltriga piirata ning eemaldada;
- loob ADMX-mallide keskhoidla ja lisab sinna tootja mallid;
- seadistab brauseri poliitikad GPO-ga ja kontrollib tulemust (`chrome://policy`, `edge://policy`, register).

**Aeg:** labor 26A umbes 3 akadeemilist tundi, labor 26B umbes 2 akadeemilist tundi. **Masinad:** AD1 (failid, GPMC), WIN11-01, WIN11-02. **Eeldused:** testkasutajad (nt `liis.lepp`) asuvad OU-s `Labor → Kasutajad`; AD1-l on andmeketas `F:` (peatükk 3.6), WIN11-01 ja WIN11-02 asuvad OU-s `Labor → Arvutid` (kui tõstsid peatükis 25 WIN11-02 OU-sse `Serverid`, tõsta see tagasi), haldusarvutil on internet failide allalaadimiseks.

> **NB!** Kus võimalik, on juures **A) GUI** ja **B) PowerShell**. Piisab ühest. Tarkvara paigalduse paketi lisamine (*Software installation*) tehakse ainult GUI-s, sest PowerShellis selleks käsku pole.

![MSI-pakett paigaldab programmi, ADMX-mall annab sellele seaded](joonised/26-tooskeem.png)

**Kuidas see töötab (numbrid nagu joonisel):**

1. Arvuti käivitub, ootab võrku (`C_Oota_Vorku`) ja loeb oma OU-le lingitud GPO-d.
2. Kui GPO-s on *Software installation* pakett, paigaldab arvuti (konto *SYSTEM*) MSI-paketi jagatud kaustast `\\AD1\Tarkvara` **enne kasutaja sisselogimist**. Arvutipõhine paigaldus toimub ainult käivitumisel – mitte `gpupdate`-iga töö käigus.
3. Administrative Templates seaded (ADMX) kirjutatakse registrisse: arvuti seaded kausta `HKLM\SOFTWARE\Policies\...`, kasutaja seaded sisselogimisel kausta `HKCU\Software\Policies\...`. Selles laboris on tarkvara paigaldus arvuti-GPO-des (`C_`, OU `Arvutid`) ja brauserite seaded kasutaja-GPO-des (`U_`, OU `Kasutajad`).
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
| Microsoft Edge for Business paigaldusfail (`MicrosoftEdgeEnterpriseX64.msi`) – labor 26B | [explore.microsoft.com/et-ee/edge/business/download](https://explore.microsoft.com/et-ee/edge/business/download) → *Windows* → **Windows 64-bit** → **Allalaadimine** | Edge'i MSI-pakett (nt versioon 158.0.4370.61). Windows 11-s on Edge juba olemas; MSI on vajalik, kui Edge'i tahetakse paigaldada või uuendada GPO-ga (nt serveritele) samamoodi nagu Chrome'i. |
| Microsoft Edge poliitikafailid (`MicrosoftEdgePolicyTemplates`) – labor 26B | samal lehel, kaardi **Windows 64-bit** all link **Laadi alla 64-bitise Windowsi poliitikafail** | Paki lahti (CAB-is on ZIP); kaustas `windows\admx` on mallid `msedge.admx`, `msedgeupdate.admx`, `msedgewebview2.admx` ja keelekaustad. |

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

#### Ülesanne 2. Chrome'i mallid ja keskhoidla

Mallid lisatakse kahes etapis: kõigepealt AD1 kohalikku mallikausta `C:\Windows\PolicyDefinitions`, seejärel kopeeritakse kogu see kaust keskhoidlasse. Nii on Chrome'i mallid koos Windowsi omadega ühes kohas ja keskhoidla saab need kaasa.

**Samm 1. Mallid AD1 kohalikku kausta.** Lahtipakitud Chrome'i bundle'i kaustast `Configuration\admx` kopeeri:

| Mida | Kuhu |
| --- | --- |
| `chrome.admx`, `google.admx`, `GoogleUpdate.admx` | `C:\Windows\PolicyDefinitions\` |
| kaustast `en-US`: `chrome.adml`, `google.adml`, `GoogleUpdate.adml` | `C:\Windows\PolicyDefinitions\en-US\` |
| kogu kausta `et` sisu (eestikeelsed `*.adml`) | `C:\Windows\PolicyDefinitions\et-EE\` |

- `google.admx` loob ühise kausta **Google**, mille alla teised kaks malli paigutuvad – ilma selleta annab redaktor vea.
- Chrome'i bundle'is on eesti keele kausta nimi `et`, Windowsis `et-EE`. Redaktor kasutab Windowsi kasutajaliidese keele kausta ja kui seal ADML-i pole, siis `en-US`-i. Eestikeelset kausta läheb vaja, kui serveri kasutajaliides on eesti keeles; `en-US` peab olema alati.

**Samm 2. Keskhoidla.** Kopeeri **kogu kaust** `C:\Windows\PolicyDefinitions` (koos alamkaustadega `en-US`, `et-EE` jt) kausta `\\perenimi.local\SYSVOL\perenimi.local\Policies\`. Tulemuseks on `\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions`, milles on Windowsi ja Chrome'i mallid.

> **Miks mõlemad?** Kui keskhoidlat pole, kasutab GPO redaktor selle arvuti kohalikku kausta, kus redaktor töötab – teisest haldusarvutist avades poleks Chrome'i seadeid näha. Kui keskhoidla on olemas, kasutatakse **ainult keskhoidlat** ja kohalikku kausta ei loeta. Kui keskhoidla on juba varem loodud (nt peatükkides 23–24 LAPS-i jaoks), kopeeri sinna samamoodi kogu `C:\Windows\PolicyDefinitions` sisu – olemasolevad failid kirjutatakse üle ja uued lisanduvad.

```powershell
$b  = "C:\Install\GoogleChromeEnterpriseBundle64\Configuration\admx"   # lahtipakitud bundle
$pd = "C:\Windows\PolicyDefinitions"
# 1. Kohalik mallikaust
Copy-Item "$b\chrome.admx", "$b\google.admx", "$b\GoogleUpdate.admx" -Destination $pd
Copy-Item "$b\en-US\*.adml" -Destination "$pd\en-US"
New-Item "$pd\et-EE" -ItemType Directory -Force | Out-Null
Copy-Item "$b\et\*.adml" -Destination "$pd\et-EE"
# 2. Kogu kausta sisu keskhoidlasse (kaust luuakse, kui seda pole)
$kh = "\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions"
New-Item $kh -ItemType Directory -Force | Out-Null
Copy-Item "$pd\*" -Destination $kh -Recurse -Force
```

Käsus kopeeritakse kausta **sisu** (`$pd\*`), mitte kaust ise – muidu tekiks olemasoleva keskhoidla sisse teine kaust `PolicyDefinitions\PolicyDefinitions`, mida redaktor ei loe.

Kohalikku `C:\Windows\PolicyDefinitions` kausta kirjutamiseks on vaja administraatori õigusi. Kui Windows ei luba faile üle kirjutada (omanik on *TrustedInstaller*), kopeeri ainult uued Chrome'i failid – Windowsi enda mallid on seal juba olemas.

![Skeem · keskhoidla PolicyDefinitions koos Chrome'i ja Edge'i mallidega](joonised/26-skeem-keskhoidla.png)

**Kontroll:** ava mis tahes GPO redaktoris → *Computer Configuration → Policies*. Kirje *Administrative Templates* juures on tekst **Policy definitions (ADMX files) retrieved from the central store** ja selle all on kaust **Google** (alamkaustad *Google Chrome*, *Google Chrome – Default Settings (users can override)*, *Google Update*). Sama kaust on ka *User Configuration → Policies → Administrative Templates* all.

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
4. **Uuenduste poliitika** (ainult arvutile, sest Google Update on arvutiteenus): samas GPO-s *Computer Configuration → Policies → Administrative Templates → Google → Google Update → Applications → Google Chrome* → **Update policy override** = *Enabled*, *Automatic silent updates only*.
5. **Esimese käivituse eelistused** (fail `initial_preferences`, vt ülesanne 6, samm 4) lisatakse samuti siia GPO-sse, sest fail kopeeritakse Chrome'i programmikausta.
6. WIN11-01 ja WIN11-02: `gpupdate /force` → **Y** (taaskäivitus).

**Kontroll:** Chrome on Start-menüüs mõlemas arvutis; `chrome://settings/help` näitab versiooni.

> **Chrome'i uuendamine.** Chrome uuendab end ise teenusega Google Update – uut MSI-faili ei pea GPO-sse iga kord lisama. MSI-paketti GPO-s uuendatakse ainult siis, kui on vaja muuta uute arvutite algversiooni.

#### Ülesanne 6. Chrome'i seaded kasutajatele (User Configuration)

Brauseri seaded määratakse **kasutajatele**: GPO lingitakse kasutajate OU-le ja seaded kehtivad kasutajal igas arvutis, kuhu ta sisse logib. Chrome loeb poliitikaid kahest kohast:

| GPO pool | Register | `chrome://policy` veerg *Applies to* |
| --- | --- | --- |
| *User Configuration* | `HKCU\Software\Policies\Google\Chrome` | *Current user* |
| *Computer Configuration* | `HKLM\Software\Policies\Google\Chrome` | *Machine* |

Kui sama seade on määratud mõlemas, **võidab arvuti poliitika**. Seepärast ära sea brauseri seadeid korraga arvuti- ja kasutaja-GPO-s.

**Nõutud tulemus:** Chrome avab kohe lehe `https://hkhk.edu.ee`, otsingumootor on Google, sisselogimist, sünkroonimist, vaikebrauseri küsimist ega tervitusekraane ei kuvata.

1. GPMC → paremklikk OU `Labor → Kasutajad` → **Create a GPO in this domain, and Link it here...** → `U_Chrome_Seaded` → **Edit**.
2. *User Configuration → Policies → Administrative Templates → **Google → Google Chrome***. Kui seadet kaustast ei leia, ava kaust **All Settings** ja sorteeri nime järgi.

   | Kaust → seade | Väärtus | Poliitika nimi (`chrome://policy`) |
   | --- | --- | --- |
   | *Startup, Home page and New Tab page* → **Configure the home page URL** | Enabled: `https://hkhk.edu.ee` | `HomepageLocation` |
   | *Startup, Home page and New Tab page* → **Use New Tab Page as homepage** | Disabled | `HomepageIsNewTabPage` |
   | *Startup, Home page and New Tab page* → **Action on startup** | Enabled: *Open a list of URLs* | `RestoreOnStartup` = 4 |
   | *Startup, Home page and New Tab page* → **URLs to open on startup** | Enabled → *Show...* → `https://hkhk.edu.ee` | `RestoreOnStartupURLs` |
   | **Show Home button on toolbar** | Enabled | `ShowHomeButton` |
   | *Default search provider* → **Enable the default search provider** | Enabled | `DefaultSearchProviderEnabled` |
   | *Default search provider* → **Default search provider name** | Enabled: `Google` | `DefaultSearchProviderName` |
   | *Default search provider* → **Default search provider search URL** | Enabled: `https://www.google.com/search?q={searchTerms}` | `DefaultSearchProviderSearchURL` |
   | **Browser sign in settings** | Enabled: *Disable browser sign-in* | `BrowserSignin` = 0 |
   | **Disable synchronization of data with Google** | Enabled | `SyncDisabled` |
   | **Set Chrome as Default Browser** | Disabled | `DefaultBrowserSettingEnabled` = false |
   | *Privacy Sandbox* → **Choose whether the Privacy Sandbox prompt can be shown to your users** | Disabled | `PrivacySandboxPromptEnabled` = false |
   | *Password manager* → **Enable saving passwords to the password manager** | Disabled | `PasswordManagerEnabled` = false |
   | *Extensions* → **Configure extension installation blocklist** | Enabled → *Show...* → `*` | `ExtensionInstallBlocklist` |

   Mida need seaded esimesel avamisel teevad:
   - *Action on startup* + *URLs to open on startup* – iga käivitus, ka esimene, avab `https://hkhk.edu.ee`.
   - *Default search provider* – otsing aadressiribalt läheb Google'isse. Kui otsingumootor on poliitikaga määratud, ei kuvata ka otsingumootori valikuekraani.
   - *Browser sign in settings* ja *Disable synchronization* – Chrome ei paku sisselogimist ega sünkroonimist.
   - *Set Chrome as Default Browser* = Disabled – kaob riba „Make Chrome your default browser“.
   - *Privacy Sandbox prompt* = Disabled – kaob reklaamiprivaatsuse teateaken.

   Laiendite keelunimekiri `*` keelab kõik laiendid. Lubatud laiendid lisatakse seadega *Configure extension installation allow list* (laiendi ID järgi).

3. Sulge redaktor.
4. **Esimese käivituse tervitusekraan.** Osa esmakäivituse ekraane (*Welcome to Chrome*, profiili loomine) ei ole poliitikaga juhitavad. Need lülitatakse välja failiga `initial_preferences` Chrome'i programmikaustas:
   - Loo AD1-l kaust `F:\Tarkvara\Chrome` ja sinna fail `initial_preferences` (ilma laiendita, kodeering UTF-8):

     ```json
     {
       "homepage": "https://hkhk.edu.ee",
       "homepage_is_newtabpage": false,
       "browser": { "show_home_button": true, "check_default_browser": false },
       "sync_promo": { "show_on_first_run_allowed": false },
       "distribution": {
         "skip_first_run_ui": true,
         "show_welcome_page": false,
         "suppress_first_run_default_browser_prompt": true,
         "import_bookmarks": false,
         "import_history": false,
         "import_search_engine": false,
         "make_chrome_default": false,
         "make_chrome_default_for_user": false
       },
       "first_run_tabs": [ "https://hkhk.edu.ee" ]
     }
     ```

   - GPO `C_Tarkvara_Chrome` → **Edit** → *Computer Configuration → Preferences → Windows Settings → **Files*** → *New → File*: *Action* **Update**, *Source file* `\\AD1\Tarkvara\Chrome\initial_preferences`, *Destination file* `C:\Program Files\Google\Chrome\Application\initial_preferences` → OK.

   Fail mõjub ainult **esimesel** käivitusel ehk kasutajale, kellel pole veel Chrome'i profiili. Testi uue kasutajaga või kustuta enne testi kasutaja profiil `%LOCALAPPDATA%\Google\Chrome\User Data`. Faili näidis on olemas ka Chrome Enterprise Bundle'i kaustas `Configuration`.

***Variant B: PowerShell (seaded)***

```powershell
$g = "U_Chrome_Seaded"; $k = "HKCU\Software\Policies\Google\Chrome"; $url = "https://hkhk.edu.ee"
New-GPO -Name $g | New-GPLink -Target "OU=Kasutajad,OU=Labor,DC=perenimi,DC=local"
Set-GPRegistryValue -Name $g -Key $k -ValueName HomepageLocation             -Type String -Value $url
Set-GPRegistryValue -Name $g -Key $k -ValueName HomepageIsNewTabPage         -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key $k -ValueName RestoreOnStartup             -Type DWord  -Value 4
Set-GPRegistryValue -Name $g -Key "$k\RestoreOnStartupURLs" -ValueName 1      -Type String -Value $url
Set-GPRegistryValue -Name $g -Key $k -ValueName ShowHomeButton               -Type DWord  -Value 1
Set-GPRegistryValue -Name $g -Key $k -ValueName DefaultSearchProviderEnabled -Type DWord  -Value 1
Set-GPRegistryValue -Name $g -Key $k -ValueName DefaultSearchProviderName    -Type String -Value "Google"
Set-GPRegistryValue -Name $g -Key $k -ValueName DefaultSearchProviderSearchURL -Type String -Value "https://www.google.com/search?q={searchTerms}"
Set-GPRegistryValue -Name $g -Key $k -ValueName BrowserSignin                -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key $k -ValueName SyncDisabled                 -Type DWord  -Value 1
Set-GPRegistryValue -Name $g -Key $k -ValueName DefaultBrowserSettingEnabled -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key $k -ValueName PrivacySandboxPromptEnabled  -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key $k -ValueName PasswordManagerEnabled       -Type DWord  -Value 0
Set-GPRegistryValue -Name $g -Key "$k\ExtensionInstallBlocklist" -ValueName 1 -Type String -Value "*"

# Uuenduste poliitika arvuti-GPO-sse: Chrome'i rakenduse ID; 3 = ainult automaatsed vaiksed uuendused
Set-GPRegistryValue -Name C_Tarkvara_Chrome -Key "HKLM\Software\Policies\Google\Update" `
  -ValueName "Update{8A69D345-D564-463C-AFF1-A69D9E530F96}" -Type DWord -Value 3
```

Loendiga seaded (*URLs to open on startup*, *blocklist*) on registris alamvõtmed, kus iga rida on eraldi väärtus nimega `1`, `2`, `3` jne.

#### Ülesanne 7. Kontroll kliendis

1. WIN11-01: logi sisse kasutajana OU-st `Labor → Kasutajad` (nt `liis.lepp`), kellel pole veel Chrome'i profiili. `gpupdate /force`, ava Chrome.
2. Chrome avaneb kohe lehega `https://hkhk.edu.ee` – tervitusekraani, sisselogimise pakkumist ega vaikebrauseri küsimust ei ole.
3. `chrome://policy` → **Reload policies**. Kõik seaded on olekus **OK**, *Source* = *Platform*, *Applies to* = *Current user*, *Level* = *Mandatory*.

   ![Skeem · chrome://policy: kasutaja poliitikad](joonised/26-skeem-chrome-policy.png)

4. Testid:
   - aadressiribale kirjutatud otsing avab Google'i tulemused; *Settings → Search engine* on hall ja märgitud *managed by your organization*;
   - tööriistaribal on kodunupp, see viib lehele `https://hkhk.edu.ee`;
   - *Settings → You and Google*: sisselogimine ja sünkroonimine pole võimalik;
   - paroolide salvestamine on keelatud; Chrome Web Store'is laiendi lisamine annab teate, et administraator on selle blokeerinud.
5. Registris (kasutaja seansis, mitte administraatorina): `reg query HKCU\Software\Policies\Google\Chrome /s`.
6. Logi sisse AD1-le domeeni administraatorina: konto ei asu OU-s `Kasutajad`, seega seadeid ei rakendu – see näitab, et GPO on seotud kasutajaga, mitte arvutiga.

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
gpresult /r /scope computer | Select-String 'C_Tarkvara|C_Oota'
Test-Path 'C:\Program Files\Google\Chrome\Application\initial_preferences'
```

Kasutaja seaded kontrolli **tavakasutaja** seansis (ilma administraatoriõigusteta), sest `HKCU` on sisseloginud kasutaja register:

```powershell
$c = Get-ItemProperty 'HKCU:\Software\Policies\Google\Chrome' -ErrorAction SilentlyContinue
"{0,-16} {1}" -f 'Kodulehekülg', $(if ($c.HomepageLocation -eq 'https://hkhk.edu.ee') { 'OK' } else { 'VIGA' })
"{0,-16} {1}" -f 'Otsingumootor',  $(if ($c.DefaultSearchProviderName -eq 'Google') { 'OK' } else { 'VIGA' })
"{0,-16} {1}" -f 'Sisselogimine',  $(if ($c.BrowserSignin -eq 0) { 'OK keelatud' } else { 'VIGA' })
"{0,-16} {1}" -f 'Paroolihaldur',  $(if ($c.PasswordManagerEnabled -eq 0) { 'OK keelatud' } else { 'VIGA' })
gpresult /r /scope user | Select-String 'U_Chrome'
```

#### Tõrkeotsing

| Sümptom | Põhjus ja lahendus |
| --- | --- |
| `gpupdate` ütleb, et vaja taaskäivitust, kuid pärast seda programmi pole | Arvuti ei oodanud võrku: kontrolli `C_Oota_Vorku`, taaskäivita veel kord. Kiire käivitus (*Fast startup*) ei loe väljalülitamist taaskäivituseks – kasuta **Restart**. |
| *Application* logis viga, *Application Management Group Policy*: *the installation source for this product is not available* | Paketi tee on kohalik (`F:\...`) või arvutikontol pole jagamisele lugemisõigust. Kasuta UNC-teed, kontrolli jagamis- ja NTFS-õigusi. |
| GPO redaktoris pole kausta **Google** | ADMX/ADML pole keskhoidlas või puudub `google.admx`. Kontrolli, et `en-US\*.adml` oleks olemas. |
| GPO redaktor annab ADMX-i laadimisel vea | Keskhoidlas on erinevate versioonide failid või puudub ADML. Kopeeri sama bundle'i kõik kolm ADMX- ja ADML-faili korraga. |
| `chrome://policy` on tühi | `gpupdate /force` ja *Reload policies*. Kontrolli kasutaja seansis `reg query HKCU\Software\Policies\Google\Chrome`. Kui register on tühi, ei rakendunud GPO: kas kasutaja on OU-s `Kasutajad`? (`gpresult /r /scope user`) |
| Seade on `chrome://policy` lehel, kuid olek *Ignored* või väärtus teine | Sama seade on määratud ka arvuti-GPO-s (`HKLM`) – arvuti poliitika võidab. Eemalda seade ühest kohast. |
| Esimesel avamisel kuvatakse ikka tervitusekraan | Kasutajal oli Chrome'i profiil juba olemas või `initial_preferences` puudub programmikaustas. Kontrolli faili olemasolu ja testi uue kasutajaga. |
| Poliitika olek *Error* | Vale väärtuse tüüp, nt URL-i loend sisestatud ühe tekstina. Loendi seadetes (*Show...*) iga URL eraldi reale. |
| Turvafiltriga GPO ei rakendu kellelegi | *Delegation* vahekaardil puudub *Authenticated Users – Read* või arvutit pole pärast rühma lisamist taaskäivitatud. |

#### Esitamine ja hindamine (labor 26A)

| Kriteerium | Punktid |
| --- | --- |
| Jagatud kaust ja õigused (UNC, arvutikontod saavad lugeda) | 10 |
| Chrome'i mallid kohalikus kaustas ja keskhoidlas (GPMC kuvatõmmis: *retrieved from the central store* + kaust Google) | 15 |
| 7-Zip ja Chrome paigaldatud GPO-ga (kontrollskripti väljund mõlemast kliendist) | 25 |
| `U_Chrome_Seaded`: Chrome avaneb lehega hkhk.edu.ee ilma esmakäivituse ekraanideta, otsing Google; `chrome://policy` kuvatõmmis (*Current user*, OK) | 25 |
| Turvafilter ja eemaldamine WIN11-02-st (`gpresult` + kuvatõmmis) | 15 |
| Kontrollküsimused | 10 |

---

### Labor 26B (iseseisev). Microsoft Edge ADMX-mallid ja seaded

**Eesmärk:** lisada Microsoft Edge'i haldusmallid keskhoidlasse ja seadistada Edge GPO-ga ilma samm-sammulise juhendita. Kasuta labori 26A oskusi.

**Ülesanded:**

1. **Mallid.** Laadi alla Microsoft Edge'i poliitikafail (26.2) ja paki see lahti (CAB-is on ZIP, paki ka see lahti). Lahtipakitud kaustas on alamkaust `windows\admx` – sealt kopeeritakse mallid AD1 kohalikku mallikausta `C:\Windows\PolicyDefinitions` ja seejärel keskhoidlasse (sama põhimõte nagu labori 26A ülesandes 2).

   **Kust kuhu kopeerida** (`<lahtipakitud>` = kaust, kuhu poliitikafaili lahti pakkisid, nt `C:\Install\MicrosoftEdgePolicyTemplates`):

   | Mida | Kust | Kuhu |
   | --- | --- | --- |
   | `msedge.admx`, `msedgeupdate.admx`, `msedgewebview2.admx` | `<lahtipakitud>\windows\admx\` | `C:\Windows\PolicyDefinitions\` |
   | `msedge.adml`, `msedgeupdate.adml`, `msedgewebview2.adml` | `<lahtipakitud>\windows\admx\en-US\` | `C:\Windows\PolicyDefinitions\en-US\` |
   | eestikeelsed `*.adml` (kui kaust on olemas) | `<lahtipakitud>\windows\admx\et-EE\` | `C:\Windows\PolicyDefinitions\et-EE\` |
   | kogu kausta `C:\Windows\PolicyDefinitions` sisu | `C:\Windows\PolicyDefinitions\` | keskhoidla `\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions\` |

   ![Kuvatõmmis · Edge'i mallid: vasakul sihtkaust C:\Windows\PolicyDefinitions, paremal lähtekaust windows\admx](joonised/26-kuvatommis-edge-admx-kopeerimine.png)

   *Kuvatõmmis: vasakul AD1 kaust `C:\Windows` ja selles `PolicyDefinitions` (sihtkoht), paremal lahtipakitud poliitikafaili kaust `windows\admx` (lähe) – valitud on kolm kopeeritavat faili `msedge.admx`, `msedgeupdate.admx`, `msedgewebview2.admx`. Keelekaustadest (`en-US`, `et-EE`) kopeeritakse samanimelised `.adml` failid PolicyDefinitions'i samanimelistesse alamkaustadesse.*

   PowerShellis:

   ```powershell
   $e  = "C:\Install\MicrosoftEdgePolicyTemplates\windows\admx"   # lahtipakitud poliitikafail
   $pd = "C:\Windows\PolicyDefinitions"
   Copy-Item "$e\msedge*.admx" -Destination $pd
   Copy-Item "$e\en-US\msedge*.adml" -Destination "$pd\en-US"
   if (Test-Path "$e\et-EE") { New-Item "$pd\et-EE" -ItemType Directory -Force | Out-Null; Copy-Item "$e\et-EE\msedge*.adml" -Destination "$pd\et-EE" }
   $kh = "\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions"
   New-Item $kh -ItemType Directory -Force | Out-Null
   Copy-Item "$pd\*" -Destination $kh -Recurse -Force
   ```

   Muster `msedge*` hõlmab kõiki kolme faili (`msedge`, `msedgeupdate`, `msedgewebview2`).

   **Kontroll:** GPO redaktoris on *Administrative Templates* all kaustad **Microsoft Edge**, **Microsoft Edge – Default Settings (users can override)** ja **Microsoft Edge WebView2**. Kaust **Microsoft Edge Update** on ainult *Computer Configuration* all, sest uuendused on arvutiseade.

   ![Kuvatõmmis · GPO redaktor: User Configuration → Policies → Administrative Templates → Microsoft Edge ja selle alamkaustad](joonised/26-kuvatommis-edge-gpo-kaustad.png)

   *Kuvatõmmis: GPO redaktor pärast mallide kopeerimist. Vasakul puus on **User Configuration → Policies → Administrative Templates: Policy definitions (ADMX files) retrieved from the central store** all uued kaustad **Microsoft Edge**, **Microsoft Edge – Default Settings (users can override)** ja **Microsoft Edge WebView2** (kaks Google'i kausta on labori 26A Chrome'i mallidest). Paremal on Microsoft Edge'i alamkaustad – need on järgmise tabeli veerus „Kaust”. Kui kausta nimes on „retrieved from the central store”, tulevad mallid keskhoidlast ja kopeerimine õnnestus. Kui Edge'i kaustu pole, sulge redaktor ja ava GPO uuesti.*

2. **GPO.** Loo kasutaja-GPO `U_Edge_Seaded`, lingi OU-le `Labor → Kasutajad`, ja määra *User Configuration → Policies → Administrative Templates → Microsoft Edge* all **kohustuslikud** seaded:

   | Kaust (*Microsoft Edge* all) | Seade | Väärtus | Poliitika nimi |
   | --- | --- | --- | --- |
   | *Startup, home page and new tab page* | **Action to take on Microsoft Edge startup** | Enabled: *Open a list of URLs* | `RestoreOnStartup` = 4 |
   | *Startup, home page and new tab page* | **Sites to open when the browser starts** | Enabled → *Show...* → `https://hkhk.edu.ee` | `RestoreOnStartupURLs` |
   | *Startup, home page and new tab page* | **Configure the home page URL** | Enabled: `https://hkhk.edu.ee` | `HomepageLocation` |
   | *Startup, home page and new tab page* | **Set the new tab page as the home page** | Disabled | `HomepageIsNewTabPage` |
   | *Startup, home page and new tab page* | **Show Home button on toolbar** | Enabled | `ShowHomeButton` |
   | *Default search provider* | **Enable the default search provider** | Enabled | `DefaultSearchProviderEnabled` |
   | *Default search provider* | **Default search provider name** | Enabled: `Google` | `DefaultSearchProviderName` |
   | *Default search provider* | **Default search provider search URL** | Enabled: `https://www.google.com/search?q={searchTerms}` | `DefaultSearchProviderSearchURL` |
   | *Microsoft Edge* (juurkaust) | **Browser sign-in settings** | Enabled: *Disable browser sign-in* | `BrowserSignin` = 0 |
   | *Microsoft Edge* (juurkaust) | **Disable synchronization of data using Microsoft sync services** | Enabled | `SyncDisabled` |
   | *Microsoft Edge* (juurkaust) | **Hide the First-run experience and splash screen** | Enabled | `HideFirstRunExperience` |
   | *Microsoft Edge* (juurkaust) | **Configure InPrivate mode availability** | Enabled: *InPrivate mode disabled* | `InPrivateModeAvailability` = 1 |
   | *Password manager and protection* | **Enable saving passwords to the password manager** | Disabled | `PasswordManagerEnabled` |
   | *SmartScreen settings* | **Configure Microsoft Defender SmartScreen** | Enabled | `SmartScreenEnabled` |
   | *SmartScreen settings* | **Prevent bypassing Microsoft Defender SmartScreen prompts for sites** | Enabled | `PreventSmartScreenPromptOverride` |
   | *Extensions* | **Control which extensions cannot be installed** | Enabled → *Show...* → `*` | `ExtensionInstallBlocklist` |

   **Kuidas tabelit lugeda:** veerg **Kaust** näitab, millise alamkausta all seade asub. Näiteks rida *Startup, home page and new tab page* tähendab: vasakul puus *User Configuration → Policies → Administrative Templates → Microsoft Edge* → kaust **Startup, home page and new tab page** (kaustad on tähestiku järjekorras, see kaust on loendi lõpus). Paremal kuvatakse selle kausta seaded. Ava seade topeltklikiga, vali **Enabled** või **Disabled** ja määra väärtus. Kui veerus on *Microsoft Edge* (juurkaust), asub seade otse kausta *Microsoft Edge* all (alamkaustade järel), mitte üheski alamkaustas.

   ![Kuvatõmmis · kaust Startup, home page and new tab page ja selle seaded](joonised/26-kuvatommis-edge-startup-kaust.png)

   *Kuvatõmmis: vasakul on valitud kaust **Startup, home page and new tab page**, paremal on selle 21 seadet. Siin on tabeli esimesed viis seadet: **Action to take on Microsoft Edge startup**, **Sites to open when the browser starts**, **Configure the home page URL**, **Set the new tab page as the home page** ja **Show Home button on toolbar**. Veerus State on Not configured seni, kuni seadet pole muudetud; pärast seadistamist on seal Enabled või Disabled. Seade Sites to open when the browser starts töötab ainult koos seadega Action to take on Microsoft Edge startup = Open a list of URLs.*

   Edge'i malli uuemates versioonides võib Microsoft seadeid kaustade vahel ümber tõsta. Kui seadet tabelis toodud kaustast ei leia, kasuta otsingut: GPO redaktori tööriistaribal lehtri ikoon (*Filter Options*) → **Enable Keyword Filters** → *Filter for word(s)* nt `sign-in` või `InPrivate`, *Within*: **Policy Setting Title** → OK. Seejärel ava *Microsoft Edge* all kaust **All Settings** – seal on näha ainult otsingule vastavad seaded. Filtri lülitad välja sama ikooniga.

   Uuenduste poliitika on arvutiseade: loo arvuti-GPO `C_Edge_Update` (OU `Arvutid`) → *Computer Configuration → … → Microsoft Edge Update → Applications → Microsoft Edge* → **Update policy override** = *Always allow updates (recommended)*.

3. **Soovituslik seade.** Kaustas *Microsoft Edge – Default Settings (users can override)* määra **Set download directory** = `C:\Allalaadimised` (või muu kaust). Näita, et kasutaja saab seda Edge'i seadetes muuta, kuid kohustuslikku kodulehte mitte.
4. **Kontroll WIN11-01-s:**
   - `edge://policy` → *Reload policies*: kõik seaded olekus OK; vaata veergu *Level* (*Mandatory* / *Recommended*).
   - Ctrl+Shift+N ei ava InPrivate-akent.
   - SmartScreeni testleht `https://demo.smartscreen.msft.net/` → hoiatust ei saa mööda minna (*Continue to the unsafe site* puudub).
   - Laiendi lisamine Edge Add-ons lehelt on keelatud.
   - Edge avaneb esimesel käivitusel kohe lehega `https://hkhk.edu.ee`, ilma tervitusekraanita; otsing aadressiribalt läheb Google'isse.
   - kasutaja seansis `reg query HKCU\Software\Policies\Microsoft\Edge /s`.
5. **Võrdlus.** Pane kõrvuti `chrome://policy` ja `edge://policy`. Millised poliitikanimed on samad? Miks? (Vihje: mõlemad brauserid on ehitatud Chromiumi baasil.)
6. **Lisaülesanne (valikuline): Microsofti turvabaasjoon.** Laadi alla *Microsoft Security Compliance Toolkit* paketist Edge'i baasjoon (*Microsoft Edge v… Security Baseline*). Loo tühi GPO `C_Edge_Baasjoon`, paremklikk → **Import Settings...** → vali baasjooni kaust `GPOs`. Võrdle GPMC *Settings* aruandes, millised seaded baasjoon määrab ja kas mõni läheb vastuollu `U_Edge_Seaded`-iga. Baasjoon on arvutipoliitika – kumb võidab, kui sama seade on mõlemas, ja miks?

**Esitamine (labor 26B):** GPMC kuvatõmmis Edge'i kaustadest redaktoris, `edge://policy` kuvatõmmis, testide kuvatõmmised (InPrivate, SmartScreen, laiend), vastus ülesandele 5.

| Kriteerium | Punktid |
| --- | --- |
| Mallid keskhoidlas, kõik neli Edge'i kausta nähtavad | 20 |
| `U_Edge_Seaded`: kõik kohustuslikud seaded olekus OK, kodulehekülg ja otsing õiged | 40 |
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
6. Miks on brauseri seaded kasutaja-GPO-s, aga Chrome'i paigaldus ja uuenduste poliitika arvuti-GPO-s? Mis juhtub, kui sama seade on mõlemas?
7. Mis vahe on kohustuslikul ja soovituslikul brauseri poliitikal? Kuidas need `edge://policy` lehel erinevad?
8. Miks ei lisata Chrome'i iga uut versiooni GPO-sse uue MSI-paketina? Kuidas Chrome'i uuendusi siis juhitakse?
9. Mis juhtub programmiga, kui arvuti eemaldatakse GPO turvafiltrist? Millest see sõltub?

### Allikad

- 7-Zip: Download (`https://www.7-zip.org/download.html`) – MSI-paigaldaja x64.
- Google: *Download Chrome Enterprise Bundle*, *Set Chrome browser policies on managed PCs* ja *Use initial preferences for Chrome browser* (Chrome Enterprise ja Education Help).
- Google: *Chrome Enterprise policy list* (`https://chromeenterprise.google/policies/`).
- Microsoft Learn: *Configure Microsoft Edge policy settings on Windows devices* ja *Microsoft Edge – Policies*, *Microsoft Edge – Update policies*.
- Microsoft Learn: *Use Group Policy to remotely install software* ja *Create and manage the Central Store for Group Policy Administrative Templates in Windows*.
- Microsoft: *Security Compliance Toolkit* (Microsoft Edge Security Baseline).

---

[← 25. Administraatorite tasemed](25-administraatorite-tasemed.md) · [Sisukord](../README.md)
