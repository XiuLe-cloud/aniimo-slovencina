# ANIIMO CZ/SK od Xiu_Le

Bezplatný **neoficiálny komunitný preklad** ANIIMO do slovenčiny a češtiny.
Projekt nie je oficiálnou lokalizáciou vývojárov ani vydavateľa a nevystupuje v ich mene. Názov ANIIMO, herný obsah a značky patria príslušným vlastníkom. Toto vyhlásenie nepredstavuje potvrdenie ich schválenia projektu ani otvorenú licenciu k herným assetom.

## Tím slovenského prekladu

- [Xiu_Le](https://github.com/XiuLe-cloud) – správca projektu a prekladateľ
- [Scarrss](https://github.com/Scarrss) – prekladateľka a korektorka slovenčiny

## Slovenčina pre build 4263658

### Installer 1.5 s online aktualizáciami pre build 4263658

Ak používaš starší Installer 1.5, stiahni si raz [opravený Installer 1.5](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/download/sk-0.13-test.2-build-4263658/ANIIMO-SK-Installer-1.5-online-4263658.exe). Obsahuje SK 0.13-test.2. V časti aktualizácií vyber **Skontrolovať aktualizácie** a pri novšej verzii **Stiahnuť a nainštalovať SK**. Platí pre rad SK 0.13-test a build 4263658. EXE nemá podpis Windows. [SHA-256 pre 1.5](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/download/sk-0.13-test.2-build-4263658/SHA256-Installer-1.5.txt)

### Installer 2.0 TEST

**[Stiahnuť Installer 2.0 TEST](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/download/sk-0.13-test.2-build-4263658/SK-Installer-2.0-TEST.exe)** · [SK 0.13-test.3 a kontrolné súčty](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/tag/sk-0.13-test.3-build-4263658)

1. Ukonči ANIIMO aj Steam. Spusti EXE vo Windows a vyber priečinok hry.
2. Klikni na **Skontrolovať aktualizácie**. Inštalátor vyhľadá podpísaný balík pre tvoj build.
3. Po overení vyber **Nainštalovať SK**. Ak online kontrola zlyhá, stiahni [UPDATE.zip](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/download/sk-0.13-test.3-build-4263658/ANIIMO-SK-0.13-test.3-build-4263658-UPDATE.zip) a zvoľ **Otvoriť UPDATE.zip**. Balík nerozbaľuj.
4. Na návrat k originálu pred aktualizáciou hry zvoľ **Obnoviť angličtinu**. Ak sa zápis prerušil, použi **Obnoviť transakciu**.

Preklad je čiastočný. SK 0.13-test.3 prináša 1 166 zmien oproti test.2 vďaka práci Scarrss. V pôvodnom Installeri 2.0 TEST alebo 1.5 Online zvoľ **Skontrolovať aktualizácie**. EXE nemá podpis Windows Authenticode. Podpis aktualizačného ZIP kontroluje inštalátor. [Ďalšie vydania a podporované buildy](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/)

## Staršie vydania a čeština

Nasledujúci návod platí pre Installer 1.5 a starší build 3746914. Pre build 4263658 použi slovenský inštalátor uvedený vyššie.

<details>
<summary>Archív inštalácie CZ/SK pre build 3746914</summary>

### Čo stiahnuť

**[Stiahnuť Installer 1.5 – čeština aj slovenčina](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/download/installer-1.5-build-3746914-test.1/ANIIMO-Localization-Installer-1.5.exe)**

[Vydanie, voliteľný aktualizačný ZIP a SHA-256](https://github.com/XiuLe-cloud/aniimo-slovencina/releases/tag/installer-1.5-build-3746914-test.1)

Na prvú inštaláciu stačí **jeden EXE**. Oba preklady sú pribalené; netreba samostatný jazykový ZIP, Python, prekladový model, Git, účet GitHub ani sťahovať „Source code“. Preklad je bezplatný.

| Súčasť | Verzia |
|---|---|
| Installer | 1.5 s podpísanými online a lokálnymi aktualizáciami |
| Slovenčina | 0.11-test.1 (pribalená aj online) |
| Čeština | 0.05-test.1 (pribalená aj online) |
| Podporovaný build ANIIMO | **3746914** (číslo hry, nie Steam build ID) |
| Záznamy každého jazyka | 112 418 jedinečných ID |
| Stav vydania | Verejná komunitná testovacia verzia |

**Nový build 3746914:** stiahni nový EXE. Obsahuje aktuálnu češtinu aj slovenčinu a zachováva opravu spúšťania premenovaného EXE. Starší EXE pre 3743667 tento build nepodporuje.

## Požiadavky a inštalácia

Windows s Windows PowerShell 5.1, .NET Framework 4.x a Microsoft Edge; nainštalovaná podporovaná verzia ANIIMO cez Steam. Inštalátor používa Edge na zobrazenie rozhrania. Tieto komponenty sú bežne súčasťou Windows; neinštaluj ich z neznámych zdrojov.

1. Stiahni vyššie uvedený EXE z tohto vydania.
2. Ukonči ANIIMO a Steam; inštalátor chráni súbory pred súbežnou aktualizáciou. Ponúka aj korektné ukončenie Steamu po potvrdení.
3. Spusť EXE, vyber **Slovenčina** alebo **Čeština**.
4. Skontroluj skutočný priečinok hry. Ak ho automaticky nenájde, vyber priečinok obsahujúci `Aniimo.exe`, napríklad v Steam knižnici na inom disku.
5. Použi **Znova overiť** a potvrď inštaláciu pribaleného jazyka. Pre online balík použi Aktualizácie a možnosti, skontroluj aktualizácie a potvrď stiahnutie a inštaláciu.
6. Po úspešnom dokončení spusti Steam a ANIIMO. V nastavení hry ponechaj **English**.

Installer obsahuje aktuálne oba jazyky a nevyžaduje vývojový priečinok autora. Lokálne zostaví jazykové Lua archívy z overených herných dát používateľa. Pri inom builde alebo neznámych súboroch inštaláciu odmietne; kontroly neobchádzaj.

## Prepnutie jazyka a obnovenie angličtiny

V rovnakom programe vyber druhý jazyk a vykonaj inštaláciu pribaleného balíka. **Obnoviť angličtinu / Restore English** obnoví všetkých 10 sledovaných originálov vrátane fontov. Nejde o zálohu uložených pozícií ani celej hry.

EN zálohy a stav transakcií sú v `%LOCALAPPDATA%\AniimoInstaller15\instances`. Nemaž ich. Pri hlásení **Pending transaction — recover first** použi **Obnoviť prerušenú transakciu**, potom **Znova overiť**. Pri nezhode buildu alebo chýbajúcej zálohe zastav a nahlás chybu; nemaž ručne `pending.json`.

Cesta `C:\Users\…\AppData\Local\AniimoInstaller15\app` v hlásení je pracovná cache programu, nie cieľová cesta hry. Hra môže byť na D: alebo inom disku.

## Budúce aktualizácie bez nového EXE

Pre kompatibilný balík podporovaného buildu: **Aktualizácie a možnosti → Vybrať aktualizačný ZIP → Nainštalovať overenú aktualizáciu**. Program overí podpis, SHA-256, jazyk a build a pred zápisom zobrazí cieľ. ZIP nerozbaľuj do hry.

CS a SK aktualizačné ZIPy sú voliteľné. Najnovšie jazykové vydanie môže obsahovať novšie opravy než preklady pribalené v EXE. Installer ich vie stiahnuť z overených kanálov pre build 3746914; kontroluje digitálny podpis, SHA-256, jazyk a kompatibilitu. Na prechod zo staršieho buildu si **jednorazovo stiahni nový EXE**. Starý EXE sa sám neaktualizuje. Ďalšie kompatibilné jazykové opravy pre podporovaný build nevyžadujú nový EXE. Zmenu buildu hry treba znovu overiť. ZIP nerozbaľuj do hry.

Starý `version.json` ostáva historickým kanálom Installeru 1.4.1. Nie je aktualizátorom tohto vydania. Staršie inštalátory sa samy nezmenia na 1.5.

## Kvalita a testovanie

Základ prekladov vznikol pomocou AI/strojového prekladu, nasledujú priebežné opravy podľa EN originálu a herného kontextu. Úplná ľudská revízia všetkých textov nie je dokončená. Nejde o profesionálny ani oficiálny preklad; dabing sa nemení.

- Nový build má 112 418 ID: oproti buildu 3743667 nepribudli, nezmenili sa ani neubudli žiadne EN texty. Pre oba jazyky boli prispôsobené archívy a kompatibilita.
- Existujúce opravy nezmenených textov zostali zachované. Staré korpusy a referencie zostávajú archivované.
- 13 izolovaných integračných kontrol PASS: oba jazyky, inštalácia, reinštalácia, obnova EN, rollback a podpis. Vizuálne overenie v hre ešte neprebehlo. Výsledky reálneho online sťahovania sú v reporte vydania.
- Úplná ručná revízia všetkých starších textov pokračuje.

## Obsah a kontrolné súčty

EXE nie je podpísané certifikátom Windows. SHA-256 nájdeš v `SHA256SUMS.txt`; napríklad `Get-FileHash .\ANIIMO-Localization-Installer-1.5.exe -Algorithm SHA256`.

Úplný pôvodný `LuaScripts.xdf` nie je pribalený; jazykový archív vzniká lokálne. Balíky však obsahujú štyri upravené fontové herné assety pre diakritiku, preto nejde o distribúciu výhradne vlastných textov. Úvodná obrazovka a upozornenie zostávajú pôvodné; nápis autora sa nepridáva. Práva k pôvodnému hernému obsahu zostávajú jeho vlastníkom.

## Priečinky prekladov a vývoj

- [`languages/cs`](languages/cs): české texty, manifest a poznámky.
- [`languages/sk`](languages/sk): slovenské texty, manifest a poznámky.
- [`docs/INSTALLER-1.5.md`](docs/INSTALLER-1.5.md): stručný návod a riešenie chýb.
- [`qa/RELEASE_1.5_3746914.md`](qa/RELEASE_1.5_3746914.md): overenie aktuálneho vydania.

Staršie zdroje v `installer/`, `package/` a pôvodné build skripty dokumentujú staršie vydania; nie sú návodom na zostavenie nového EXE 1.5. Autoritatívny binárny súbor tohto vydania je v Releases. Exporty JSON sa ručne do hry nekopírujú.

</details>

## Hlásenie chýb

[GitHub Issues](https://github.com/XiuLe-cloud/aniimo-slovencina/issues) alebo [Discord Aniimo CZ/SK](https://discord.gg/ygN2cWJmRW). Uveď jazyk, verziu prekladu, build hry, obrazovku/úlohu a screenshot. Nezverejňuj osobné údaje, prihlasovacie údaje ani celé herné archívy.
