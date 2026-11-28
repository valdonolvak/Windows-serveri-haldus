## 23. Iseseisev labor: 20 olulisemat turvalisuse GPO-d

**Eesmärk:** seadistada rühmapoliitikaga 20 kõige olulisemat Windows Serveri ja Windows 11 turvaseadet, mõista, millise ründe vastu igaüks kaitseb, ning kontrollida, et need päriselt kehtivad.

**Õpiväljundid.** Labori lõpuks õppija:

- teab, milliseid ründeid (paroolide arvamine, NTLM-relee, mandaatide vargus LSASS-ist, LLMNR-i võltsimine, külgliikumine kohaliku administraatoriga) iga seade takistab;
- loob ja lingib turva-GPO-d õigetele OU-dele ning eristab domeeni-, DC- ja kliendipoliitikat;
- kontrollib seadete mõju (`gpresult`, `auditpol`, register, sündmuste logid, kontrollskript);
- oskab muudatust ohutult katsetada (hetktõmmis, GPO varukoopia, auditirežiim enne jõustamist).

**Aeg:** umbes 4–6 akadeemilist tundi. **Masinad:** AD1, AD2 (domeenikontrollerid), WIN11-01, WIN11-02. **Tööviis:** iseseisev; iga ülesande lõpus on kontroll.

> **NB! Enne alustamist tee kõigist masinatest Proxmoxis hetktõmmis** (*VM → Snapshots → Take Snapshot*, nt `enne-turva-gpo`). Mitu seadet (NTLM-i piiramine, LDAP-i allkirjastamine, tulemüür, LSA kaitse) võivad vanema tarkvara või vale seadistuse korral ühendused katkestada. Laboris on see õppimise osa, tootmises tehakse sama järk-järgult ja auditirežiimis.

> **NB!** Seaded tehakse GUI-s (GPMC → *Edit*). Kus see on mõistlik, on juures ka PowerShelli käsk. Piisab ühest viisist.

### 23.1 Ülevaade: 20 seadet

| Nr | Seade | GPO | Millise ohu vastu |
| --- | --- | --- | --- |
| 1 | Paroolipoliitika (pikkus 14, keerukus, ajalugu) | Default Domain Policy | lihtsate paroolide arvamine |
| 2 | Kontode lukustamine (10 katset / 15 min) | Default Domain Policy | paroolide äraarvamine (*brute force*, *password spraying*) |
| 3 | Täpsem auditipoliitika ja logide suurus | C_Turva_Baas | rünne jääb märkamata, logi kirjutatakse üle |
| 4 | Käsurida protsessi loomise sündmuses (4688) | C_Turva_Baas | ei tea, mida ründaja käivitas |
| 5 | PowerShelli skriptiplokkide logimine (4104) | C_Turva_Baas | pahatahtlik PowerShell jääb nähtamatuks |
| 6 | SMB allkirjastamine (server ja klient) | C_Turva_Baas | NTLM-relee, SMB liikluse muutmine (MITM) |
| 7 | SMBv1 väljas | C_Turva_Baas | vanad haavatavused (WannaCry, EternalBlue) |
| 8 | Ainult NTLMv2, LM-räsi ei salvestata | C_Turva_Baas | nõrkade LM/NTLMv1 räside murdmine |
| 9 | Anonüümse ligipääsu piiramine | C_Turva_Baas | kontode ja jagamiste loetlemine ilma paroolita |
| 10 | LSA kaitse (RunAsPPL) ja WDigest väljas | C_Turva_Baas | paroolide/räside lugemine LSASS-i mälust (Mimikatz) |
| 11 | LLMNR ja mDNS väljas | C_Turva_Baas | nimepäringu võltsimine ja räside püüdmine (Responder) |
| 12 | Windows Defenderi tulemüür kõigis profiilides | C_Turva_Baas | avatud teenused, külgliikumine |
| 13 | Kaugtöölaud: NLA, kõrge krüpteering, parool alati | C_Turva_Baas | RDP ründed ja seansi ülevõtmine |
| 14 | Kasutajakonto kontroll (UAC) | C_Turva_Baas | õiguste märkamatu tõstmine |
| 15 | Interaktiivne sisselogimine: lukk 15 min, hoiatus, viimast kasutajat ei näidata | C_Turva_Baas | järelevalveta arvuti, kasutajanimede paljastamine |
| 16 | Microsoft Defender Antivirus ja ASR-reeglid | C_Turva_Baas | pahavara, mandaatide vargus, veebikestad |
| 17 | LDAP allkirjastamine ja kanalisidumine | C_Turva_DC | LDAP-relee ja MITM domeenikontrolleri vastu |
| 18 | Prindispuuler domeenikontrolleril väljas | C_Turva_DC | PrintNightmare, sunnitud autentimine (*coercion*) |
| 19 | Windows LAPS (unikaalne kohaliku admini parool) | C_Turva_Kliendid | ühe parooliga kõigisse arvutitesse (*pass-the-hash*) |
| 20 | Kohalike kontode võrgu- ja RDP-sisselogimise keeld | C_Turva_Kliendid | külgliikumine kohaliku administraatoriga |
| 21 *(lisa)* | Kohalike administraatorite rühm (GPP): ainult `Domain Admins` ja `DL_Kohalikud_Adminid` | C_Kohalikud_Adminid | kasutajatel administraatoriõigused, pahavara ja mandaatide vargus |

### 23.2 GPO-de plaan

| GPO | Lingitakse | Seaded | Miks eraldi |
| --- | --- | --- | --- |
| **Default Domain Policy** | domeen `perenimi.local` | 1–2 | Domeenikontode parooli- ja lukustuspoliitika kehtib **ainult domeeni tasemel** lingitud GPO-st (erand: *Fine-Grained Password Policy*, peatükk 7.3) |
| **C_Turva_Baas** | OU `Domain Controllers` **ja** OU `Labor → Arvutid` | 3–16 | Ühine baastase serveritele ja klientidele |
| **C_Turva_DC** | OU `Domain Controllers` | 17–18 | Ainult domeenikontrolleritele mõeldud seaded |
| **C_Turva_Kliendid** | OU `Labor → Arvutid` | 19–20 | Kohalikud kontod on ainult liikmesarvutites (DC-l kohalikke kontosid pole) |
| **C_Kohalikud_Adminid** | OU `Labor → Arvutid` (**mitte** DC-dele) | 21 | Eraldi GPO: erandid turvafiltriga, vajadusel lihtne välja lülitada |

Arvutiseaded mõjuvad arvutiobjektidele: kontrolli, et WIN11-01 ja WIN11-02 asuvad OU-s `Labor → Arvutid` (või selle alam-OU-s).

### Ülesanne 1. Ettevalmistus ja lähteolukord

1. Tee hetktõmmised (vt NB üleval).
2. Varunda olemasolevad GPO-d AD1-l:

   ```powershell
   New-Item C:\GPO-varukoopia -ItemType Directory -Force | Out-Null
   Backup-GPO -All -Path C:\GPO-varukoopia
   ```

3. Salvesta lähteolukord. Käivita ülesande 7 kontrollskript **enne** muudatusi AD1-l ja WIN11-01-l ning salvesta tulemus (`... | Out-File C:\enne.txt`). Võrdled seda lõpus.
4. Loo AD1-l GPMC-s (*Group Policy Objects → New*) tühjad GPO-d `C_Turva_Baas`, `C_Turva_DC`, `C_Turva_Kliendid` ja lingi need tabeli 23.2 järgi (*paremklikk OU → Link an Existing GPO...*). PowerShellis:

   ```powershell
   $dc = "OU=Domain Controllers,DC=perenimi,DC=local"
   $arv = "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
   New-GPO C_Turva_Baas     | New-GPLink -Target $dc
   New-GPLink -Name C_Turva_Baas -Target $arv
   New-GPO C_Turva_DC       | New-GPLink -Target $dc
   New-GPO C_Turva_Kliendid | New-GPLink -Target $arv
   New-GPO C_Kohalikud_Adminid | New-GPLink -Target $arv   # lisaseade 21; sisu tehakse GUI-s
   ```

**Kontroll:** GPMC-s on OU `Domain Controllers` all lingid `C_Turva_Baas` ja `C_Turva_DC`, OU `Arvutid` all `C_Turva_Baas` ja `C_Turva_Kliendid`.

### Ülesanne 2. Default Domain Policy (seaded 1–2)

GPMC → *Default Domain Policy* → *Edit* → *Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies*.

**1. Paroolipoliitika** (*Password Policy*)

| Seade | Väärtus |
| --- | --- |
| Minimum password length | **14** |
| Password must meet complexity requirements | **Enabled** |
| Enforce password history | **24** |
| Minimum password age | **1** päev |
| Maximum password age | **0** (ei aegu) või asutuse nõue |
| Store passwords using reversible encryption | **Disabled** |

Miks: pikkus on paroolis kõige olulisem. Microsofti turvabaas ei nõua enam regulaarset vahetamist (sunnitud vahetamine viib ennustatavate paroolideni) – parool vahetatakse lekke korral. Minimaalne vanus 1 päev takistab ajaloo „läbikerimist“.

**2. Kontode lukustamine** (*Account Lockout Policy*)

| Seade | Väärtus |
| --- | --- |
| Account lockout threshold | **10** vale katset |
| Account lockout duration | **15** minutit |
| Reset account lockout counter after | **15** minutit |

Miks: piirab paroolide äraarvamist. Liiga madal lävi (nt 3) laseb ründajal kasutajaid meelega lukustada (teenusetõkestus).

PowerShellis (sama tulemus domeeni vaikepoliitikas):

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity perenimi.local -MinPasswordLength 14 -ComplexityEnabled $true `
  -PasswordHistoryCount 24 -MinPasswordAge 1.00:00:00 -MaxPasswordAge 0 -ReversibleEncryptionEnabled $false `
  -LockoutThreshold 10 -LockoutDuration 00:15:00 -LockoutObservationWindow 00:15:00
Get-ADDefaultDomainPasswordPolicy
```

### Ülesanne 3. C_Turva_Baas (seaded 3–16)

GPMC → `C_Turva_Baas` → *Edit*. Kõik teed algavad **Computer Configuration → Policies**. „Security Options“ = *Windows Settings → Security Settings → Local Policies → Security Options*.

**3. Täpsem auditipoliitika ja logide suurus**

*Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies*:

| Kategooria → alamkategooria | Väärtus |
| --- | --- |
| Account Logon → Credential Validation | Success, Failure |
| Account Logon → Kerberos Authentication Service | Success, Failure (mõjub DC-l) |
| Account Logon → Kerberos Service Ticket Operations | Success, Failure (mõjub DC-l) |
| Account Management → User Account Management | Success, Failure |
| Account Management → Security Group Management | Success |
| Account Management → Computer Account Management | Success |
| Detailed Tracking → Process Creation | Success |
| DS Access → Directory Service Changes | Success (mõjub DC-l) |
| Logon/Logoff → Logon | Success, Failure |
| Logon/Logoff → Account Lockout | Failure |
| Logon/Logoff → Special Logon | Success |
| Logon/Logoff → Group Membership | Success |
| Object Access → Removable Storage | Success, Failure |
| Policy Change → Audit Policy Change | Success |
| Policy Change → Authentication Policy Change | Success |
| Privilege Use → Sensitive Privilege Use | Success, Failure |
| System → Security System Extension | Success |
| System → System Integrity | Success, Failure |

Lisaks Security Options: **Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings** = **Enabled** (muidu võib vana kategooriapõhine poliitika täpsema üle kirjutada).

Logide suurus: *Administrative Templates → Windows Components → Event Log Service*:

- *Security → Specify the maximum log file size (KB)* = **Enabled, 196608**
- *Application* ja *System → Specify the maximum log file size (KB)* = **Enabled, 32768**

Miks: vaikimisi 20 MB turvalogi kirjutatakse hõivatud DC-l üle tundidega; ilma auditita pole intsidendi korral midagi uurida.

**4. Käsurida protsessi loomise sündmuses**

*Administrative Templates → System → Audit Process Creation* → **Include command line in process creation events** = **Enabled**.

Miks: sündmus 4688 näitab siis ka käivitatud käsu argumente (nt `powershell -enc ...`). Vajab seadet 3 (*Process Creation*).

**5. PowerShelli logimine**

*Administrative Templates → Windows Components → Windows PowerShell*:

- **Turn on PowerShell Script Block Logging** = **Enabled** (sündmus 4104 logis *Microsoft-Windows-PowerShell/Operational*)
- **Turn on Module Logging** = **Enabled**, *Module Names*: `*`

Miks: ründajad kasutavad sageli PowerShelli; skriptiplokkide logi salvestab ka hägustatud ja kodeeritud skriptide tegeliku sisu.

**6. SMB allkirjastamine**

Security Options:

- **Microsoft network server: Digitally sign communications (always)** = **Enabled**
- **Microsoft network client: Digitally sign communications (always)** = **Enabled**

Miks: allkirjastatud SMB-d ei saa vahelt muuta ega NTLM-releega ümber suunata. (Windows 11 24H2 ja Server 2025 nõuavad seda vaikimisi; Server 2022 ja Windows 11 23H2 puhul tuleb see ise sisse lülitada.)

**7. SMBv1 väljas**

Windows Server 2022 ja Windows 11 ei paigalda SMBv1-te vaikimisi. Kontrolli ja keela see igaks juhuks GPO-ga: *Preferences → Windows Settings → Registry → New → Registry Item*: Action **Update**, Hive `HKEY_LOCAL_MACHINE`, Key `SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters`, Value name `SMB1`, Type **REG_DWORD**, Value **0**.

Kontroll: serveris `Get-WindowsFeature FS-SMB1` (*Installed* = False), kliendis `Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol` (*Disabled*), mõlemas `Get-SmbServerConfiguration | Select EnableSMB1Protocol` (*False*).

**8. Ainult NTLMv2, LM-räsi ei salvestata**

Security Options:

- **Network security: LAN Manager authentication level** = **Send NTLMv2 response only. Refuse LM & NTLM**
- **Network security: Do not store LAN Manager hash value on next password change** = **Enabled**

Miks: LM ja NTLMv1 räsid murtakse minutitega. Kaasaegne Windows kasutab niikuinii Kerberost või NTLMv2-d; see seade keelab vanad variandid ka siis, kui keegi neid pakub.

**9. Anonüümse ligipääsu piiramine**

Security Options:

- **Network access: Do not allow anonymous enumeration of SAM accounts and shares** = **Enabled**
- **Network access: Restrict anonymous access to Named Pipes and Shares** = **Enabled**
- **Network access: Let Everyone permissions apply to anonymous users** = **Disabled**

Miks: ilma nende seadeteta saab parooli teadmata küsida kasutajate ja jagamiste nimekirja (*null session*) – see on rünnaku esimene luuresamm.

**10. LSA kaitse ja WDigest väljas**

- **LSA kaitse:** *Administrative Templates → System → Local Security Authority* → **Configures LSASS to run as a protected process** = **Enabled: Enabled with UEFI Lock**. See poliitika on Windows 11 22H2 (ja uuemates) haldusmallides; kui AD1 GPMC-s seda kausta pole, kasuta GPP-d: *Preferences → Windows Settings → Registry*: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, value `RunAsPPL`, REG_DWORD **1**.
- **WDigest:** *Preferences → Windows Settings → Registry*: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest`, value `UseLogonCredential`, REG_DWORD **0**.

Miks: LSA kaitse ei lase isegi administraatori õigustes töötaval programmil LSASS-i mälu lugeda (Mimikatz). WDigest hoiaks muidu paroole mälus avatekstina; tänapäeva Windowsis on see vaikimisi väljas, GPO tagab, et keegi seda tagasi sisse ei lülita.

> **Hoiatus:** UEFI lukuga LSA kaitse salvestatakse Secure Booti korral püsivarasse – selle väljalülitamiseks ei piisa GPO eemaldamisest (vaja on Microsofti eraldi tööriista). Laboris tagab tagasitee hetktõmmis. Seade jõustub pärast **taaskäivitust**.

**11. LLMNR ja mDNS väljas**

- *Administrative Templates → Network → DNS Client* → **Turn off multicast name resolution** = **Enabled** (LLMNR)
- *Preferences → Windows Settings → Registry*: `HKLM\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters`, value `EnableMDNS`, REG_DWORD **0** (mDNS)

Miks: kui DNS nime ei leia, küsib Windows kogu võrgust LLMNR/mDNS-iga; ründaja vastab „see olen mina“ ja püüab kinni kasutaja NTLM-räsi (tööriist Responder). Domeenis lahendab nimesid DNS, seega multicast-nimelahendust pole vaja. (NetBIOS-i nimelahendus lülitatakse välja võrgukaardi või DHCP valikuga, mitte GPO-ga.)

**12. Windows Defenderi tulemüür**

*Windows Settings → Security Settings → Windows Defender Firewall with Advanced Security* → *Windows Defender Firewall Properties*. Iga profiili (**Domain**, **Private**, **Public**) vahekaardil:

- *Firewall state*: **On (recommended)**
- *Inbound connections*: **Block (default)**; *Outbound connections*: **Allow (default)**
- *Logging → Customize*: *Size limit* **16384** KB, *Log dropped packets* **Yes**

Miks: tulemüür peab olema sees ka siis, kui keegi selle kohapeal välja lülitaks. Sissetulevad ühendused lubatakse ainult rollide ja teenuste reeglitega (AD, DNS, SMB jne loovad need ise).

**13. Kaugtöölaua turvalisus**

*Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Security*:

- **Require user authentication for remote connections by using Network Level Authentication** = **Enabled**
- **Set client connection encryption level** = **Enabled: High Level**
- **Always prompt for password upon connection** = **Enabled**
- **Require secure RPC communication** = **Enabled**

Ja *… → Session Time Limits* → **Set time limit for disconnected sessions** = **Enabled: 1 hour**.

Miks: NLA nõuab autentimist enne, kui server seansi avab (vähendab ründepinda ja teenusetõkestust); salvestatud paroolid ei ava seanssi automaatselt; unustatud lahtiühendatud seansid suletakse.

**14. Kasutajakonto kontroll (UAC)**

Security Options:

- **User Account Control: Admin Approval Mode for the Built-in Administrator account** = **Enabled**
- **User Account Control: Run all administrators in Admin Approval Mode** = **Enabled**
- **User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode** = **Prompt for consent on the secure desktop**
- **User Account Control: Behavior of the elevation prompt for standard users** = **Automatically deny elevation requests**
- **User Account Control: Detect application installations and prompt for elevation** = **Enabled**

Miks: administraator töötab tavaõigustega ja õigused tõstetakse ainult teadliku kinnitusega turvalisel töölaual, mida teised programmid ei saa juhtida.

**15. Interaktiivne sisselogimine**

Security Options:

- **Interactive logon: Machine inactivity limit** = **900** sekundit
- **Interactive logon: Don't display last signed-in** = **Enabled**
- **Interactive logon: Do not require CTRL+ALT+DEL** = **Disabled**
- **Interactive logon: Message title for users attempting to log on** = `Hoiatus`
- **Interactive logon: Message text for users attempting to log on** = `See süsteem on mõeldud ainult volitatud kasutajatele. Tegevusi logitakse.`

Miks: järelevalveta arvuti lukustub ise; sisselogimisaken ei paljasta kasutajanimesid; hoiatustekst on paljudes riikides vajalik, et väärkasutust saaks hiljem menetleda.

**16. Microsoft Defender Antivirus ja ASR-reeglid**

*Administrative Templates → Windows Components → Microsoft Defender Antivirus*:

- *Real-time Protection* → **Turn off real-time protection** = **Disabled** (st kaitse on sees ja kasutaja ei saa seda välja lülitada)
- *MAPS* → **Join Microsoft MAPS** = **Enabled: Advanced MAPS** (pilvekaitse; laboris ilma internetita jääb mõjuta)
- **Configure detection for potentially unwanted applications** = **Enabled: Block**
- *Microsoft Defender Exploit Guard → Attack Surface Reduction* → **Configure Attack Surface Reduction rules** = **Enabled** → *Show...* ja lisa read (väärtus **2** = audit, **1** = blokeeri):

| Reegel | GUID | Väärtus laboris |
| --- | --- | --- |
| Block credential stealing from the Windows local security authority subsystem (lsass.exe) | `9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2` | 1 |
| Block abuse of exploited vulnerable signed drivers | `56a863a9-875e-4185-98a7-b882c64b5ce5` | 1 |
| Block persistence through WMI event subscription | `e6db77e5-3df2-4cf1-b95a-636979351e5b` | 2 |
| Block process creations originating from PSExec and WMI commands | `d1e49aac-8f56-4280-b9ba-993a6d77406c` | 2 |
| Block Webshell creation for Servers | `a8f5898e-1dc8-49a9-9878-85004b8a61e6` | 2 |

Miks: ASR-reeglid tõkestavad tüüpilisi ründevõtteid isegi siis, kui pahavara signatuuri veel pole. Microsoft soovitab enamiku reegleid esmalt **auditirežiimis** (2) proovida ja alles siis blokeerida (1), sest mõni haldustööriist (nt PsExec, SCCM) võib nende alla jääda. Kui LSA kaitse (seade 10) on sees, on LSASS-i reegel lisakaitse.

**PowerShellis** saab haldusmallidel põhinevad seaded (4, 5, 11, 13 jt) seada käsuga `Set-GPRegistryValue`, näiteks:

```powershell
$g = "C_Turva_Baas"
Set-GPRegistryValue -Name $g -Key "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit" -ValueName ProcessCreationIncludeCmdLine_Enabled -Type DWord -Value 1
Set-GPRegistryValue -Name $g -Key "HKLM\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -ValueName EnableScriptBlockLogging -Type DWord -Value 1
Set-GPRegistryValue -Name $g -Key "HKLM\Software\Policies\Microsoft\Windows NT\DNSClient" -ValueName EnableMulticast -Type DWord -Value 0
Set-GPRegistryValue -Name $g -Key "HKLM\Software\Policies\Microsoft\Windows NT\Terminal Services" -ValueName UserAuthentication -Type DWord -Value 1
Set-GPRegistryValue -Name $g -Key "HKLM\Software\Policies\Microsoft\Windows NT\Terminal Services" -ValueName MinEncryptionLevel -Type DWord -Value 3
```

Turvasätted (*Security Options*, *Account Policies*, *Advanced Audit Policy*) salvestatakse GPO-s eraldi failidesse ja neid on mõistlik teha GPMC-s.

**Kontroll:** GPMC-s `C_Turva_Baas` → vahekaart *Settings* (*show all*) näitab kõiki seadeid 3–16.

### Ülesanne 4. C_Turva_DC (seaded 17–18)

**17. LDAP allkirjastamine ja kanalisidumine**

Enne jõustamist **auditeeri**: kas mõni klient seob ennast DC-ga allkirjastamata? AD1-l:

```powershell
# LDAP liidese diagnostika tase 2 (logib allkirjata sidumised, sündmus 2889)
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics" -Name "16 LDAP Interface Events" -PropertyType DWord -Value 2 -Force
# Hiljem vaata: Get-WinEvent -LogName "Directory Service" | Where-Object Id -in 2887,2889 | Select-Object -First 10
```

Laboris (ainult Windowsi masinad) neid tavaliselt pole. Seejärel `C_Turva_DC` → *Edit* → Security Options:

- **Domain controller: LDAP server signing requirements** = **Require signing**
- **Domain controller: LDAP server channel binding token requirements** = **Always**
- (kõikidele masinatele, võid panna ka `C_Turva_Baas`-i) **Network security: LDAP client signing requirements** = **Negotiate signing** (vaikimisi) või **Require signing**

Miks: allkirjastamata LDAP-i saab vahelt muuta ja NTLM-releega ümber suunata (rünnak domeenikontrolleri vastu). Kanalisidumine seob LDAPS-i autentimise konkreetse TLS-ühendusega. Pärast jõustamist annab allkirjata lihtne sidumine (*simple bind*) pordil 389 vea *Strong authentication required*.

**18. Prindispuuler domeenikontrolleril väljas**

`C_Turva_DC` → *Windows Settings → Security Settings → System Services* → **Print Spooler** → märgi *Define this policy setting* → **Disabled**.

Miks: DC-l printimist vaja pole, kuid spuuler on olnud mitme raske haavatavuse (PrintNightmare) ja sunnitud autentimise (*printer bug*) allikas. Microsoft soovitab spuuleri DC-del välja lülitada. Printserveril seda seadet **ei** kasutata.

PowerShellis (registri kaudu, sama mõju):

```powershell
Set-GPRegistryValue -Name C_Turva_DC -Key "HKLM\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" -ValueName LDAPServerIntegrity -Type DWord -Value 2
Set-GPRegistryValue -Name C_Turva_DC -Key "HKLM\SYSTEM\CurrentControlSet\Services\NTDS\Parameters" -ValueName LdapEnforceChannelBinding -Type DWord -Value 2
```

### Ülesanne 5. C_Turva_Kliendid (seaded 19–20) ja C_Kohalikud_Adminid (lisaseade 21)

**19. Windows LAPS**

> Põhjalikum LAPS-i juhend (krüpteerimine, lugejate rühm, ajalugu, DSRM, audit) on peatükis [24. Windows LAPS](24-windows-laps.md).

Windows LAPS on Windows 11-sse ja Server 2022-sse sisse ehitatud (alates 2023. aasta aprilli uuendustest). Iga arvuti kohaliku administraatori parool on unikaalne, vahetub ise ja on salvestatud AD-sse, kust seda saavad lugeda ainult volitatud administraatorid.

1. AD1-l (konto peab olema rühmas *Schema Admins*) laienda skeemi ja anna arvutitele õigus oma parooli kirjutada:

   ```powershell
   Update-LapsADSchema
   Set-LapsADComputerSelfPermission -Identity "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
   ```

2. `C_Turva_Kliendid` → *Edit* → *Administrative Templates → System → LAPS*:
   - **Configure password backup directory** = **Enabled: Active Directory**
   - **Password Settings** = **Enabled**: *Password Complexity* **Large letters + small letters + numbers + specials**, *Password Length* **15**, *Password Age (Days)* **30**
   - **Do not allow password expiration time longer than required by policy** = **Enabled**

   Kui GPMC-s kausta *LAPS* pole, kopeeri `C:\Windows\PolicyDefinitions\LAPS.admx` (ja `en-US\LAPS.adml`) keskhoidlasse `\\perenimi.local\SYSVOL\perenimi.local\Policies\PolicyDefinitions` (kui keskhoidla on olemas).

3. Kliendis: `gpupdate /force`, siis `Invoke-LapsPolicyProcessing`.
4. AD1-l: `Get-LapsADPassword -Identity WIN11-01 -AsPlainText` – näed parooli ja selle aegumisaega.

Miks: kui kõigis arvutites on sama kohaliku administraatori parool, piisab ühe arvuti murdmisest, et pääseda kõigisse teistesse (räsiga, *pass-the-hash*). LAPS teeb iga parooli unikaalseks.

**20. Kohalike kontode võrgu- ja RDP-sisselogimise keeld**

`C_Turva_Kliendid` → *Windows Settings → Security Settings → Local Policies → User Rights Assignment*:

- **Deny access to this computer from the network** → *Add User or Group...* → `Local account and member of Administrators group` (kirjuta nimi täpselt nii või SID `*S-1-5-114`)
- **Deny log on through Remote Desktop Services** → `Local account` (`*S-1-5-113`)

Miks: kohaliku administraatori kontoga ei saa enam võrgu kaudu teise arvutisse ronida, isegi kui parool või räsi on teada – kohalikku kontot saab kasutada ainult arvuti taga. Domeenikontodega haldus jätkub tavapäraselt.

> **Edasijõudnutele (tasemete mudel):** samade õigustega saab keelata ka domeeniadministraatorite sisselogimise tööjaamadesse (*Deny log on locally*, *Deny log on through Remote Desktop Services*: `Domain Admins`), et nende mandaate ei jääks klientarvutitesse. Laboris tee seda ainult siis, kui sul on tööjaamade haldamiseks eraldi administraatorikonto, muidu lukustad end ise välja.

**21. Lisaseade: kohalike administraatorite rühma haldus (Group Policy Preferences)**

> See seade lisandub 20 põhiseadele. Teeme selle eraldi GPO-ga `C_Kohalikud_Adminid`, et seda saaks vajadusel eraldi välja lülitada ja erandeid teha.

**Probleem.** Aja jooksul satub tööjaamade kohalikku rühma **Administrators** kõiksugu liikmeid: kasutaja, kellele anti „ajutiselt“ õigused programmi paigaldamiseks, tarkvara paigaldaja lisatud rühm, unustatud kohalik konto. Iga selline liige tähendab, et:

- kõik, mida kasutaja käivitab (ka pahavara e-kirja manusest), saab administraatori õigustega välja lülitada viirusetõrje, paigaldada teenuseid ja draivereid ning muuta süsteemifaile;
- administraatori õigustega saab lugeda LSASS-i mälu (Mimikatz) ja varastada seal olevaid mandaate, ka masinasse sisse loginud helpdeski või domeeniadministraatori omi – nii algab külgliikumine üle võrgu;
- keegi ei tea täpselt, kellel kuskil õigused on.

**Lahendus.** Rühmapoliitika määrab **keskselt**, kes tohib olla iga arvuti kohalikus rühmas Administrators. Kõik muud liikmed eemaldatakse ja kui keegi lisab käsitsi uue, eemaldab GPO selle järgmisel värskendusel uuesti. See on vähimate õiguste põhimõte (*least privilege*): tavakasutaja töötab tavaõigustega ja administraatoriõigused on ainult selleks mõeldud rühmal.

![Skeem · kohalik rühm Administrators enne ja pärast GPO-d](joonised/23-skeem-kohalikud-adminid.png)

**Kuidas GPP *Update* töötab.** Group Policy Preferences (*GPP*) üksus **Local Group** toimingu **Update** ja märkeruutudega *Delete all member users* ning *Delete all member groups* teeb iga töötlemise ajal (käivitumisel ja umbes iga 90 minuti järel) kolm sammu:

1. eemaldab rühmast kõik kasutajakontod;
2. eemaldab rühmast kõik rühmad;
3. lisab tagasi need liikmed, mis on GPO-s loetletud.

Kõik toimub ühe töötlemise jooksul, nii et lubatud liikmed ei jää „vahepeal“ õigusteta. Sisseehitatud kohalikku kontot **Administrator** (RID 500) Windows sellest rühmast eemaldada ei lase. See jääb alati alles ja selle parooli haldab LAPS (seade 19), seega pole seda vaja liikmete loetellu lisada.

> **NB! Ära kasuta toiminguid *Replace* ega *Delete*.** *Replace* kustutab rühma ja loob selle uuesti, *Delete* kustutab rühma. Sisseehitatud rühma puhul on õige ainult **Update**.

> **Väga oluline: lingi GPO ainult OU-le `Labor → Arvutid`, mitte domeenile ega OU-le `Domain Controllers`.** Domeenikontrolleril pole kohalikke rühmi: seal on rühm Administrators **domeeni** sisseehitatud rühm (`BUILTIN\Administrators`), kuhu kuuluvad *Enterprise Admins*, *Domain Admins* jt. Kui GPO jõuaks DC-le, tühjendaks see domeeni administraatorite rühma.

***Variant A: GPP (soovitatud)***

1. **Rühm AD-s.** `dsa.msc` → `Labor → Ryhmad` → *New → Group* → `DL_Kohalikud_Adminid`, **Domain local**, **Security** → OK. *Members → Add...* → `GG_IT` (helpdesk ja tööjaamade haldurid; AGDLP põhimõte nagu mujal laboris).

   ```powershell
   New-ADGroup DL_Kohalikud_Adminid -GroupScope DomainLocal -GroupCategory Security -Path "OU=Ryhmad,OU=Labor,DC=perenimi,DC=local"
   Add-ADGroupMember DL_Kohalikud_Adminid -Members GG_IT
   ```

   Rühm võib asuda ükskõik millises OU-s: GPO-s viidatakse rühmale tema SID-iga, mitte asukohaga. Liikmed võivad olla kõigist OU-dest. Hea tava on lisada sinna mitte kasutaja igapäevane konto, vaid **eraldi administraatorikonto** (nt `adm.mari`), mida kasutatakse ainult UAC-akna parooliküsimisel.

2. **GPO.** `gpmc.msc` → paremklikk OU-l `Labor → Arvutid` → **Create a GPO in this domain, and Link it here...** → nimi `C_Kohalikud_Adminid` → OK → paremklikk → **Edit**.
3. *Computer Configuration → Preferences → Control Panel Settings → **Local Users and Groups*** → paremklikk paremal paanil → **New → Local Group**.
4. Vaheleht **General** (vt skeem):
   - **Action:** `Update` (1)
   - **Group name:** vali loendist **Administrators (built-in)** (2). Kasuta loendit, mitte nime trükkimist: siis seotakse rühm SID-iga `S-1-5-32-544` ja see töötab ka teise keelega Windowsis (nt eestikeelne nimi *Administraatorid*).
   - Märgi **Delete all member users** ja **Delete all member groups** (3). *Remove the current user* jäta tühjaks (see on kasutajapoliitikate jaoks).
   - **Members → Add...** (4) → nupp **...** → sisesta `Domain Admins` → *Check Names* → OK → *Action:* **Add to this group** → OK. Korda rühmaga `DL_Kohalikud_Adminid`.
   - **OK** (5). Vahelehte *Common* ei muuda.

   ![Skeem · GPP New Local Group Properties: Administrators, Update](joonised/23-skeem-gpp-local-group.png)

   > **NB! Ära unusta `Domain Admins`-i.** Kui jätad selle loetelust välja, eemaldab GPO domeeniadministraatorid kõigi tööjaamade kohalikust administraatorite rühmast. Arvutite haldamine muutub siis keeruliseks (aitab ainult `DL_Kohalikud_Adminid` liige või LAPS-i parool).

5. Sulge redaktor. GPMC-s vali `C_Kohalikud_Adminid` → vaheleht **Settings** → jaotis *Preferences → Local Users and Groups* näitab rühma `Administrators (built-in)` koos liikmetega.

***Variant B: Restricted Groups (vanem viis)***

*Computer Configuration → Policies → Windows Settings → Security Settings → **Restricted Groups*** → paremklikk → *Add Group...* → `Administrators` → OK → **Members of this group: Add...** → `PERENIMI\Domain Admins`, `PERENIMI\DL_Kohalikud_Adminid` → OK.

| | GPP *Local Group* (Update) | Restricted Groups |
| --- | --- | --- |
| Liikmete eemaldamine | valikuline (märkeruudud) | *Members of this group* asendab alati kogu liikmeskonna |
| Ainult lisamine, teisi puutumata | jah (märkeruudud tühjaks) | jah, kuid teise kaudu (*This group is a member of*) |
| Sihtimine ühe GPO sees | jah (*Item-level targeting*, nt ainult kindlad arvutid) | ei |
| Rakendumine | iga taustvärskendusega (~90 min) | turvaseadetena, vähemalt iga 16 h järel ja muutuse korral |

Piisab ühest variandist. **Ära kasuta mõlemat sama rühma jaoks**: siis eemaldavad nad teineteise liikmeid vaheldumisi ja tulemust on raske ennustada.

**Erandid: arvuti, millele GPO-d ei rakendata.** Mõnel arvutil (nt vana tarkvaraga laborimasin) peab kohalik administraator esialgu alles jääma. Erandit ei tee me arvutit teise OU-sse tõstes, vaid turvafiltriga:

1. Loo rühm `DL_Erand_Kohalik_Admin` (`Labor → Ryhmad`, Domain local, Security) ja lisa sinna **arvutikonto** (nt `WIN11-02`). *Add Members* aknas vajuta *Object Types...* → märgi **Computers**.
2. GPMC → `C_Kohalikud_Adminid` → vaheleht **Delegation** → **Advanced...** → **Add...** → `DL_Erand_Kohalik_Admin` (1).
3. Õigused: **Read = Allow** (2), **Apply group policy = Deny** (3) → OK → kinnita hoiatus.

   ![Skeem · GPO Delegation Advanced: erandirühmale Apply group policy Deny](joonised/23-skeem-gpo-erand.png)

4. Taaskäivita erandiarvuti. Arvuti saab oma rühmaliikmesuse sisselogimisel (arvuti käivitumisel), seega ilma taaskäivituseta muudatus ei mõju.
5. Kontrolli erandiarvutis: `gpresult /r /scope computer` → `C_Kohalikud_Adminid` on jaotises *The following GPOs were not applied because they were filtered out* → *Denied (Security)*.

Erand ei taasta varem eemaldatud liikmeid. See ainult lõpetab edasise eemaldamise. Rühmapõhine erand on hea, sest `Get-ADGroupMember DL_Erand_Kohalik_Admin` näitab kohe kõiki erandeid.

**Kontroll ja test.**

1. Enne GPO rakendumist WIN11-01-s (administraatorina) vaata lähteolukorda ja lisa testiks üleliigne liige:

   ```powershell
   Get-LocalGroupMember -SID S-1-5-32-544 | Format-Table Name, ObjectClass, PrincipalSource
   net localgroup Administrators PERENIMI\opilane1 /add
   ```

2. `gpupdate /force` (või taaskäivitus) ja uuesti `Get-LocalGroupMember -SID S-1-5-32-544`: alles on ainult `WIN11-01\Administrator`, `PERENIMI\Domain Admins` ja `PERENIMI\DL_Kohalikud_Adminid`. `opilane1` on kadunud.
3. `gpresult /h C:\gp.html` → jaotis *Computer Details → Preferences → Local Users and Groups* näitab üksust ja tulemust *Success*. Vigade korral vaata *Event Viewer → Windows Logs → Application*, allikas **Group Policy Local Users and Groups**.
4. Kõigi arvutite aruanne AD1-lt:

   ```powershell
   Invoke-Command -ComputerName WIN11-01, WIN11-02 {
     Get-LocalGroupMember -SID S-1-5-32-544
   } | Sort-Object PSComputerName | Format-Table PSComputerName, Name, ObjectClass
   ```

   Kui `Get-LocalGroupMember` annab vea *Failed to compare two elements in the array* (rühmas on kustutatud konto „orb-SID“), kasuta `net localgroup Administrators`.
5. Logi WIN11-01-sse tavakasutajana (`opilane1`) ja proovi käivitada midagi administraatorina (nt *Computer Management*). UAC küsib nüüd administraatori kasutajanime ja parooli. Sisesta `GG_IT` liikme konto: töötab.

**Miks see on tähtis koos seadetega 19 ja 20.** Seade 19 (LAPS) teeb sisseehitatud administraatori parooli igas arvutis unikaalseks. Seade 20 keelab kohalikel kontodel võrgu kaudu sisse logida. Seade 21 tagab, et administraatoriõigused on ainult kahel teadaoleval domeenirühmal. Koos jätavad need ründajale väga vähe võimalusi ühest tööjaamast teise liikuda.

> **Kui kasutajal on tõesti vaja paigaldada programme:** ära lisa tema kontot administraatoriks. Paigalda tarkvara keskselt (GPO tarkvara paigaldus, peatükk 12, või WDS/haldusvahend), lase helpdeskil UAC-aknasse oma `adm.`-konto parool sisestada või kasuta õiguste tõstmise tööriista (nt *Intune Endpoint Privilege Management*, *Make Me Admin*).

### Ülesanne 6. Rakendamine

1. AD1-l ja AD2-l: `gpupdate /force`. WIN11-01 ja WIN11-02: `gpupdate /force`, seejärel **taaskäivita kõik masinad** (LSA kaitse, SMB ja teenuste seaded jõustuvad käivitumisel).
2. Igas masinas: `gpresult /r /scope computer` – *Applied Group Policy Objects* all peavad olema õiged GPO-d (DC-l `C_Turva_Baas`, `C_Turva_DC`, `Default Domain Policy`; kliendil `C_Turva_Baas`, `C_Turva_Kliendid`, `C_Kohalikud_Adminid`, `Default Domain Policy`).
3. Täielik aruanne: `gpresult /h C:\gp.html` → ava brauseris ja kontrolli, et ühtki seadet poleks *Denied* või vigaga.

### Ülesanne 7. Kontrollskript

Salvesta AD1-l `C:\Install\Kontrolli-Turvabaas.ps1` ja käivita administraatorina igas masinas (või kaugelt: `Invoke-Command -ComputerName AD2, WIN11-01 -FilePath C:\Install\Kontrolli-Turvabaas.ps1`).

```powershell
# Kontrolli-Turvabaas.ps1 – kontrollib labori 23 seadeid kohalikus masinas
$tulemus = @()
function Kontroll($nr, $nimi, $ok, $tegelik) {
  $script:tulemus += [pscustomobject]@{ Nr = $nr; Seade = $nimi; Olek = $(if ($ok) { 'OK' } else { 'VIGA' }); Tegelik = $tegelik }
}
function Reg($tee, $nimi) { (Get-ItemProperty -Path $tee -Name $nimi -ErrorAction SilentlyContinue).$nimi }

$onDC = (Get-CimInstance Win32_ComputerSystem).DomainRole -ge 4

# 1-2 Paroolid ja lukustus (efektiivne domeenipoliitika)
$na = net accounts
$min = [int](($na | Select-String 'Minimum password length') -replace '\D', '')
$lock = ($na | Select-String 'Lockout threshold') -replace '.*:\s*', ''
Kontroll 1 'Parooli min pikkus >= 14' ($min -ge 14) $min
Kontroll 2 'Lukustuslävi 10' ($lock.Trim() -eq '10') $lock.Trim()

# 3 Audit
$ap = auditpol /get /subcategory:"Credential Validation,Process Creation,Logon" /r | ConvertFrom-Csv
Kontroll 3 'Audit: Process Creation' (($ap | Where-Object Subcategory -eq 'Process Creation').'Inclusion Setting' -match 'Success') (($ap | Where-Object Subcategory -eq 'Process Creation').'Inclusion Setting')
$sec = (Get-WinEvent -ListLog Security).MaximumSizeInBytes / 1KB
Kontroll 3 'Turvalogi >= 196608 KB' ($sec -ge 196608) $sec

# 4-5 Käsurida ja PowerShell
$v = Reg 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit' 'ProcessCreationIncludeCmdLine_Enabled'
Kontroll 4 '4688 käsurida' ($v -eq 1) $v
$v = Reg 'HKLM:\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' 'EnableScriptBlockLogging'
Kontroll 5 'PowerShell Script Block Logging' ($v -eq 1) $v

# 6-7 SMB
$s = Get-SmbServerConfiguration; $c = Get-SmbClientConfiguration
Kontroll 6 'SMB server nõuab allkirja' $s.RequireSecuritySignature $s.RequireSecuritySignature
Kontroll 6 'SMB klient nõuab allkirja' $c.RequireSecuritySignature $c.RequireSecuritySignature
Kontroll 7 'SMBv1 väljas' (-not $s.EnableSMB1Protocol) $s.EnableSMB1Protocol

# 8-9 NTLM ja anonüümne
$lsa = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'
$v = Reg $lsa 'LmCompatibilityLevel'; Kontroll 8 'LmCompatibilityLevel = 5' ($v -eq 5) $v
$v = Reg $lsa 'NoLMHash';             Kontroll 8 'NoLMHash = 1' ($v -eq 1) $v
$v = Reg $lsa 'RestrictAnonymousSAM'; Kontroll 9 'RestrictAnonymousSAM = 1' ($v -eq 1) $v
$v = Reg $lsa 'RestrictAnonymous';    Kontroll 9 'RestrictAnonymous = 1' ($v -eq 1) $v

# 10 LSA kaitse ja WDigest
$ppl = Get-WinEvent -FilterHashtable @{ LogName = 'System'; ProviderName = 'Microsoft-Windows-Wininit'; Id = 12 } -MaxEvents 1 -ErrorAction SilentlyContinue
Kontroll 10 'LSASS kaitstud protsessina (sündmus 12)' ([bool]$ppl) $(if ($ppl) { $ppl.TimeCreated } else { 'puudub' })
$v = Reg 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest' 'UseLogonCredential'
Kontroll 10 'WDigest UseLogonCredential = 0' ($v -eq 0) $v

# 11 LLMNR ja mDNS
$v = Reg 'HKLM:\Software\Policies\Microsoft\Windows NT\DNSClient' 'EnableMulticast'
Kontroll 11 'LLMNR väljas' ($v -eq 0) $v
$v = Reg 'HKLM:\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters' 'EnableMDNS'
Kontroll 11 'mDNS väljas' ($v -eq 0) $v

# 12 Tulemüür
foreach ($p in Get-NetFirewallProfile) {
  Kontroll 12 "Tulemüür $($p.Name)" ($p.Enabled -and $p.DefaultInboundAction -eq 'Block') "$($p.Enabled) / $($p.DefaultInboundAction)"
}

# 13 RDP
$ts = 'HKLM:\Software\Policies\Microsoft\Windows NT\Terminal Services'
$v = Reg $ts 'UserAuthentication'; Kontroll 13 'RDP NLA' ($v -eq 1) $v
$v = Reg $ts 'MinEncryptionLevel'; Kontroll 13 'RDP krüpteering High (3)' ($v -eq 3) $v

# 14-15 UAC ja sisselogimine
$sys = 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'
$v = Reg $sys 'FilterAdministratorToken';  Kontroll 14 'UAC sisseehitatud adminile' ($v -eq 1) $v
$v = Reg $sys 'ConsentPromptBehaviorUser'; Kontroll 14 'UAC tavakasutaja: keeldu' ($v -eq 0) $v
$v = Reg $sys 'InactivityTimeoutSecs';     Kontroll 15 'Lukk <= 900 s' ($v -gt 0 -and $v -le 900) $v
$v = Reg $sys 'DontDisplayLastUserName';   Kontroll 15 'Viimast kasutajat ei näidata' ($v -eq 1) $v

# 16 Defender ja ASR
$mp = Get-MpPreference
Kontroll 16 'Reaalajakaitse sees' (-not $mp.DisableRealtimeMonitoring) (-not $mp.DisableRealtimeMonitoring)
Kontroll 16 'ASR LSASS-reegel' ($mp.AttackSurfaceReductionRules_Ids -contains '9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2') ($mp.AttackSurfaceReductionRules_Ids.Count)

if ($onDC) {
  # 17-18 ainult DC
  $ntds = 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters'
  $v = Reg $ntds 'LDAPServerIntegrity';       Kontroll 17 'LDAP allkiri nõutud (2)' ($v -eq 2) $v
  $v = Reg $ntds 'LdapEnforceChannelBinding'; Kontroll 17 'LDAP kanalisidumine Always (2)' ($v -eq 2) $v
  $sp = Get-Service Spooler
  Kontroll 18 'Prindispuuler väljas' ($sp.StartType -eq 'Disabled') "$($sp.StartType) / $($sp.Status)"
} else {
  # 19-20 ainult kliendid
  $v = Reg 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\LAPS' 'BackupDirectory'
  Kontroll 19 'LAPS varundus AD-sse (2)' ($v -eq 2) $v
  $null = secedit /export /cfg "$env:TEMP\ura.inf" /areas USER_RIGHTS
  $ura = Get-Content "$env:TEMP\ura.inf"
  Kontroll 20 'Võrgust keelatud: S-1-5-114' (($ura | Select-String 'SeDenyNetworkLogonRight') -match 'S-1-5-114') (($ura | Select-String 'SeDenyNetworkLogonRight') -replace '.*=\s*', '')
  Kontroll 20 'RDP keelatud: S-1-5-113' (($ura | Select-String 'SeDenyRemoteInteractiveLogonRight') -match 'S-1-5-113') (($ura | Select-String 'SeDenyRemoteInteractiveLogonRight') -replace '.*=\s*', '')
  Remove-Item "$env:TEMP\ura.inf" -ErrorAction SilentlyContinue
  # 21 kohalik Administrators: ainult lubatud liikmed
  $liikmed = try { (Get-LocalGroupMember -SID S-1-5-32-544 -ErrorAction Stop).Name } catch { net localgroup Administrators | Select-Object -Skip 6 | Where-Object { $_ -and $_ -notmatch 'command completed' } }
  $muud = $liikmed | Where-Object { $_ -notmatch '(^|\\)Administrator$|\\Domain Admins$|\\DL_Kohalikud_Adminid$' }
  Kontroll 21 'Administrators: ainult lubatud liikmed' (-not $muud) $(if ($muud) { 'üleliigsed: ' + ($muud -join ', ') } else { $liikmed -join ', ' })
}

$tulemus | Format-Table -AutoSize
"{0}: {1} OK, {2} VIGA" -f $env:COMPUTERNAME, ($tulemus | Where-Object Olek -eq 'OK').Count, ($tulemus | Where-Object Olek -eq 'VIGA').Count
```

Skript kontrollib registrit, teenuseid ja logisid – mitte GPO-d ennast. Kui mõni rida on **VIGA**, vaata `gpresult /h` aruannet: kas GPO on lingitud, kas arvuti on õiges OU-s, kas masin on taaskäivitatud.

### Ülesanne 8. Praktilised testid

Iga testi kohta tee kuvatõmmis ja kirjuta üks lause: mida nägid ja mida see tõestab.

1. **Lukustus (2):** WIN11-02-s logi 10 korda vale parooliga sisse testkasutajana. Konto lukustub. AD1-l: *Event Viewer → Security*, sündmus **4740** (konto lukustati) ja **4625** (eba­õnnestunud sisselogimine). Ava lukk: ADUC → kasutaja → *Account* → *Unlock account*.
2. **Käsurida (4):** WIN11-01-s käivita `whoami /priv`. Turvalogis sündmus **4688** näitab väljal *Process Command Line* täpset käsku.
3. **PowerShell (5):** käivita `$t = 'tere'; Write-Output $t`. Logis *Applications and Services Logs → Microsoft → Windows → PowerShell → Operational* sündmus **4104** sisaldab skripti teksti.
4. **SMB allkiri (6):** WIN11-01-s ava `\\AD1\SYSVOL`, seejärel PowerShellis `Get-SmbConnection | Select-Object ServerName, ShareName, Signed` – *Signed* = **True**.
5. **LLMNR (11):** WIN11-01-s `Resolve-DnsName olematu-nimi -LlmnrOnly` – päringut ei tehta (viga). Võrdle: enne GPO-d (hetktõmmise olekus) sama käsk saatis LLMNR-päringu võrku.
6. **LDAP (17):** AD2-l (või WIN11-01-s RSAT-iga) käivita `ldp.exe` → *Connection → Connect*: `ad1.perenimi.local`, port **389**, SSL ilma → *Connection → Bind* → *Simple bind* domeenikontoga → tulemus peab olema viga **0x8 (Strong Authentication Required)**. *Bind with credentials* (Negotiate, allkirjaga) töötab.
7. **Spuuler (18):** `Get-Service -ComputerName AD1, AD2 -Name Spooler` – *Stopped*, *StartType* *Disabled*.
8. **LAPS (19):** AD1-l `Get-LapsADPassword -Identity WIN11-01 -AsPlainText`. Kliendis `Reset-LapsPassword` ja kontrolli, et AD-s oleks uus parool.
9. **Kohalik konto võrgus (20):** WIN11-01-s lülita testiks sisse kohalik administraator: `net user Administrator /active:yes`. WIN11-02-st proovi `net use \\WIN11-01\C$ /user:WIN11-01\Administrator <LAPS-parool>` – tulemus: **The user has not been granted the requested logon type at this computer** (keelatud). Domeeniadministraatoriga sama käsk töötab. Lõpuks: `net user Administrator /active:no`.
10. **LSA kaitse (10):** kliendis *Windows Security → Device security → Core isolation details* – *Local Security Authority protection* on sees; *System* logis sündmus **12** (Wininit): *LSASS.exe was started as a protected process*.
11. **Kohalikud administraatorid (21):** WIN11-01-s `net localgroup Administrators PERENIMI\opilane1 /add`, siis `gpupdate /force` ja `Get-LocalGroupMember -SID S-1-5-32-544` – `opilane1` on eemaldatud, alles on Administrator, Domain Admins ja DL_Kohalikud_Adminid.

### Ülesanne 9. Tagasivõtmine (valikuline)

- Kõige kiirem tagasitee laboris on Proxmoxi hetktõmmis.
- GPO lingi eemaldamine **ei pruugi** seadet tagasi pöörata: osa turvasätteid ja registriväärtusi jäävad masinasse alles (*tattooing*). Tagasipööramiseks sea GPO-s vastupidine väärtus või taasta varukoopia: `Restore-GPO -All -Path C:\GPO-varukoopia`.
- UEFI lukuga LSA kaitset (seade 10) GPO-ga välja ei lülita – vt hoiatus seade 10 juures.

### Esitamine ja hindamine

Esita üks dokument (PDF), milles on:

1. GPMC kuvatõmmised: GPO-d ja nende lingid (ülesanne 1) ning `C_Turva_Baas` vahekaart *Settings*.
2. Kontrollskripti väljund **enne** ja **pärast** – AD1 ja WIN11-01 (ülesanne 7). Pärast peab olema 0 VIGA.
3. Ülesande 8 testide kuvatõmmised koos ühelauseliste selgitustega (vähemalt 8 testi 11-st).
4. Vastused kontrollküsimustele.

| Kriteerium | Punktid |
| --- | --- |
| GPO-d loodud ja õigesti lingitud (Default Domain Policy, Baas, DC, Kliendid) | 20 |
| Seaded 1–20 (+ lisaseade 21) tehtud, kontrollskript 0 VIGA | 40 |
| Praktilised testid tõendatud | 25 |
| Kontrollküsimuste vastused | 15 |

### Kontrollküsimused

1. Miks kehtib domeenikontode paroolipoliitika ainult domeeni tasemel lingitud GPO-st? Kuidas anda administraatoritele rangem poliitika?
2. Mille vastu kaitsevad koos seaded 6 (SMB allkiri), 8 (NTLMv2) ja 17 (LDAP allkiri)? Selgita NTLM-relee ründe põhimõtet.
3. Kuidas aitavad seaded 11 (LLMNR) ja 10 (LSA kaitse) ründaja vastu, kes on juba võrku pääsenud?
4. Miks on LAPS (19) ja kohalike kontode keeld (20) koos tugevamad kui kumbki eraldi?
5. Miks tuleks ASR-reegleid ja LDAP-i allkirjastamist enne jõustamist auditeerida? Kust leiad auditi tulemused?
6. Miks ei piisa GPO lingi kustutamisest, et seade masinast kaoks?
7. Miks ei tohi GPO-d `C_Kohalikud_Adminid` linkida domeenile ega OU-le *Domain Controllers*? Mis juhtuks?
8. Mis vahe on GPP toimingutel *Update* ja *Replace* ning GPP-l ja *Restricted Groups*-il? Kuidas teha üksikule arvutile erand?
9. Millised kolm seadet valiksid esimesena väikeses ettevõttes, kus on ainult üks server ja 20 tööjaama? Põhjenda.

### Allikad

- Microsoft: Security baselines (Security Compliance Toolkit) – Windows Server 2022 ja Windows 11 soovitatud GPO-väärtused.
- Microsoft: KB4520412 – LDAP channel binding and LDAP signing requirements for Windows.
- Microsoft Learn: Attack surface reduction rules reference (ASR-reeglite GUID-id ja auditirežiim).
- Microsoft Learn: Configure added LSA protection.
- Microsoft Learn: Windows LAPS overview ja *Get started with Windows LAPS and Windows Server Active Directory*.
- CIS Microsoft Windows Server 2022 Benchmark.
- Microsoft Learn: *Configure a Local Group Item* (Group Policy Preferences) ja *Restricted Groups*.
- Active Directory Pro: [How to Remove Local Admin Rights using Group Policy](https://activedirectorypro.com/remove-local-admin-rights-using-group-policy/).

---

[← Osa II allikad](22-osa-2-allikad.md) · [Sisukord](../README.md) · [24. Windows LAPS →](24-windows-laps.md)
