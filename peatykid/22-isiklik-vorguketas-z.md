## 22. Lisa: isiklik võrguketas Z: ühes juhendis (DFS + kvoot)

See peatükk on **iseseisev samm-sammuline juhend**: kõik vajalik on siin koos. Tulemus: kui rühma `DL_Isiklik_Ketas` kuuluv kasutaja logib Windows 11 kliendis domeeni sisse, siis

1. kui tal pole kausta `F:\Kasutajad\<kasutajanimi>`, **luuakse see automaatselt**;
2. kaustale rakendub kohe **100 MB range kvoot**;
3. kaust on kättesaadav DFS-i nimega **`\\perenimi.local\Kasutajad\<kasutajanimi>`** ja kaardistatakse võrgukettaks **`Z:`** (maht Exploreris 100 MB);
4. kausta sisu **peegeldatakse** (DFS Replication) AD1-lt AD2-le, nii et andmetest on teises serveris koopia;
5. kasutaja näeb ja avab ainult oma kausta – teiste kaustu ta ei näe (ABE) ega ava (NTFS).

> **NB!** Igas sammus on kaks samaväärset viisi: **A) GUI** ja **B) PowerShell**. Piisab ühest – kui teed GUI juhendi järgi, pole PowerShelli osa vaja (ja vastupidi). AD2 on Server Core, seega AD2 GUI-sammud tehakse AD1-st (Server Manager, MMC-konsoolid).

> **Serverite nimed.** Selles peatükis on serverid **AD1** (Desktop Experience, esmane failiserver) ja **AD2** (Server Core, koopia) nagu peatükis 1. Peatükkides 8, 13–15 on samad rollid nimedega DC1 ja CORE1. Kui oled teinud juba peatüki 15 (ketas `H:`), ära kasuta mõlemat lahendust samade kasutajate jaoks korraga.

![Sisselogimisel tekib Z: automaatselt – kuus sammu kliendist kahe serverini](joonised/22-tooskeem.png)

*Joonis: kuidas isiklik võrguketas tekib – kliendist domeenikontrolleri ja DFS-i kaudu AD1-le ning sealt AD2-le*

Kasutaja jaoks juhtub kõik ühe sisselogimise ajal: (1) arvuti ja kasutaja saavad domeenikontrollerilt GPO-d – kasutaja GPO rakendub ainult rühma `DL_Isiklik_Ketas` liikmele; (2) sisselogimisskript käivitub kohe; (3) skript kontrollib DFS-i nime kaudu, kas kasutaja kaust on olemas, ja loob selle vajadusel; (4) DFS suunab päringu AD1-le, kus kaust tekib kasutaja omandisse ja FSRM paneb sellele 100 MB kvoodi; (5) DFS Replication kopeerib kausta ja failid AD2-le; (6) skript kaardistab kausta kettaks `Z:`. Järgnevad sammud 22.3–22.11 seadistavad kõik need osad ükshaaval.

### 22.1 Kuidas see töötab

| Osa | Kus | Mida teeb |
| --- | --- | --- |
| Jagamine `Kasutajad` | AD1 ja AD2, `F:\Kasutajad` | Kaust, kus asuvad kasutajate kaustad; ABE sees |
| NTFS-õigused | `F:\Kasutajad` mõlemas serveris | Rühma liige võib luua **oma** alamkausta, kuid ei saa avada teiste omi (CREATOR OWNER + „This folder only“) |
| FSRM automaatkvoot | `F:\Kasutajad` mõlemas serveris | Iga uus alamkaust saab kohe malli „Kasutaja 100 MB“ (kvoodid ei replikeeru, seepärast mõlemas) |
| DFS nimeruum `\\perenimi.local\Kasutajad` | AD1 (aktiivne), AD2 (varu) | Üks domeenipõhine nimi, mis ei sõltu serveri nimest |
| DFS replikatsioon `RG-Kasutajad` | AD1 → AD2 | Peegeldab kasutajate kaustad ja failid teise serverisse |
| Arvuti-GPO `Arvuti_Sisselogimine` | OU Arvutid | Arvuti ootab sisselogimisel võrku ja käivitab sisselogimisskripti viivituseta |
| Kasutaja-GPO `U_Isiklik_Ketas_Z` | OU Kasutajad, turvafilter `DL_Isiklik_Ketas` | Sisselogimisskript loob puuduva kausta ja kaardistab selle `Z:`-ks |

**Miks on AD2 nimeruumi sihtmärk välja lülitatud?** DFS Replication on mitme ülemaga: kui kaks kasutajat (või sama kasutaja kahest arvutist) muudaksid sama faili eri serverites, võidab hiljem salvestatud versioon ja teine läheb kausta `ConflictAndDeleted`. Kasutajakaustade puhul soovitab Microsoft seetõttu hoida **aktiivsena ainult ühte sihtmärki**. AD2 hoiab ajakohast koopiat; kui AD1 on maas, lülitatakse AD2 sisse (22.12).

**Miks nimeruumi juurkaust ise on andmekaust?** Nii tekib tee täpselt kujul `\\perenimi.local\Kasutajad\<kasutajanimi>`. Microsoft ei soovita replikeerida nimeruumi juurkausta, **milles on DFS-kaustu** (need on erilised taaspunktid, mida DFS Replication ei kopeeri). Siin DFS-kaustu ei looda – juurkaustas on ainult tavalised kasutajakaustad –, seega replikatsioon töötab.

**Miks sisselogimisskript, mitte ainult GPP Drive Maps?** Rühmapoliitika laiendused töötavad kindlas järjekorras ja *Drive Maps* töötab enne *Folders* üksust. Kui kausta veel pole, ebaõnnestub esimesel sisselogimisel kaardistamine ja `Z:` ilmub alles järgmisel korral. Skript loob kausta ja kaardistab ketta ühe korraga õiges järjekorras.

### 22.2 Eeldused

- Domeen `perenimi.local`, AD1 ja AD2 on domeenikontrollerid (peatükk 5), OU-d `Labor → Kasutajad`, `Arvutid`, `Ryhmad` on olemas.
- Mõlemas serveris on andmeketas `F:` (peatükk 3.6).
- AD2 on AD1 Server Manageris lisatud (*Manage → Add Servers*).
- Windows 11 klient on domeenis ja asub OU-s `Arvutid` (või selle alam-OU-s); testkasutaja asub OU-s `Kasutajad` (või selle alam-OU-s, nt `Õpilased`).

**Sammude järjekord.** Kõigepealt valmistatakse ette kaust ja selle õigused ning kvoot, alles siis luuakse DFS-nimeruum, mis võtab valmis jagamise oma juureks:

| Samm | Mis | Kus |
| --- | --- | --- |
| 1 | rollid: File Server, FSRM, DFS Namespaces, DFS Replication | AD1, AD2 |
| 2 | turvarühm `DL_Isiklik_Ketas` | AD |
| 3 | kaust `F:\Kasutajad` ja jagamine `Kasutajad` | AD1, AD2 |
| 4 | juurkausta NTFS-õigused | AD1, AD2 |
| 5 | 100 MB automaatkvoot | AD1, AD2 |
| 6 | **DFS-nimeruum** `\\perenimi.local\Kasutajad` | DFS Management |
| 7 | DFS-replikatsioon AD1 → AD2 | DFS Management |
| 8–9 | GPO-d ja sisselogimisskript | GPMC |

### 22.3 Samm 1: rollid AD1-le ja AD2-le

Vaja on: **File Server**, **File Server Resource Manager**, **DFS Namespaces**, **DFS Replication**.

**Variant A: GUI**

1. AD1 *Server Manager → Manage → Add Roles and Features* → *Role-based or feature-based installation* → server **AD1**.
2. *Server Roles → File and Storage Services → File and iSCSI Services* → märgi **File Server**, **File Server Resource Manager**, **DFS Namespaces**, **DFS Replication** → *Add Features* (lisab ka konsoolid *DFS Management* ja *File Server Resource Manager*) → *Install*.
3. Korda samme 1–2 serverile **AD2**.

**Variant B: PowerShell**

```powershell
# AD1-l: mõlemale serverile korraga
Invoke-Command -ComputerName AD1, AD2 -ScriptBlock {
  Install-WindowsFeature FS-FileServer, FS-Resource-Manager, FS-DFS-Namespace, FS-DFS-Replication -IncludeManagementTools
}
```

### 22.4 Samm 2: turvarühm

Rühm `DL_Isiklik_Ketas` määrab, **kes saavad isikliku Z-ketta**. Seda rühma kasutatakse peatükis kahes kohas:

- **22.6 NTFS-õigused** – rühma liikmed tohivad juurkausta `Kasutajad` oma kausta luua;
- **22.11 GPO turvafilter** – Z-ketta sisselogimisskript käivitub ainult rühma liikmetele.

Uue kasutaja lisamiseks piisab, kui ta lisatakse sellesse rühma (või mõnda selle liikmesrühma) – kaust, kvoot ja ketas tekivad tema esimesel sisselogimisel ise.

**Variant A: GUI**

1. AD1: `dsa.msc` → paremklikk `Labor → Ryhmad` → *New → Group* → `DL_Isiklik_Ketas`, **Domain local**, **Security** → OK.
2. Topeltklikk rühmal → *Members → Add...* → globaalrühmad (nt `Students; Teachers`, `GG_Opilased; GG_Opetajad` või `GG_IT; GG_Raamatupidamine; GG_Myyk` – vastavalt sellele, kuidas rühmad sinu domeenis on nimetatud) või testiks üks kasutaja → *Check Names* → OK.

**Variant B: PowerShell**

```powershell
New-ADGroup -Name DL_Isiklik_Ketas -GroupScope DomainLocal -GroupCategory Security `
  -Path "OU=Ryhmad,OU=Labor,DC=perenimi,DC=local" -Description "Isiklik võrguketas Z:"
Add-ADGroupMember DL_Isiklik_Ketas -Members GG_IT, GG_Raamatupidamine, GG_Myyk
```

Rühma liikmesus jõustub kasutaja **järgmisel sisselogimisel**.

> **Kus rühm asub ja kes võivad olla liikmed?** Rühma asukoht AD-s (OU) ei mõjuta, kellele see kehtib – loeb ainult **liikmesus**. Loo rühm OU-sse `Ryhmad`, kus on kõik rühmad koos. Domeenilokaalse rühma liikmeteks võivad olla kasutajad ja globaalrühmad **mis tahes OU-st** (nt `Kasutajad → Õpilased` ja `Kasutajad → Õpetajad`). GPO seevastu lingitakse kasutajate OU-le `Kasutajad` ja see päritakse automaatselt alam-OU-desse `Õpilased` ja `Õpetajad` (kui neil pole *Block Inheritance*). Kontroll: GPMC-s vali alam-OU → vahekaart *Group Policy Inheritance* – `U_Isiklik_Ketas_Z` peab seal olema. Eri kvoodid õpilastele ja õpetajatele: vt 22.13.

### 22.5 Samm 3: kaust ja jagamine `Kasutajad` mõlemas serveris

Selles sammus tehakse tavaline jagatud kaust. DFS-nimeruumi siin veel ei looda – see tuleb sammus 6 (22.8), kus nimeruum võtab selle jagamise oma juureks. Nii on õigused ja kvoot paigas juba enne, kui kasutajad nimeruumi kaudu ligi pääsevad.

Domeenipõhise nimeruumi juurjagamise nimi on sama mis nimeruumil, seega jagamise nimi on **`Kasutajad`** (ilma `$`-ta). Peidetud jagamist (`Kasutajad$`) pole vaja: kasutajad ei pöördu serveri poole otse, vaid tee `\\perenimi.local\Kasutajad` kaudu, ja teiste kasutajate kaustu ei paljasta ka see jagamine – ABE ja NTFS-õigused näitavad igaühele ainult tema enda kausta.

**Variant A: GUI**

1. AD1 *Server Manager → File and Storage Services → Shares → TASKS → New Share...* → **SMB Share – Quick**.
2. *Server*: **AD1**, **Type a custom path** `F:\Kasutajad` (kausta puudumisel loob viisard selle).
3. *Share name*: `Kasutajad`.
4. *Other Settings*: märgi **Enable access-based enumeration**.

   > **Mida ABE (*access-based enumeration*) teeb?** Kaustas `Kasutajad` on iga kasutaja isiklik kaust, mille nimi on tema kasutajanimi. **Ilma ABE-ta** näeb iga kasutaja jagamist sirvides **kõigi** kaustade nimesid, nt `mari.maasikas`, `liis.lepp`, `kati.karu`. Avada ta neid ei saa (*Access is denied*), aga nimekiri paljastab kõigi kasutajate nimed ja tekitab segadust. **ABE-ga** näitab server igale kasutajale ainult neid kaustu ja faile, millele tal on vähemalt lugemisõigus – õpilane näeb ainult oma kausta.
   >
   > ABE ei muuda õigusi, vaid ainult **nähtavust**: ligipääsu piiravad endiselt NTFS-õigused (samm 4). Seepärast peavad olema korras mõlemad – ABE peidab, NTFS keelab.
   >
   > Kontroll pärast peatüki lõppu: logi kliendis sisse kahe erineva kasutajana ja ava `\\perenimi.local\Kasutajad`. Kumbki näeb ainult oma kausta. Võrdluseks lülita ABE jagamisel ajutiselt välja (*Server Manager → Shares → Kasutajad → Properties → Settings*) ja vaata uuesti – nähtavad on kõigi kaustad.
5. *Permissions → Customize permissions... →* vahekaart *Share*: eemalda *Everyone*, lisa **Authenticated Users: Full Control** (tegeliku ligipääsu piiravad NTFS-õigused) → OK → *Create*.
6. Korda samme 1–5, valides serveriks **AD2**.

![Skeem · New Share Wizard: Kasutajad](joonised/22-skeem-jagamine.png)

*Skeem · New Share Wizard: Kasutajad*

**Variant B: PowerShell**

```powershell
Invoke-Command -ComputerName AD1, AD2 -ScriptBlock {
  New-Item F:\Kasutajad -ItemType Directory -Force | Out-Null
  New-SmbShare -Name Kasutajad -Path F:\Kasutajad -FullAccess 'Authenticated Users' -FolderEnumerationMode AccessBased
}
```

### 22.6 Samm 4: juurkausta NTFS-õigused mõlemas serveris

**Algolukord.** Uus kaust pärib õigused ketta juurest. *Security* vahelehel on siis neli päritud kirjet: **CREATOR OWNER**, **SYSTEM**, **Administrators** ja **Users**. Domeenikontrolleris tähendab *Users* kõiki domeeni kasutajaid (*Domain Users*, *Authenticated Users*): igaüks saaks lugeda kogu kausta ja luua sinna faile ja kaustu ka teiste nimel. Seepärast katkestatakse pärimine ja seatakse õigused tabeli järgi ümber – *Users* kaob, asemele tuleb rühm `DL_Isiklik_Ketas`, kellel on juurkaustas ainult nii palju õigust, et oma kaust luua.

Kui sinu serveris on andmeketas mõne teise tähega (nt `E:`), kasuta kõikjal selle peatüki käskudes oma ketta tähte.

**Tulemus:**

| Kellele | Õigus | Kehtib |
| --- | --- | --- |
| SYSTEM | Full control | See kaust, alamkaustad ja failid |
| Administrators (domeenikontrolleris domeeni sisseehitatud rühm, sh *Domain Admins*) | Full control | See kaust, alamkaustad ja failid |
| CREATOR OWNER | Full control | **Ainult alamkaustad ja failid** |
| PERENIMI\\DL\_Isiklik\_Ketas | Traverse folder, List folder / read data, Read attributes, Read extended attributes, Read permissions, Create folders / append data | **Ainult see kaust** |

Need õigused lubavad sisselogimisskriptil (22.11) kasutaja esimesel sisselogimisel tema kausta **automaatselt luua**. Skript töötab kasutaja nimel, seega saab loodud kausta omanikuks see kasutaja ja CREATOR OWNER annab talle sellele kaustale täieliku õiguse. Teiste kasutajate kaustadele tal õigust pole ja ABE peidab need ka nimekirjast. Kasutaja ise ega administraator ei pea kausta käsitsi looma.

Õigused seatakse **mõlemas serveris** – siis on AD2 koopia kohe kasutatav, kui see peaks AD1 asemele astuma. Alamkaustade ja failide õigused kopeerib DFS Replication ise.

**Variant A: GUI**

1. Ava kausta õigused ühel kahest viisist:
   - File Exploreris `\\AD1\F$` → paremklikk `Kasutajad` → *Properties → Security → **Advanced***, või
   - *Server Manager → File and Storage Services → Shares* → paremklikk `Kasutajad` → *Properties → Permissions → **Customize permissions...***.
2. **Disable inheritance** → **Convert inherited permissions into explicit permissions on this object**. Kirjed jäävad alles, kuid *Inherited from* muutub väärtuseks *None* ja neid saab muuta.
3. Vali kirje **Users** (*Read & execute*) → **Remove**. Vali teine kirje **Users** (*Special*) → **Remove**. Alles jäävad **Administrators**, **CREATOR OWNER** (*Subfolders and files only*) ja **SYSTEM** – need on juba õiged, neid ei muudeta.
4. **Add** → *Select a principal* → `DL_Isiklik_Ketas` → *Check Names* → OK → *Applies to*: **This folder only** → *Show advanced permissions* → märgitud peavad olema **Traverse folder / execute file**, **List folder / read data**, **Read attributes**, **Read extended attributes**, **Create folders / append data** ja **Read permissions** → OK.

   Lugemisõigused on aknas vaikimisi juba märgitud; juurde tuleb märkida ainult **Create folders / append data**. Märkimata peavad jääma **Create files / write data**, kõik *Write*- ja *Delete*-õigused, *Change permissions* ja *Take ownership* – muidu saaks kasutaja juurkausta faile luua või teiste kaustu kustutada.
5. *Apply* → OK. Kontroll: aknas on täpselt neli kirjet – Administrators, CREATOR OWNER, SYSTEM ja DL_Isiklik_Ketas – ning kõigil *Inherited from* = *None*.
6. Tee sama AD2 kaustal – vt allpool **„AD2 (Core-server) õigused“**.

![Skeem · NTFS: Permission Entry, DL_Isiklik_Ketas](joonised/22-skeem-ntfs-ryhm.png)

*Skeem · NTFS: Permission Entry, DL_Isiklik_Ketas*

**Variant B: PowerShell (icacls)**

```powershell
Invoke-Command -ComputerName AD1, AD2 -ScriptBlock {
  icacls F:\Kasutajad /inheritance:d          # pärimine välja, päritud kirjed jäävad alles
  icacls F:\Kasutajad /remove:g Users          # mõlemad Users kirjed ära
  icacls F:\Kasutajad /grant "PERENIMI\DL_Isiklik_Ketas:(RD,AD,X,RA,REA,RC)"
  icacls F:\Kasutajad
}
```

#### AD2 (Core-server) õigused

AD2-l pole graafilist liidest, seega on kaks võimalust. Piisab ühest.

**Variant A: GUI AD1-lt**

1. AD1 File Exploreri aadressiribale kirjuta `\\AD2\F$` → Enter.
2. Paremklikk kaustal `Kasutajad` → *Properties → Security → **Advanced***.
   (Sama aken avaneb ka jagamise kaudu: aadressiribale `\\AD2` → paremklikk jagamisel `Kasutajad` → *Properties → Security → Advanced* – vahekaart *Security* näitab ka siis AD2 kausta NTFS-õigusi.)
3. Tee samad sammud nagu AD1-l (2–5): **Disable inheritance** → **Convert...** → eemalda mõlemad **Users** kirjed → **Add** `DL_Isiklik_Ketas`, *This folder only*, samad õigused → *Apply* → OK.
4. Kontroll: aknas on neli kirjet – Administrators, CREATOR OWNER, SYSTEM, DL_Isiklik_Ketas.

**Variant B: PowerShell AD2-l (kui AD1 on tehtud GUI-ga)**

Logi AD2 konsooli (Proxmoxis) sisse domeeniadministraatorina, `sconfig` menüüst vali **15) Exit to command line (PowerShell)** ja käivita:

```powershell
icacls F:\Kasutajad /inheritance:d          # pärimine välja, päritud kirjed jäävad alles
icacls F:\Kasutajad /remove:g Users          # mõlemad Users kirjed ära
icacls F:\Kasutajad /grant "PERENIMI\DL_Isiklik_Ketas:(RD,AD,X,RA,REA,RC)"
icacls F:\Kasutajad                          # kontroll
```

Sama AD1-lt kaugkäsuna: `Invoke-Command -ComputerName AD2 -ScriptBlock { ...samad read... }`.

Asenda `F:` oma andmeketta tähega ja `PERENIMI` oma domeeni NetBIOS-nimega (nt `TEST`). Kontrolli väljundis, et `Users` puudub ja `DL_Isiklik_Ketas` real on `(RD,AD,X,RA,REA,RC)` – sulgudes pole `(OI)(CI)`, sest õigus kehtib ainult sellele kaustale. Käske võib korrata: kui pärimine on juba välja lülitatud ja *Users* eemaldatud, ei muuda need midagi.

### 22.7 Samm 5: 100 MB automaatkvoot mõlemas serveris

FSRM-i seaded **ei replikeeru** DFS-iga. Kui automaatkvoot oleks ainult AD1-l, poleks AD2 koopial piirangut ja pärast AD2-le ümberlülitamist saaksid kasutajad salvestada piiramatult. Seepärast tehakse mall ja automaatkvoot mõlemasse serverisse.

**Variant A: GUI**

1. AD1: *Tools → File Server Resource Manager*.
2. *Quota Management → Quota Templates* → paremklikk **Create Quota Template...** → *Template name* `Kasutaja 100 MB`, *Limit* **100 MB**, **Hard quota** → soovi korral *Add...* lävi 85% (*Event Log → Send warning to event log*) → OK.
3. *Quota Management → Quotas* → paremklikk **Create Quota...** → *Quota path* `F:\Kasutajad` → **Auto apply template and create quotas on existing and new subfolders** → *Derive properties from this quota template*: `Kasutaja 100 MB` → *Create*.
4. Paremklikk *File Server Resource Manager (Local)* → **Connect to Another Computer** → `AD2` → korda samme 2–3.

![Skeem · FSRM: Create Quota (automaatkvoot)](joonised/13-skeem-fsrm-kvoot.png)

*Skeem · FSRM: Create Quota (automaatkvoot)*

**Variant B: PowerShell**

```powershell
Invoke-Command -ComputerName AD1, AD2 -ScriptBlock {
  $hoiatus = New-FsrmAction -Type Event -EventType Warning -Body "[Source Io Owner] on täitnud [Quota Used Percent]% kvoodist: [Quota Path]"
  $t85 = New-FsrmQuotaThreshold -Percentage 85 -Action $hoiatus
  New-FsrmQuotaTemplate -Name "Kasutaja 100 MB" -Size 100MB -Threshold $t85
  New-FsrmAutoQuota -Path F:\Kasutajad -Template "Kasutaja 100 MB"
}
```

### 22.8 Samm 6: DFS nimeruum `\\perenimi.local\Kasutajad`

**Variant A: GUI**

1. AD1: *Tools → DFS Management* → paremklikk *Namespaces* → **New Namespace...**.
2. *Namespace Server*: `AD1` → *Next*.
3. *Namespace Name and Settings*: *Name* **`Kasutajad`** → **Next**. Nuppu *Edit Settings...* pole vaja vajutada.
   Viisard märkab, et jagamine `Kasutajad` on serveris juba olemas (samm 3), ja küsib hoiatusaknas: *A shared folder named "Kasutajad" already exists on the server "AD1"... Do you want to use the existing shared folder and its current security settings?* → **Yes**. Nimeruum kasutab nüüd olemasolevat jagamist (`F:\Kasutajad`) koos selle jagamis- ja NTFS-õiguste ning kvoodiga; *Edit Settings* aknas tehtud valikud ei rakenduks niikuinii.
4. *Namespace Type*: **Domain-based namespace**, märgitud **Enable Windows Server 2008 mode** → *Next* → *Create* → *Close*. Nimeruumi tee on nüüd `\\perenimi.local\Kasutajad`.
5. **Nimeruumi ABE:** vasakul puus paremklikk `\\perenimi.local\Kasutajad` (või paremal *Actions* → **Properties**) → vahekaart **Advanced** → märgi **Enable access-based enumeration for this namespace** → OK.
   Vahekaardil *Namespace* on **0 entries** – see on õige. Seal kuvatakse ainult DFS-kaustu (*New Folder...*), mida selles lahenduses pole: kasutajate kaustad asuvad otse juurjagamises `F:\Kasutajad`. Nende peitmise teeb jagamise ABE sammust 3. Nimeruumi ABE lülitatakse sisse igaks juhuks, et ka hiljem lisatavad DFS-kaustud oleksid nähtavad ainult neile, kellel on nendele õigus.
6. **Teine nimeruumiserver:** paremklikk nimeruum → **Add Namespace Server...** → *Namespace server* `AD2` → OK. Kui küsitakse, kas kasutada AD2 olemasolevat jagamist `Kasutajad`, vasta **Yes**.
7. **AD2 varuks:** vali nimeruum → vahekaart **Namespace Servers** → paremklikk `\\AD2\Kasutajad` → **Disable Namespace Server** (referral välja). Kliendid suunatakse nüüd alati AD1-le; AD2 jääb ajakohaseks varuks.

![Skeem · DFS: nimeruumi serverid (AD2 varuks)](joonised/22-skeem-dfs-nimeruum.png)

*Skeem · DFS: nimeruumi serverid (AD2 varuks)*

**Variant B: PowerShell**

```powershell
New-DfsnRoot -Path "\\perenimi.local\Kasutajad" -TargetPath "\\AD1.perenimi.local\Kasutajad" `
  -Type DomainV2 -EnableAccessBasedEnumeration $true
New-DfsnRootTarget -Path "\\perenimi.local\Kasutajad" -TargetPath "\\AD2.perenimi.local\Kasutajad"
Set-DfsnRootTarget -Path "\\perenimi.local\Kasutajad" -TargetPath "\\AD2.perenimi.local\Kasutajad" -State Offline
Get-DfsnRootTarget -Path "\\perenimi.local\Kasutajad"     # AD1 Online, AD2 Offline
```

### 22.9 Samm 7: DFS replikatsioon AD1 → AD2

**Variant A: GUI**

1. *DFS Management* → paremklikk **Replication** → **New Replication Group...**.
2. *Replication Group Type*: **Multipurpose replication group** → *Next*.
3. *Name*: `RG-Kasutajad` → *Next*.
4. *Replication Group Members*: *Add...* → `AD1` ja `AD2` → *Next*.
5. *Topology Selection*: **Full mesh** → *Next*.
6. *Replication Group Schedule and Bandwidth*: **Replicate continuously using the specified bandwidth**, *Full* → *Next*.
7. *Primary Member*: **AD1** (tema sisu loetakse esialgsel sünkroniseerimisel õigeks) → *Next*.
8. *Folders to Replicate*: *Add...* → *Local path* `F:\Kasutajad`, *Name* `Kasutajad`, *Permissions*: **Keep existing permissions** → OK → *Next*.
9. *Local Path of Kasutajad on Other Members*: vali **AD2** → *Edit...* → **Enabled**, *Local path* `F:\Kasutajad` → OK → *Next* → *Create* → *Close*.
10. Esialgne sünkroniseerimine algab, kui mõlemad serverid on AD-st konfiguratsiooni lugenud (kuni ~15 min). Valmis olekut näitab AD2 logis *DFS Replication* sündmus **4104**.

![Skeem · DFS: Replicate Folder Wizard, Primary Member](joonised/14-skeem-dfs-primary.png)

*Skeem · DFS: esmane liige (sama põhimõte nagu peatükis 14)*

**Variant B: PowerShell**

```powershell
New-DfsReplicationGroup -GroupName RG-Kasutajad |
  New-DfsReplicatedFolder -FolderName Kasutajad |
  Add-DfsrMember -ComputerName AD1, AD2
Add-DfsrConnection -GroupName RG-Kasutajad -SourceComputerName AD1 -DestinationComputerName AD2
Set-DfsrMembership -GroupName RG-Kasutajad -FolderName Kasutajad -ComputerName AD1 -ContentPath F:\Kasutajad -PrimaryMember $true -Force
Set-DfsrMembership -GroupName RG-Kasutajad -FolderName Kasutajad -ComputerName AD2 -ContentPath F:\Kasutajad -Force
Update-DfsrConfigurationFromAD -ComputerName AD1, AD2     # kiirendab algust
```

`Add-DfsrConnection` loob kahesuunalise ühenduse: kui AD2 on mingil ajal aktiivne, liiguvad muudatused ka tagasi AD1-le.

### 22.10 Samm 8: arvuti-GPO `Arvuti_Sisselogimine`

**Milleks see GPO on.** See GPO ei anna kellelegi ketast – Z-ketta skript ja rühmapõhine filter tulevad järgmises sammus (22.11). Siin seadistatakse tööjaamad nii, et skript **jõuaks üldse käivituda ja käivituks kohe**. Ilma selleta näeks kasutaja esimesel sisselogimisel tühja Exploreri ilma Z-kettata ja arvaks, et midagi on katki.

| Seade | Probleem ilma selleta | Mis seade teeb |
| --- | --- | --- |
| **Always wait for the network at computer startup and logon** | Windows 10/11 laseb kiiruse huvides kasutaja sisse **enne**, kui võrk on valmis, ja rakendab rühmapoliitika taustal. Uuele kasutajale või pärast GPO muutmist jõuab sisselogimisskript kohale alles **teisel või kolmandal** sisselogimisel. | Arvuti ootab sisselogimisel võrku ja domeenikontrollerit ning loeb kõik GPO-d enne töölaua kuvamist. Skript ja ketas on olemas kohe esimesel korral. |
| **Configure Logon Script Delay** = 0 | Windows käivitab sisselogimisskriptid vaikimisi **5 minutit** pärast sisselogimist, et sisselogimine oleks kiirem. Kasutaja ootaks Z-ketast 5 minutit. | Skript käivitub kohe sisselogimisel: kaust luuakse ja Z: ühendatakse sekunditega. |

Mõlemad on **arvutiseaded**, seepärast lingitakse GPO arvutite OU-le. Kui peatüki 15 GPO `C_Oota_Vorku` on juba olemas ja lingitud OU-le `Arvutid`, lisa teine seade sinna ega tee uut GPO-d.

**Variant A: GUI**

1. AD1: `gpmc.msc` → paremklikk OU-l `Labor → Arvutid` → **Create a GPO in this domain, and Link it here...** → nimi `Arvuti_Sisselogimine` → OK → paremklikk uuel GPO-l → **Edit**.
2. *Computer Configuration → Policies → Administrative Templates → System → Logon* → **Always wait for the network at computer startup and logon** → *Enabled*.
   *Miks:* muidu laseb Windows kasutaja sisse enne, kui võrk ja domeenikontroller on kättesaadavad, ning Z-ketta skript ei jõua esimesel sisselogimisel käivituda. Selle seadega loetakse kõik GPO-d enne töölaua avanemist ja ketas on olemas kohe.
3. *Computer Configuration → Policies → Administrative Templates → System → Group Policy* → **Configure Logon Script Delay** → *Enabled*, *minutes* **0**.
   *Miks:* Windows ootab vaikimisi enne sisselogimisskriptide käivitamist 5 minutit. Väärtusega 0 käivitub `Isiklik_Z.cmd` kohe: kaust luuakse ja Z: ühendatakse sekunditega.
4. Sulge redaktor. GPO on juba OU-le `Labor → Arvutid` lingitud (samm 1).

   > **Miks OU `Arvutid`, mitte `Kasutajad`?** Mõlemad seaded on *Computer Configuration* all, need rakenduvad **arvutile** ja arvuti saab need oma OU järgi. Kui lingiksid GPO OU-le `Kasutajad`, kus on ainult kasutajakontod, ei rakenduks see mitte kellelegi. Sellepärast on GPO nimes sõna *Arvuti*. Kasutajale mõeldud GPO `U_Isiklik_Ketas_Z` (22.11) lingitakse OU-le `Kasutajad`.

![Skeem · GPO: Configure Logon Script Delay](joonised/22-skeem-skripti-viivitus.png)

*Skeem · GPO: Configure Logon Script Delay*

**Variant B: PowerShell**

```powershell
New-GPO -Name Arvuti_Sisselogimine | New-GPLink -Target "OU=Arvutid,OU=Labor,DC=perenimi,DC=local"
Set-GPRegistryValue -Name Arvuti_Sisselogimine -Key "HKLM\Software\Policies\Microsoft\Windows NT\CurrentVersion\Winlogon" `
  -ValueName SyncForegroundPolicy -Type DWord -Value 1
Set-GPRegistryValue -Name Arvuti_Sisselogimine -Key "HKLM\Software\Policies\Microsoft\Windows\System" `
  -ValueName EnableLogonScriptDelay -Type DWord -Value 1
Set-GPRegistryValue -Name Arvuti_Sisselogimine -Key "HKLM\Software\Policies\Microsoft\Windows\System" `
  -ValueName AsyncScriptDelay -Type DWord -Value 0
```

### 22.11 Samm 9: kasutaja-GPO `U_Isiklik_Ketas_Z` ja skript

Skript `Isiklik_Z.cmd`. Tee skriptis on DFS-i nimi, mitte serveri nimi – nii ei pea skripti muutma, kui aktiivne server vahetub. Asenda `perenimi.local` oma domeeni nimega.

**Kuhu skript salvestada:**

1. **Esialgu AD1-l ajutisse kausta**, nt `C:\Install\Isiklik_Z.cmd`: Notepad → kleebi skript → *File → Save As* → *Save as type*: **All Files**, *Encoding*: **ANSI**, nimi `Isiklik_Z.cmd`.
2. **Lõplik koht on GPO enda kaust SYSVOL-is.** See kopeeritakse sinna allpool GUI sammus 2 (*Show Files...*): `\\perenimi.local\SYSVOL\perenimi.local\Policies\{GPO GUID}\User\Scripts\Logon`. SYSVOL replikeerub kõigile domeenikontrolleritele, nii et klient leiab skripti ka siis, kui AD1 pole kättesaadav. Kausta ise otsima ei pea – *Show Files...* avab selle.

```bat
@echo off
rem Isiklik võrguketas Z: – loob puuduva kausta ja kaardistab selle (DFS)
set "JUUR=\\perenimi.local\Kasutajad"
if not exist "%JUUR%\%USERNAME%\" mkdir "%JUUR%\%USERNAME%"
net use Z: /delete /y >nul 2>&1
net use Z: "%JUUR%\%USERNAME%" /persistent:no
```

Kasutaja ei pea ise midagi tegema: skript käivitub **automaatselt igal sisselogimisel**. Kui kasutaja logib domeeni esimest korda ja tal pole veel kausta, loob skript selle (DFS suunab loomise AD1-le, kust see replikeerub AD2-le); järgmistel kordadel on kaust olemas ja skript ainult kaardistab `Z:`. Skript töötab sisse loginud kasutaja nimel (tema õigustega), seetõttu saab loodud kausta omanikuks see kasutaja ja CREATOR OWNER reegel annab talle kaustale täisõiguse. FSRM märkab uue kausta ja paneb sellele kohe 100 MB kvoodi.

**Variant A: GUI**

1. `gpmc.msc` → paremklikk OU-l `Labor → Kasutajad` → **Create a GPO in this domain, and Link it here...** → nimi `U_Isiklik_Ketas_Z` → OK → paremklikk uuel GPO-l → **Edit**. Nii luuakse GPO ja lingitakse see kasutajate OU-le ühe korraga.
2. *User Configuration → Policies → Windows Settings → Scripts (Logon/Logoff)* → topeltklikk **Logon** → **Show Files...** → avanevasse SYSVOL-i kausta kopeeri `Isiklik_Z.cmd` → sulge kaust.
3. *Logon Properties* aknas on loend esialgu **tühi** – kausta kopeeritud fail ei ilmu sinna ise, see tuleb registreerida: **Add...** → **Browse...** (avaneb sama kaust, kuhu faili kopeerisid) → vali `Isiklik_Z.cmd` → *Open* → *Script Parameters* jäta tühjaks → OK. Nüüd on `Isiklik_Z.cmd` loendis → **OK**. Sulge redaktor.
   Kui *Browse* aknas faili pole või see on nimega `Isiklik_Z.cmd.txt`, salvestas Notepad selle tekstifailina: lülita Exploreris sisse *View → File name extensions* ja nimeta fail ümber `Isiklik_Z.cmd`-ks.
4. **Turvafilter** – määrab, kellele GPO rakendub:
   1. GPMC vasakul puus ava OU `Labor → Kasutajad` ja **klõpsa GPO lingil `U_Isiklik_Ketas_Z`**, nii et see on sinisega valitud (aktiivne). Kui avaneb teade *You have selected a link to a Group Policy Object...*, vajuta OK.
   2. Paremal paanil ava vahekaart **Scope**. Allosas on jaotis **Security Filtering**, kus on vaikimisi *Authenticated Users*.
   3. Vali *Authenticated Users* → **Remove** → kinnita *OK*.
   4. **Add...** → kirjuta `DL_Isiklik_Ketas` → *Check Names* → OK. Nüüd on *Security Filtering* all ainult `DL_Isiklik_Ketas`.

   ![Kuvatõmmis · GPMC: vasakul valitud GPO link, paremal Scope → Security Filtering](joonised/22-kuvatommis-gpo-scope.png)

   *Kuvatõmmis: vasakul puus on valitud OU `KASUTAJAD` all olev GPO (selles laboris nimega `Kasutajate_Võrguketas`), paremal vahekaardil Scope on Security Filtering veel vaikimisi olekus – Authenticated Users. Selle asemele tuleb `DL_Isiklik_Ketas`.*

   ![Kuvatõmmis · GPMC: Security Filtering pärast muutmist – ainult turvarühm](joonised/22-kuvatommis-gpo-scope-tulemus.png)

   *Kuvatõmmis: tulemus pärast sammu 4 – Authenticated Users on eemaldatud ja Security Filtering all on ainult turvarühm (selles laboris `Kasutajate_Võrguketas`, juhendis `DL_Isiklik_Ketas`).*
5. Vahekaart **Delegation** → **Add...** → `Authenticated Users` → *Check Names* → OK → *Permissions*: **Read** → OK.
   Pärast seda on loendis rida *Authenticated Users – Read*. **See samm on kohustuslik:** alates 2016. aasta turvauuendusest (MS16-072) loeb Windows ka kasutaja GPO-sid **arvutikonto** nimel. Arvutikonto ei ole rühmas `DL_Isiklik_Ketas`, seega kui *Authenticated Users* (kuhu kuuluvad ka arvutid) pole lugemisõigust, ei näe arvuti GPO-d ja Z-ketast ei saa keegi – ka mitte rühma liikmed. *Read* ainult lubab GPO-d lugeda; rakendub see endiselt ainult `DL_Isiklik_Ketas` liikmetele (*Apply group policy*).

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

### 22.12 Kontroll ja ümberlülitus AD2-le

1. Kliendil (administraatorina): `gpupdate /force` ja **taaskäivita** (arvuti-GPO).
2. Logi sisse rühma liikmena, kes pole varem sisse loginud. Mõne sekundi jooksul ilmub Exploreris **`Z:`**; selle omadustes on maht **100 MB**.
3. Kliendil: `whoami /groups | findstr DL_Isiklik_Ketas` (rühm tokenis), `gpresult /r` (*Applied GPOs*: `U_Isiklik_Ketas_Z`), `net use` (`Z:` → `\\perenimi.local\Kasutajad\<nimi>`).
4. Kliendil Exploreris: paremklikk `Z:` → *Properties* → vahekaart **DFS** näitab aktiivset serverit (`\\AD1\Kasutajad`).
5. AD1-l ja AD2-l: `Get-FsrmQuota -Path F:\Kasutajad\*` – uus kaust on mõlemas serveris 100 MB piiranguga (AD2-l pärast replikatsiooni).
6. Salvesta `Z:`-le fail ja kontrolli mõne hetke pärast, et see on olemas ka `\\AD2\F$\Kasutajad\<nimi>` all.
7. Kopeeri `Z:`-le üle 100 MB faile – kopeerimine katkeb teatega, et ruumi pole.
8. Ava `\\perenimi.local\Kasutajad` – näha on ainult oma kaust; teise kasutaja kaust annab *Access denied*.
9. Logi sisse kasutajana, kes **ei** kuulu rühma: `Z:` ei teki ja `gpresult /r` näitab GPO-d *Denied GPOs* all (*Security Filtering*).

![Skeem · Tulemus: Z: ketas Exploreris](joonised/22-skeem-tulemus-z.png)

*Skeem · Tulemus: Z: ketas Exploreris*

**Ümberlülitus, kui AD1 on maas:** *DFS Management* → nimeruum → *Namespace Servers* → paremklikk `\\AD2\Kasutajad` → **Enable Namespace Server** (ja AD1 korral *Disable*). PowerShellis:

```powershell
Set-DfsnRootTarget -Path "\\perenimi.local\Kasutajad" -TargetPath "\\AD2.perenimi.local\Kasutajad" -State Online
Set-DfsnRootTarget -Path "\\perenimi.local\Kasutajad" -TargetPath "\\AD1.perenimi.local\Kasutajad" -State Offline
```

Kliendid hoiavad DFS-i suunamist (*referral*) vahemälus kuni 5 minutit; kiirendamiseks kliendil `dfsutil cache referral flush` või logi välja ja sisse. Skripti ja GPO-d muuta pole vaja, sest need kasutavad DFS-i nime.

### 22.13 Lisavõimalus: õpilased 100 MB, õpetajad 200 MB

FSRM-i kvoot on seotud **kaustaga**, mitte kasutaja ega rühmaga. Seetõttu ei saa üks automaatkvoot anda eri rühmadele eri mahtu. Lahendus: kaks alamkausta, kummalgi oma automaatkvoot, ja skript valib kasutaja rühma järgi õige alamkausta. Kasutaja tee on siis `\\perenimi.local\Kasutajad\Opilased\<nimi>` või `\\perenimi.local\Kasutajad\Opetajad\<nimi>`.

| Kaust | Kes saab sinna oma kausta luua | Automaatkvoot |
| --- | --- | --- |
| `F:\Kasutajad` | mitte keegi (ainult läbimine) | puudub |
| `F:\Kasutajad\Opilased` | `DL_Isiklik_Opilased` | mall „Opilane 100 MB“ |
| `F:\Kasutajad\Opetajad` | `DL_Isiklik_Opetajad` | mall „Opetaja 200 MB“ |

Rühmad (AGDLP): kasutajad on globaalrühmades `GG_Opilased` ja `GG_Opetajad` (kasutajad võivad asuda OU-des `Õpilased` ja `Õpetajad`), need on vastavalt rühmades `DL_Isiklik_Opilased` ja `DL_Isiklik_Opetajad`, ning mõlemad DL-rühmad on rühma `DL_Isiklik_Ketas` liikmed. Nii jääb GPO turvafilter (22.11) samaks.

> **NB!** Kui oled 22.7 järgi juba teinud automaatkvoodi kaustale `F:\Kasutajad`, eemalda see **enne** alamkaustade loomist – **mõlemas serveris**. Muidu saaks kaust `Opilased` ise 100 MB kvoodi, mis oleks kõigi õpilaste peale kokku. Kui seal on juba kasutajakaustu, tõsta need õigesse alamkausta. Kaustad ja õigused loo AD1-l (need replikeeruvad AD2-le); kvoodimallid ja automaatkvoodid tee mõlemas serveris.

**Variant A: GUI**

1. **Rühmad:** `dsa.msc` → `Labor → Ryhmad` → *New → Group*: `GG_Opilased` ja `GG_Opetajad` (**Global**, Security; kui neid veel pole) ning `DL_Isiklik_Opilased` ja `DL_Isiklik_Opetajad` (**Domain local**, Security). Liikmed (*Members → Add...*): `GG_Opilased` ← õpilased; `GG_Opetajad` ← õpetajad; `DL_Isiklik_Opilased` ← `GG_Opilased`; `DL_Isiklik_Opetajad` ← `GG_Opetajad`; `DL_Isiklik_Ketas` ← `DL_Isiklik_Opilased`, `DL_Isiklik_Opetajad`.
2. **Vana automaatkvoot maha:** `fsrm.msc` → *Quotas* → paremklikk `F:\Kasutajad` automaatkvoodil → **Delete**. Sama AD2-l (*Connect to Another Computer*).
3. **Kaustad:** AD1 `F:\Kasutajad` alla loo kaustad `Opilased` ja `Opetajad`.
4. **Juurkausta õigus (mõlemas serveris):** `F:\Kasutajad` → *Security → Advanced* → kirje `DL_Isiklik_Ketas` → *Edit* → eemalda linnuke **Create folders / append data** (jäävad Traverse, List folder, Read attributes) → OK.
5. **Alamkaustade õigused (AD1):** `Opilased` → *Security → Advanced → Add* → `DL_Isiklik_Opilased` → *Applies to*: **This folder only** → *Show advanced permissions*: samad õigused nagu juurkaustas (22.6, samm 4) → OK. Sama kaustal `Opetajad` rühmaga `DL_Isiklik_Opetajad`. SYSTEM, Administrators ja CREATOR OWNER päranduvad juurkaustast.
6. **Kvoodimallid (mõlemas serveris):** *Quota Templates* → *Create Quota Template*: `Opilane 100 MB` (100 MB, Hard) ja `Opetaja 200 MB` (200 MB, Hard).
7. **Automaatkvoodid (mõlemas serveris):** *Quotas → Create Quota* → `F:\Kasutajad\Opilased` → **Auto apply template...** → `Opilane 100 MB` → *Create*; sama `F:\Kasutajad\Opetajad` → `Opetaja 200 MB`. AD2-l tee see pärast seda, kui kaustad on sinna replikeerunud.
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

# 1) Mõlemas serveris: vana automaatkvoot maha, juurkausta õigus ilma Create folders'ita
Invoke-Command -ComputerName AD1, AD2 -ScriptBlock {
  Remove-FsrmAutoQuota -Path F:\Kasutajad -Confirm:$false -ErrorAction SilentlyContinue
  icacls F:\Kasutajad /remove:g "PERENIMI\DL_Isiklik_Ketas"
  icacls F:\Kasutajad /grant "PERENIMI\DL_Isiklik_Ketas:(RD,X,RA)"
}
# 2) AD1: alamkaustad ja nende õigused (replikeeruvad AD2-le)
New-Item F:\Kasutajad\Opilased, F:\Kasutajad\Opetajad -ItemType Directory -Force | Out-Null
icacls F:\Kasutajad\Opilased /grant "PERENIMI\DL_Isiklik_Opilased:(RD,AD,X,RA,REA,RC)"
icacls F:\Kasutajad\Opetajad /grant "PERENIMI\DL_Isiklik_Opetajad:(RD,AD,X,RA,REA,RC)"
# 3) Mõlemas serveris (AD2-l pärast replikatsiooni): mallid ja automaatkvoodid
Invoke-Command -ComputerName AD1, AD2 -ScriptBlock {
  New-FsrmQuotaTemplate -Name "Opilane 100 MB" -Size 100MB
  New-FsrmQuotaTemplate -Name "Opetaja 200 MB" -Size 200MB
  New-FsrmAutoQuota -Path F:\Kasutajad\Opilased -Template "Opilane 100 MB"
  New-FsrmAutoQuota -Path F:\Kasutajad\Opetajad -Template "Opetaja 200 MB"
}
```

OU nimes on täpitäht (`Õpilased`). Kui sinu OU on nimega `Opilased`, muuda `-SearchBase` vastavalt.

**Uus skript `Isiklik_Z.cmd`** (asendab 22.11 versiooni):

```bat
@echo off
rem Isiklik võrguketas Z: – õpilased 100 MB, õpetajad 200 MB (DFS)
set "JUUR=\\perenimi.local\Kasutajad"
set "ALAM=Opilased"
whoami /groups | find /i "DL_Isiklik_Opetajad" >nul && set "ALAM=Opetajad"
set "KAUST=%JUUR%\%ALAM%\%USERNAME%"
if not exist "%KAUST%\" mkdir "%KAUST%"
net use Z: /delete /y >nul 2>&1
net use Z: "%KAUST%" /persistent:no
```

`whoami /groups` näitab ka pesastatud rühmi, seega leiab skript rühma `DL_Isiklik_Opetajad` ka siis, kui kasutaja on sinna lisatud `GG_Opetajad` kaudu. Kui kasutaja on mõlemas rühmas, saab ta õpetaja kausta (200 MB).

**Kontroll:** logi sisse õpilasena – `Z:` maht on 100 MB ja kaust tekib `F:\Kasutajad\Opilased` alla; õpetajana – 200 MB ja `F:\Kasutajad\Opetajad` alla. Serverites: `Get-FsrmQuota -Path F:\Kasutajad\Opilased\*` ja `Get-FsrmQuota -Path F:\Kasutajad\Opetajad\*`. Õpilane ei näe kausta `Opetajad` sisu (ABE peidab kausta, millele tal õigust pole).

### 22.14 Tõrkeotsing

| Sümptom | Põhjus ja lahendus |
| --- | --- |
| `Z:` tekib alles \~5 minuti pärast | *Configure Logon Script Delay* puudub või arvuti pole pärast `Arvuti_Sisselogimine` loomist taaskäivitunud |
| `Z:` ei teki üldse | Kasutaja pole rühmas (või pole pärast lisamist uuesti sisse loginud); *Delegation* all puudub *Authenticated Users: Read*; GPO pole lingitud kasutaja OU-le |
| `\\perenimi.local\Kasutajad` ei avane | Nimeruumi pole või mõlemad juursihtmärgid on *Disabled*; kliendi DNS ei osuta DC-le. Kontroll: `Get-DfsnRootTarget -Path \\perenimi.local\Kasutajad`, kliendil `dfsutil diag viewdfspath \\perenimi.local\Kasutajad` |
| Skript käivitub, kuid kausta ei teki (*Access is denied*) | Juurkaustal puudub rühmale „Create folders / append data“ (22.6) või jagamisõigus |
| Kasutaja näeb teiste kaustu | Rühma õigus pole „This folder only“ või pärimine on sees; ABE väljas (jagamisel ja nimeruumis) |
| `Z:` maht pole 100 MB | Automaatkvoot puudub või on vale teega (peab olema `F:\Kasutajad`). Loo see 22.7 järgi – automaatkvoot rakendub ka olemasolevatele alamkaustadele. Kontroll: `Get-FsrmAutoQuota` |
| Fail ei jõua AD2-le | Esialgne sünkroniseerimine pole lõppenud (AD2 logis sündmus 4104 puudub) või replikatsioonirühm on vale; `Update-DfsrConfigurationFromAD -ComputerName AD1, AD2`, olek: `Get-DfsrState -ComputerName AD2` |
| Pärast AD2-le ümberlülitamist kvoot ei kehti | Automaatkvoot tehti ainult AD1-le – FSRM-i seaded ei replikeeru (22.7) |
| Skript ei käivitu üldse | Fail pole GPO *Logon* kaustas või pole *Add...* kaudu registreeritud; vaata kliendil `gpresult /h C:\gp.html` → *Scripts* |

**Kontrollküsimused:** miks kasutatakse siin skripti, mitte ainult GPP *Drive Maps*-i? Miks on AD2 nimeruumi sihtmärk välja lülitatud, kuigi andmed replikeeruvad? Miks tuleb FSRM-i automaatkvoot teha mõlemasse serverisse? Mis tagab, et kasutaja ei näe teiste kaustu?

---

[← 21. WiFi ja 802.1X: NPS ja RADIUS](21-wifi-8021x-nps.md) · [Sisukord](../README.md) · [Osa II allikad →](22-osa-2-allikad.md)
