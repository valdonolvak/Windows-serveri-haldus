## 5. Active Directory Domain Services ja DNS

Active Directory on Windowsi võrgu „telefoniraamat ja turvamees“ korraga: see teab, kes on kasutajad ja arvutid, kontrollib nende identiteeti ning ütleb, mida neil lubatud on. DNS on AD vereringe – ilma korrektselt töötava DNS-ita ei leia kliendid domeenikontrollerit ning sisselogimine, GPO-d ja replikatsioon lakkavad töötamast. **Enamik AD probleeme on tegelikult DNS-i probleemid.**

### 5.1 Loogiline ja füüsiline struktuur

AD-l on kaks vaadet, mis on teineteisest sõltumatud:

- **Loogiline struktuur** (mets → domeen → OU → objektid) peegeldab organisatsiooni ja haldust: kes keda haldab, millised poliitikad kehtivad.
- **Füüsiline struktuur** (saidid → alamvõrgud → domeenikontrollerid) peegeldab võrku: kus serverid asuvad ja kuidas replikatsioon liigub.

Laboris on üks mets, üks domeen ja üks sait. Kavandatav OU-struktuur on näidatud allolevas skeemis.

![perenimi.local loogiline struktuur · mets, domeen, konteinerid ja OU-d](joonised/05-ad-struktuur.png)

*Joonis: perenimi.local loogiline struktuur · mets, domeen, konteinerid ja OU-d*

Vaikekonteinerid `Users` ja `Computers` on olemas igas domeenis, kuid neile GPO-sid linkida ei saa; seetõttu luuakse oma OU-d otse domeeni juure alla, samale tasemele kui `Users`, `Computers` ja `Domain Controllers`. Põhilised on `Arvutid` (siia lingitakse C_ GPO-d) ja `Kasutajad` (siia lingitakse U_ GPO-d); `Kasutajad` all on alam-OU-d `Opilased` ja `Opetajad`, mis pärivad U_ GPO-d. Lisaks luuakse samale tasemele `Serverid`, `Ryhmad` ja `Adminid`.

### 5.2 Kuidas klient domeenikontrolleri leiab

1. Klient teab oma domeeni nime (`perenimi.local`) ja DNS-serveri aadressi (DHCP valik 006).
2. Klient küsib DNS-ilt SRV-kirjet `_ldap._tcp.dc._msdcs.perenimi.local`.
3. DNS vastab DC-de nimede ja portidega (`ad1.perenimi.local:389`, `AD2.perenimi.local:389`).
4. Klient küsib nende A-kirjed, saab IP-aadressid ja võtab ühendust (LDAP 389, Kerberos 88).
5. DC vastab ja kinnitab, millises saidis klient asub; klient eelistab edaspidi oma saidi DC-d.

Seetõttu kehtib kõige olulisem AD reegel: **domeeni liikmete (kõik kliendid ja serverid) DNS-serveriks tohib olla ainult domeeni DNS-server.** Kui Windows 11 kliendi DNS on 8.8.8.8, ei leia ta domeeni üles. Interneti nimed lahendab domeeni DNS edastaja (*forwarder*) kaudu.

> **Interaktiivne harjutus:** [Autentimise ja autoriseerimise simulaator](https://valdonolvak.github.io/Windows-serveri-haldus/interaktiivne/autentimise-simulaator.html) – domeeniga liitmine, arvuti käivitamine, kasutaja sisselogimine (Kerberos, PAC, token, GPO-d) ja ligipääs failiserverile samm-sammult; lülita sisse rikkeid ja vaata, kus ahel katkeb.

### 5.3 Domeenikontrolleri paigaldus

DC loomine on kaheastmeline: esmalt paigaldatakse roll (binaarfailid), seejärel **ülendatakse** (*promote*) server domeenikontrolleriks. Ülendamisel tuleb valida üks kolmest:

| Valik | Millal | PowerShelli käsk |
| --- | --- | --- |
| Add a new forest | Esimene DC uues organisatsioonis | `Install-ADDSForest` |
| Add a domain controller to an existing domain | Lisa-DC olemasolevasse domeeni (tõrkekindlus, koormus) | `Install-ADDSDomainController` |
| Add a new domain to an existing forest | Uus laps- või puudomeen | `Install-ADDSDomain` |

Ülendamisel tekivad: AD andmebaas `C:\Windows\NTDS\ntds.dit`, logifailid, `SYSVOL` kaust, DNS-tsoonid (kui DNS valiti) ja vaikimisi konteinerid (`Users`, `Computers`, `Builtin`, `Domain Controllers`). Server taaskäivitub ja kohalik administraator muutub domeeni administraatoriks (`PERENIMI\Administrator`).

> **NB!** Allpool on sama töö kahel viisil: **A) GUI** ja **B) PowerShell**. Piisab ühest – kui teed GUI juhendi järgi, pole PowerShelli osa vaja (ja vastupidi). AD2-l graafilist liidest pole, seega AD2 GUI-sammud tehakse AD1 Server Managerist (AD2 lisatakse sinna: *Manage → Add Servers*).

#### Variant A: GUI (samm-sammult)

**AD1: uus mets**

1. *Server Manager* → *Manage → Add Roles and Features* → *Next* → **Role-based or feature-based installation** → server **AD1**.
2. *Server Roles*: märgi **Active Directory Domain Services** → *Add Features* ja **DNS Server** → *Add Features* → *Next* kuni lõpuni → *Install*.
3. Kui paigaldus on lõppenud, klõpsa ülal kollasel lipul → **Promote this server to a domain controller**.
4. *Deployment Configuration*: **Add a new forest**, *Root domain name* `perenimi.local`.
5. *Domain Controller Options*: *Forest/Domain functional level* **Windows Server 2016**, märgitud **DNS server** ja **Global Catalog (GC)**, sisesta **DSRM-parool** (hoia alles!).
6. *DNS Options*: hoiatus delegeerimise kohta on laboris normaalne → *Next*.
7. *Additional Options*: NetBIOS-nimi `PERENIMI`.
8. *Paths*: vaikimisi (`C:\Windows\NTDS`, `C:\Windows\SYSVOL`).
9. *Review Options* (nupp *View script* näitab sama PowerShelli skripti) → *Prerequisites Check* → *Install*. Server taaskäivitub ise; logi sisse kontoga `PERENIMI\Administrator`.

![Skeem · Add Roles and Features: Server Roles](joonised/05-skeem-server-roles.png)

*Skeem · Add Roles and Features: Server Roles*

![Skeem · Server Manager: teavituste lipp → Promote](joonised/05-skeem-promote-lipp.png)

*Skeem · Server Manager: teavituste lipp → Promote*

![Skeem · AD DS Configuration Wizard: Add a new forest](joonised/05-skeem-new-forest.png)

*Skeem · AD DS Configuration Wizard: Add a new forest*

**AD2: teine DC samasse domeeni (AD1-st)**

1. *Add Roles and Features* → *Select destination server*: **AD2** → *Server Roles*: **Active Directory Domain Services** → *Install*.
2. Kollane lipp → *Promote this server to a domain controller* (AD2 rida).
3. **Add a domain controller to an existing domain** → *Domain* `perenimi.local` → *Change...* → `PERENIMI\Administrator` ja parool.
4. *Domain Controller Options*: märgitud **DNS server** ja **Global Catalog**, sait *Default-First-Site-Name*, DSRM-parool.
5. *Additional Options*: *Replicate from* **Any domain controller** (või AD1) → *Paths* vaikimisi → *Prerequisites Check* → *Install*.

#### Variant B: PowerShell

```powershell
# AD1: uus mets
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "perenimi.local" -DomainNetbiosName "PERENIMI" `
  -ForestMode WinThreshold -DomainMode WinThreshold `
  -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM parool")

# AD2: teine DC samasse domeeni (AD2 peab olema domeeni liidetud või saama domeeni admin tunnused)
Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools
Install-ADDSDomainController -DomainName "perenimi.local" -InstallDns:$true `
  -Credential (Get-Credential "PERENIMI\Administrator") `
```

`WinThreshold` tähendab Windows Server 2016 funktsionaaltaset – see on Server 2022 kõrgeim tase.

### 5.4 DNS-i seadistus kahe DC-ga

Kahe DC korral peab iga DC kasutama DNS-ina esmalt **partnerit**, teisena iseennast loopback-aadressiga. Nii ei jää DC käivitumisel üksi „ootama“ ja replikatsioon käivitub kiiremini.

| Server | Eelistatud DNS | Alternatiivne DNS |
| --- | --- | --- |
| AD1 | 192.168.10.11 (AD2) | 127.0.0.1 |
| AD2 | 192.168.10.10 (AD1) | 127.0.0.1 |
| Kliendid (DHCP valik 006) | 192.168.10.10 | 192.168.10.11 |

Lisaks tuleb DNS-is teha:

1. **Pöördtsoon** (*reverse lookup zone*) `192.168.10.0/24` jaoks, et IP→nimi päringud (nt `nslookup` väljund ja logid) töötaksid.
2. **Edastajad** (*forwarders*) internetinimede jaoks, kui laboril on internetiühendus.
3. **Vananenud kirjete puhastus** (*scavenging*) – kustutab automaatselt dünaamilised kirjed, mida pole ammu uuendatud.

> **NB!** Allpool on sama töö kahel viisil: **A) GUI** ja **B) PowerShell**. Piisab ühest – kui teed GUI juhendi järgi, pole PowerShelli osa vaja (ja vastupidi).

#### Variant A: GUI (samm-sammult)

1. AD1: *Server Manager → Tools → DNS* (`dnsmgmt.msc`).
2. **Pöördtsoon:** *Reverse Lookup Zones* → paremklikk **New Zone** → *Primary zone*, märgitud *Store the zone in Active Directory* → **To all DNS servers running on domain controllers in this domain** → *IPv4 Reverse Lookup Zone* → *Network ID* `192.168.10` → **Allow only secure dynamic updates** → *Finish*.
3. **Edastajad:** paremklikk serveril *AD1* → *Properties* → vahekaart **Forwarders** → *Edit...* → `1.1.1.1` ja `9.9.9.9` → OK → OK.
4. **A-kirje koos PTR-iga:** *Forward Lookup Zones → perenimi.local* → paremklikk **New Host (A or AAAA)** → *Name* `printer1`, *IP address* `192.168.10.50`, märgi **Create associated pointer (PTR) record** → *Add Host*.
5. **CNAME:** paremklikk *perenimi.local* → **New Alias (CNAME)** → *Alias name* `failid`, *FQDN for target host* `AD2.perenimi.local` → OK.
6. **DC-de DNS-kliendi seaded** tabeli järgi: adapteri *Properties → IPv4 → Properties* → *Preferred* ja *Alternate DNS server* (AD2 puhul `sconfig` → `8` → *Set DNS servers*).

#### Variant B: PowerShell

```powershell
# Pöördtsoon, replikeeritakse kogu domeeni DNS-serveritesse
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Domain -DynamicUpdate Secure

# Edastaja
Set-DnsServerForwarder -IPAddress 1.1.1.1, 9.9.9.9

# Staatiline A-kirje ja PTR koos
Add-DnsServerResourceRecordA -ZoneName "perenimi.local" -Name "printer1" -IPv4Address 192.168.10.50 -CreatePtr

# CNAME (varjunimi)
Add-DnsServerResourceRecordCName -ZoneName "perenimi.local" -Name "failid" -HostNameAlias "AD2.perenimi.local"
```

### 5.5 Kasutajad, rühmad, arvutid ja OU-d

**Nimekonventsioon** on administraatori parim sõber. Lepi see kokku enne objektide loomist ja dokumenteeri. Näide:

| Objekt | Konventsioon | Näide |
| --- | --- | --- |
| Kasutaja | `eesnimi.perenimi` | `mari.maasikas` |
| Administraatori konto | `adm-eesnimi.perenimi` (eraldi igapäevasest kontost) | `adm-mari.maasikas` |
| Globaalrühm (inimesed) | `GG_<osakond>` | `GG_Raamatupidamine` |
| Domeenilokaalne rühm (õigused) | `DL_<ressurss>_<õigus>` | `DL_Raamatupidamine_RW` |
| GPO | `<C/U>_<eesmärk>` | `U_Draivid`, `C_Tulemüür` |
| Arvuti | `<tüüp>-<nr>` | `WIN11-01` |

> **NB!** Allpool on sama töö kahel viisil: **A) GUI** ja **B) PowerShell**. Piisab ühest – kui teed GUI juhendi järgi, pole PowerShelli osa vaja (ja vastupidi).

#### Variant A: GUI (samm-sammult)

1. AD1: *Server Manager → Tools → Active Directory Users and Computers* (`dsa.msc`).
2. **OU-d:** paremklikk `perenimi.local` → *New → Organizational Unit* → `Kasutajad` (jäta märgituks *Protect container from accidental deletion*). Korda sama domeeni `perenimi.local` all veel neli korda: `Arvutid`, `Serverid`, `Ryhmad`, `Adminid`. Seejärel paremklikk `Kasutajad` → *New → Organizational Unit* → `Opilased` ja sama moodi `Opetajad`.
3. **Kasutaja:** paremklikk `Kasutajad` → *New → User* → *First name* `Mari`, *Last name* `Maasikas`, *User logon name* `mari.maasikas` @`perenimi.local` → *Next* → algparool kaks korda, märgi **User must change password at next logon** → *Next* → *Finish*.
4. **Rühm:** paremklikk `Ryhmad` → *New → Group* → `GG_Raamatupidamine`, *Group scope* **Global**, *Group type* **Security** → OK.
5. **Liikmesus:** topeltklikk rühmal → vahekaart *Members* → *Add...* → `mari.maasikas` → *Check Names* → OK → OK.
6. **Uute arvutite vaikimisi asukoht:** sellele GUI-s lihtsat valikut pole. Erandina käivita administraatori käsureal üks käsk: `redircmp "OU=Arvutid,DC=perenimi,DC=local"`. Teine võimalus on liigutada uued arvutid käsitsi: paremklikk arvutil konteineris *Computers* → *Move...* → `Arvutid`.

![Skeem · ADUC: New Object – User](joonised/05-skeem-uus-kasutaja.png)

*Skeem · ADUC: New Object – User*

#### Variant B: PowerShell

```powershell
# OU-struktuur
"Kasutajad","Arvutid","Serverid","Ryhmad","Adminid" | ForEach-Object {
  New-ADOrganizationalUnit -Name $_ -Path "DC=perenimi,DC=local"
}
"Opilased","Opetajad" | ForEach-Object {
  New-ADOrganizationalUnit -Name $_ -Path "OU=Kasutajad,DC=perenimi,DC=local"
}

# Kasutaja
New-ADUser -Name "Mari Maasikas" -GivenName Mari -Surname Maasikas `
  -SamAccountName mari.maasikas -UserPrincipalName mari.maasikas@perenimi.local `
  -Path "OU=Kasutajad,DC=perenimi,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Algparool") `
  -ChangePasswordAtLogon $true -Enabled $true

# Rühm ja liikmesus
New-ADGroup -Name GG_Raamatupidamine -GroupScope Global -GroupCategory Security -Path "OU=Ryhmad,DC=perenimi,DC=local"
Add-ADGroupMember GG_Raamatupidamine -Members mari.maasikas

# Uued arvutid otse õigesse OU-sse (mitte konteinerisse Computers)
redircmp "OU=Arvutid,DC=perenimi,DC=local"
```

### 5.6 Kliendi liitmine domeeni

Eeldused: kliendi DNS osutab DC-le, kliendil on Windows 11 **Pro, Education või Enterprise** (Home ei saa domeeniga liituda) ja kell on õige.

- GUI: *Settings → System → About → Domain or workgroup* (või `sysdm.cpl`) → *Change* → *Domain*: `perenimi.local` → domeeni konto tunnused → taaskäivitus.
- PowerShell: `Add-Computer -DomainName perenimi.local -Credential PERENIMI\Administrator -Restart`

Domeeni liitmisel luuakse AD-sse arvutiobjekt ning arvuti ja domeeni vahel tekib turvakanal (*secure channel*) arvutikonto parooliga, mis vahetub automaatselt iga 30 päeva tagant. Turvakanali kontroll: `Test-ComputerSecureChannel -Verbose`.

### 5.7 Tervise kontroll

```powershell
dcdiag /v                       # DC üldtervis, sh DNS ja SYSVOL
dcdiag /test:dns /v             # ainult DNS
repadmin /replsummary           # replikatsiooni koond
repadmin /showrepl              # replikatsioon partneritega
netdom query fsmo               # kes hoiab FSMO rolle
nltest /dsgetdc:perenimi.local     # millise DC klient leiab
nslookup -type=SRV _ldap._tcp.dc._msdcs.perenimi.local
```

---

[← 4. Haldusvahendid](04-haldusvahendid.md) · [Sisukord](../README.md) · [6. DHCP →](06-dhcp.md)
