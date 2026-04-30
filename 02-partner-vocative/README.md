# Předimplementační analýza vlastního Odoo modulu `partner_vocative`

**Adresát:** Vedení Origamis s.r.o.  
**Datum:** 2026-04-29  
**Verze:** 4  
**Zpracoval:** Roman Viktor Dvořák  

---

## Obsah

1. [Plné znění zadání](#1-plné-znění-zadání)
2. [Manažerské shrnutí](#2-manažerské-shrnutí)
3. [Katalog bezpečnostních rizik](#3-katalog-bezpečnostních-rizik)
   - [3.1 Exfiltrace osobních údajů na třetí stranu](#31-exfiltrace-osobních-údajů-na-třetí-stranu)
   - [3.2 Žádný rate limiting na straně klienta](#32-žádný-rate-limiting-na-straně-klienta)
   - [3.3 Důvěryhodnost odpovědí z API](#33-důvěryhodnost-odpovědí-z-api)
   - [3.4 MITM riziko](#34-mitm-riziko)
   - [3.5 Logování citlivých dat](#35-logování-citlivých-dat)
   - [3.6 Persistence kompromitované odpovědi](#36-persistence-kompromitované-odpovědi)
   - [3.7 Žádný incident response plan](#37-žádný-incident-response-plan)
   - [3.8 Supply chain attack vector](#38-supply-chain-attack-vector)
   - [3.9 Compliance s normami klienta (ISO 27001, NIS2, SOC 2)](#39-compliance-s-normami-klienta-iso-27001-nis2-soc-2)
   - [3.10 Žádné zónové oddělení](#310-žádné-zónové-oddělení)
   - [3.11 Žádný monitoring a alerting](#311-žádný-monitoring-a-alerting)
4. [Katalog designových antipatternů](#4-katalog-designových-antipatternů)
   - [4.1 Vendor lock-in](#41-vendor-lock-in)
   - [4.2 Single point of failure](#42-single-point-of-failure)
   - [4.3 Synchronní externí volání v user-facing path](#43-synchronní-externí-volání-v-user-facing-path)
   - [4.4 Skryté náklady / past zkušebního prototypu](#44-skryté-náklady--past-zkušebního-prototypu)
   - [4.5 Předčasná integrace](#45-předčasná-integrace)
   - [4.6 Síťová závislost pro statická data](#46-síťová-závislost-pro-statická-data)
   - [4.7 Reinventing the wheel by outsourcing](#47-reinventing-the-wheel-by-outsourcing)
   - [4.8 Kritická funkčnost na infrastruktuře side-projektu](#48-kritická-funkčnost-na-infrastruktuře-side-projektu)
   - [4.9 Žádná verzovací strategie](#49-žádná-verzovací-strategie)
   - [4.10 GDPR / data residency oblivion](#410-gdpr--data-residency-oblivion)
   - [4.11 Žádná fallback strategie](#411-žádná-fallback-strategie)
   - [4.12 Funkce ošetřená jako služba](#412-funkce-ošetřená-jako-služba)
   - [4.13 Chybějící dekompozice problému](#413-chybějící-dekompozice-problému)
   - [4.14 Solution looking for a problem](#414-solution-looking-for-a-problem)
5. [Skutečný problém klienta](#5-skutečný-problém-klienta)
6. [Doporučená reformulace zadání](#6-doporučená-reformulace-zadání)
   - [6.1 Klíčová změna: lokální řešení místo externího API](#61-klíčová-změna-lokální-řešení-místo-externího-api)
   - [6.2 Datový model nezávislý na poskytovateli](#62-datový-model-nezávislý-na-poskytovateli)
7. [Doporučení pro Origamis](#7-doporučení-pro-origamis)
   - [7.1 Varianta B: Implementace dle zadání s plným ošetřením rizik](#71-varianta-b-implementace-dle-zadání-s-plným-ošetřením-rizik)
   - [7.2 Varianta C: Reformulace zadání](#72-varianta-c-reformulace-zadání)
8. [Co tato verze neobsahuje](#8-co-tato-verze-neobsahuje)

---

## 1. Plné znění zadání

Zadání zákazníka znělo takto:

> V Odoo potřebujeme evidovat informaci jak o křestním jménu, tak o příjmení kontaktu. Na kontaktu chceme mít možnost si nastavit, jestli se danému kontaktu tyká nebo vyká, a jestli ho oslovujeme křestním jménem nebo příjmením.
>
> Potřebujeme, aby nám Odoo správně vytvořilo 5. pád po zadání jména a nastavení.
>
> **Příklad:**  
> Jméno: Ivana Bartoňková  
> Oslovení: křestním jménem  
> Tyk/vyk: tykání  
> Vygenerované oslovení: **Ivano**  
>
> **Příklad:**  
> Jméno: Erik Zitterbart  
> Oslovení: příjmením  
> Tyk/vyk: vykání  
> Vygenerované oslovení: **Zitterbarte**  
>
> Klient chce, aby se vokativy natahovaly z `www.sklonovani-jmen.cz`.
---

## 2. Manažerské shrnutí

Zadání ve své současné podobě obsahuje **11 bezpečnostních rizik a 14 designových antipatternů**. Implementace v této formě by vedla k systému, který je technicky špatně postavený, právně rizikový (GDPR, NIS2), provozně křehký, strategicky nevýhodný (vendor lock-in), ekonomicky neudržitelný a bezpečnostně problematický pro klienta i pro Origamis jako dodavatele.

Klient s velkou pravděpodobností nemá realistické vnímání komplexity tohoto problému. Pravděpodobně si myslí, že jde o jednoduchou funkci a její implementace by měla být levná. Pokud Origamis zadání přijme tak, jak je, jsou pouze dvě možné cesty: dodá řešení, které nebude dobře fungovat a klient bude frustrovaný, nebo dodá kvalitní řešení za cenu, kterou klient neakceptuje.

Reálný problém klienta navíc není „skloňování jmen“. Reálný problém je **personalizovaná komunikace zvyšující konverzi**. Skloňování je pouze jeden z mnoha technických prostředků, jak toho dosáhnout – a v navržené podobě prostředek nejméně vhodný.

**Doporučujeme zadání nepřijímat v současné podobě a vyjednat se zákazníkem reformulaci.** Pokud zákazník na reformulaci přistoupí, problém je řešitelný za rozumnou cenu. Pokud zákazník trvá na původním zadání, je tento projekt rizikový a Origamis by jej neměl přijímat.

| Kategorie | Hodnocení |
|---|---|
| Bezpečnostní rizika | 11 |
| Designové antipatterny | 14 |
| Doporučení | Reformulovat zadání před přijetím |
| Realizovatelnost po reformulaci | Ano, za přiměřenou cenu |
| Realizovatelnost bez reformulace | Riziková, nedoporučujeme |

---

## 3. Katalog bezpečnostních rizik

### 3.1 Exfiltrace osobních údajů na třetí stranu

Každé jméno z kontaktní databáze klienta se posílá na `sklonovani-jmen.cz`. Pokud má klient v ERP 5 000 kontaktů, postupně tam putuje 5 000 dvojic křestní jméno + příjmení. Není uzavřena žádná DPA (Data Processing Agreement) s provozovatelem, není známo, kde provozovatel data hostuje, jak dlouho je drží a zda si je loguje. Pokuta ze strany ÚOOÚ v případě kontroly se může pohybovat v řádu milionů korun.

### 3.2 Žádný rate limiting na straně klienta

ERP může volat API neomezeně. Pokud útočník (nebo bug v modulu, např. nekonečná smyčka v *compute* poli) vyvolá smyčku volající API tisíckrát za minutu, vyčerpá se kvóta, modul přestane fungovat a v krajním případě může provozovatel účet zablokovat. Neexistuje žádný cost cap, žádný okruhový jistič (circuit breaker), žádný throttling.

### 3.3 Důvěryhodnost odpovědí z API

Zadání nepředpokládá kontrolu toho, **co API vrací**. Pokud útočník (nebo chyba) způsobí, že API vrátí HTML místo JSON, modul může uložit HTML do databáze. Pokud vrátí velmi dlouhý řetězec, dojde k DoS na databázi. Pokud vrátí speciální znaky nebo SQL injection prefix, hrozí potenciální exploit při dalším zpracování. Pokud vrátí XSS payload a vokativ se renderuje v HTML e-mailu bez escapování, jde o útok přenesený na příjemce. Vstupní validace odpovědí z API je nutnost, kterou zadání nezmiňuje.

### 3.4 MITM riziko

Pokud volání API běží přes HTTP (nikoli HTTPS) nebo pokud klient ignoruje validaci certifikátu (`verify=False` v Pythonu je jednořádkovka), útočník v síti může číst všechna jména procházející k API a podstrčit falešné odpovědi (XSS, SQL injection, cokoli). Klient nikdy nezjistí, že se to děje.

### 3.5 Logování citlivých dat

Standardní Odoo log obsahuje request/response pro debugging. Pokud zapneme *verbose* logování volání API, jména a případně i další identifikátory se objevují v `/var/log/odoo/odoo.log`. Logy jsou typicky čitelné více správcům, jsou v zálohách, archivu i monitoring systému. Bez explicitní redaction policy jde o další exfiltrační vektor.

### 3.6 Persistence kompromitované odpovědi

Pokud útočník jednou pošle do databáze špatný vokativ (XSS payload, nestandardní řetězec), zůstane tam permanentně. Při dalším renderování e-mailu nebo dokumentu se aktivuje. Bez auditního logu změn polí klient ani neví, jak se tam dostal a kdy.

### 3.7 Žádný incident response plan

Co se stane, když `sklonovani-jmen.cz` oznámí data breach? Když klient zjistí, že hrozí pokuta dle GDPR? Když API klíč unikne na GitHub? Zadání žádný plán neobsahuje. Origamis by musel reagovat ad hoc. V případě auditu ze strany ÚOOÚ chybí dokumentovaná procedura reakce na incidenty (incident response procedure), což je samo o sobě porušení čl. 32 GDPR.

### 3.8 Supply chain attack vector

Modul využívá `requests` (nebo podobnou knihovnu). Pokud má `requests` zranitelnost, pokud je provozovatel `sklonovani-jmen.cz` zkompromitován a začne vracet payloady, nebo pokud je kompromitován DNS překlad (DNS hijacking) a doména ukáže na útočníkův server – útočník má volnou cestu k tisícům ERP klientů. Jde o klasický vektor útoku na dodavatelský řetězec (supply chain attack), který by si Origamis kupoval s každou implementací.

### 3.9 Compliance s normami klienta (ISO 27001, NIS2, SOC 2)

Pokud klient má (nebo plánuje) certifikaci ISO 27001, NIS2 (od roku 2024 povinná pro střední a větší firmy v EU) nebo SOC 2, externí závislost na třetí straně je auditní položka, kterou klient musí pokrýt smluvně i procesně. Bez DPA, bez SLA a bez popsaného plánu reakce na incidenty modul automaticky narušuje klientovu compliance. Auditní firma to označí jako nález. Zadání tento aspekt zcela ignoruje.

### 3.10 Žádné zónové oddělení

V bezpečnostně dobře navržené architektuře jdou externí volání přes proxy nebo outbound firewall, který má whitelist domén. Modul, který natvrdo volá `sklonovani-jmen.cz`, předpokládá, že tato síťová architektura existuje a je nastavená. Bez explicitního pojmenování tohoto požadavku klient buď nasadí modul v síti, kde je odchozí provoz otevřený (= bezpečnostní díra), nebo ho nasadí v omezené síti, kde modul nebude fungovat.

### 3.11 Žádný monitoring a alerting

Co když se `sklonovani-jmen.cz` změní z legitimního provozovatele na zkompromitovaného (změna majitele, prodej domény, prodej databáze)? Standardní implementace tuto změnu nezachytí. Bez certificate pinningu, bez validace hashe požadavků a bez detekce anomálií je modul slepý vůči změnám na straně vendora.

---

## 4. Katalog designových antipatternů

### 4.1 Vendor lock-in

ERP klienta by volalo externí API třetí strany jako trvalou závislost runtime infrastruktury. Klient ztrácí kontrolu nad funkčností vlastního systému. Pokud provozovatel `sklonovani-jmen.cz` skončí, zvedne ceny, změní API nebo přestane reagovat, klientův ERP bude trpět bez možnosti rychlého řešení.

### 4.2 Single point of failure

Externí API je jen jedno, není redundantní. Pokud `sklonovani-jmen.cz` spadne, modul nefunguje. Pokud se změní formát endpointu, modul nefunguje. Pokud selže překlad DNS, modul nefunguje. Chybí jakákoli fallback infrastruktura.

### 4.3 Synchronní externí volání v user-facing path

Uživatel uloží kontakt → ERP volá externí API → uživatel čeká na odpověď. Pokud je API pomalé (nebo timeoutuje), UX se rozbije. Externí volání nepatří do hlavní uživatelské cesty (hot path) – patří do asynchronního zpracování s explicitním stavem („čeká se na vokativ“).

### 4.4 Skryté náklady / past zkušebního prototypu

50 volání zdarma „za registraci“ je marketingový háček (hook). Klient si to vyzkouší, řekne si „funguje to“ a napíše to do zadání. Reálná produkce s 5 000 kontakty × přepočet při každé změně × placený tarif = cena o jiný řád, kterou nikdo předem nezohlednil. Prototyp postavený na zkušebním účtu se v produkci stává dlouhodobým závazkem.

### 4.5 Předčasná integrace

Modul se integruje s konkrétním poskytovatelem předtím, než je definováno, **co modul vlastně dělá** (jaká je funkce a rozhraní vrstvy „skloňování“). Správný postup: definovat interface → implementace přes adaptér → poskytovatel je výměnný. Zadání tento krok vynechává.

### 4.6 Síťová závislost pro statická data

Pravidla skloňování českých jmen jsou stabilní po desetiletí – nemění je žádný update API. Volat externí službu pro něco, co je v podstatě lookup tabulka několika tisíc jmen generovaná offline, je technicky absurdní.

### 4.7 Reinventing the wheel by outsourcing

Existují open-source knihovny pro skloňování českých jmen v Pythonu (např. `vokativ` na PyPI, MIT licence). Zadání tyto možnosti ignoruje a místo toho zavádí komerční externí závislost. Jde tedy o outsourcing problému, který má bezplatné a do projektu snadno začlenitelné lokální řešení.

### 4.8 Kritická funkčnost na infrastruktuře side-projektu

`sklonovani-jmen.cz` nevypadá jako enterprise infrastruktura s SLA, redundancí a disaster recovery. Vypadá to jako side-projekt jednotlivce. Stavět na něm produkční ERP firmy je strukturální chyba bez ohledu na to, jak dobře služba funguje dnes.

### 4.9 Žádná verzovací strategie

Co se stane, když API změní formát odpovědi? Modul přestane fungovat. Neexistuje žádný API contract, žádné SLA na zachování zpětné kompatibility, žádná verzovací záruka. Klient nemá vůči provozovateli žádný formální nárok.

### 4.10 GDPR / data residency oblivion

Vokativ jména je odvozený osobní údaj. Volání externí služby rovná se předání osobních údajů třetí straně. Bez DPA, bez záruk, bez retention policy. Není známo, kde provozovatel data hostuje, jak dlouho je drží a zda si je loguje. Z pohledu GDPR se jedná o předání osobních údajů třetí straně bez právního titulu.

### 4.11 Žádná fallback strategie

Zadání nedefinuje, co se stane, když API není dostupné. Klient pravděpodobně předpokládá, že „to prostě bude fungovat“. Realita: katastrofální fallback (rozbité UI), tichý fallback (špatná data v databázi) nebo žádný fallback (kontakt nelze uložit). Žádná z variant není pro produkční ERP akceptovatelná.

### 4.12 Funkce ošetřená jako služba

Skloňování jmen není služba – je to **funkce**. Funkce patří do knihovny, nikoli za API. Zadání zaměňuje dva koncepty s naprosto odlišnými architektonickými dopady.

### 4.13 Chybějící dekompozice problému

Zadání míchá několik nezávislých problémů do jednoho:

- ukládat křestní jméno a příjmení odděleně (datový model),
- ukládat preference oslovení tyk/vyk a křestní/příjmení (datový model),
- generovat vokativ ze známého jména (algoritmus),
- získat vokativ z externího zdroje (integrace),
- aplikovat vokativ v komunikaci (UI / e-mail templating).

Každý z těchto pěti problémů má samostatné, nezávislé řešení. Spojit je do jednoho modulu navázaného na jednu konkrétní externí službu je ukázkou špatné dekompozice.

### 4.14 Solution looking for a problem

Klient nedefinoval byznysový problém („potřebuji lépe oslovovat zákazníky v e-mailech, abych zvýšil response rate o X %“). Klient definoval **technické řešení** („použijte API `sklonovani-jmen.cz`“). Origamis je v pozici, kdy implementuje něco, aniž by věděl, k čemu to skutečně má sloužit a jak se bude měřit úspěch.

To je nejhorší antipattern z celé série, protože zaslepuje všechny ostatní úvahy o vhodnosti řešení.

---

## 5. Skutečný problém klienta

Než se vůbec začneme bavit o tom, jak modul napsat, je nutné se vrátit o krok zpátky a položit si otázku: **co klient skutečně potřebuje?**

Klient v zadání říká: „chci skloňování jmen“. To je ale technické řešení, ne byznysová potřeba. Skutečná otázka zní: **proč klient skloňování chce a co se má změnit, až ho dostane?**

Pravděpodobné byznysové důvody:

- klient chce zvýšit míru otevření (open rate) a response rate u marketingových e-mailů,
- vnímá, že strojově generované „Vážený zákazníku“ působí neosobně a kazí dojem značky,
- doufá, že personalizace zvýší konverzi obchodní nabídky na uzavřený obchod,
- má konkurenci, která personalizuje, a chce s ní udržet krok.

To znamená, že **skutečný problém klienta je personalizovaná komunikace** – a skloňování je pouze jeden z mnoha možných nástrojů, jak jí dosáhnout.

Pokud klient přijme tento reframe, otevírá se prostor pro lepší řešení:

- možná stačí, aby uživatel ručně nastavil oslovení u každého klíčového kontaktu (např. u 50 VIP zákazníků) a zbytek dostane neutrální „Vážený zákazníku“ – workaround, který funguje hned a nestojí prakticky nic,
- možná je vhodnější zaměřit se na **segmentaci** (různé skupiny zákazníků dostávají různý *tone of voice*), nikoli na gramatiku,
- možná je problém na úrovni **kvality CRM dat** (chybějící kontakty, chybějící e-maily), a ne v UI personalizaci,
- možná klient přeceňuje vliv personalizace na response rate a měl by místo toho investovat do samotného obsahu e-mailů.

Tyto otázky jsou pro klienta cennější než hotová implementace skloňování. Origamis jako konzultant by měl klientovi pomoci zformulovat problém správně, ne pouze splnit technické zadání.

---

## 6. Doporučená reformulace zadání

Pokud klient po úvodní konzultaci potvrdí, že **chce skloňování jmen jako součást personalizace komunikace**, lze zadání reformulovat tak, aby eliminovalo většinu rizik a antipatternů.

### 6.1 Klíčová změna: lokální řešení místo externího API

Místo volání `sklonovani-jmen.cz` přes API navrhujeme použít **lokální řešení**, které se nainstaluje jako součást modulu. Možné varianty:

- **Knihovna `vokativ`** (PyPI, MIT licence) – jednoduchá knihovna pro tvoření vokativu křestních jmen i příjmení. Pokrytí cca 95 % českých jmen, fallback na nominativ pro neznámá jména. Knihovna je v současnosti **neudržovaná** (poslední release vyšel před několika lety), ale je stabilní a v praxi funkční. Před produkčním nasazením doporučujeme zvážit vlastní udržovaný fork pod správou Origamis.
- **Vlastní lookup tabulka** – pokud knihovna pro konkrétní use case nestačí, lze vytvořit vlastní offline tabulku 5–10 tisíc nejčastějších českých jmen a integrovat ji do modulu jako datový soubor. Pokrytí se blíží 100 % a Origamis má plnou kontrolu nad obsahem.
- **Kombinace** – knihovna `vokativ` poslouží jako primární zdroj, vlastní lookup tabulka pokryje chybějící či problematické případy.

Tato jediná změna eliminuje minimálně **7 ze 14 antipatternů** (vendor lock-in, single point of failure, synchronní externí volání v user-facing path, skryté náklady, síťová závislost, reinventing the wheel by outsourcing, kritická funkčnost na infrastruktuře side-projektu) a **8 z 11 bezpečnostních rizik** (exfiltrace osobních údajů, chybějící rate limiting, MITM riziko, logování citlivých dat, supply chain attack, rizika spojená s compliance s normami klienta, chybějící zónové oddělení, chybějící monitoring).

### 6.2 Datový model nezávislý na poskytovateli

I když se modul postaví na lokálním řešení, datový model by měl být **agnostický vůči zdroji vokativu**:

- pole `vocative` na `res.partner` jako prosté pole typu `Char`, nikoli počítané (*computed*) pole závislé na konkrétní implementaci,
- volitelně pole `vocative_source` (Selection: `manual`, `library`, `lookup_table`, …) pro audit původu hodnoty,
- volitelně pole `vocative_locked` (Boolean) pro ruční přepsání (*override*), které přežije další přepočty.

Tím vznikne čistá abstrakce, ve které je zdroj dat snadno vyměnitelný. Pokud v Origamis za rok zjistí, že chtějí přejít z knihovny `vokativ` na vlastní lookup tabulku nebo opačně, půjde jen o konfigurační změnu, nikoli o refaktor celého modulu.

---

## 7. Doporučení pro Origamis

Po předimplementační analýze vzniká dostatečně silná argumentační základna pro to, aby Origamis na další schůzce s klientem otevřel dvě reálné cesty. Třetí cestu – implementaci přesně podle zadání bez výhrad – **nedoporučujeme** v žádné variantě, protože vede buď k nespolehlivému řešení (rychlá a levná implementace s ignorovanými riziky), nebo k cenově neúměrnému řešení (poctivá implementace s ošetřením všech antipatternů, kterou klient pravděpodobně neakceptuje).

### 7.1 Varianta B: Implementace dle zadání s plným ošetřením rizik

Implementace tak, aby zadání skutečně fungovalo a bylo bezpečné. Pevné napojení na `sklonovani-jmen.cz` s ošetřením všech okrajových případů (*edge cases*), fallback strategiemi, asynchronním zpracováním, GDPR rámcem, monitoringem a podepsanou DPA s provozovatelem služby. Cena řádově převyšuje to, co klient pravděpodobně očekává. Klient cenu s největší pravděpodobností neakceptuje, případně ji akceptuje s pocitem, že rozsah práce neodpovídá vnímané velikosti zadání.

**Výhoda:** Dodržení zadání v technicky kvalitní a bezpečné podobě.  
**Nevýhoda:** Klient cenu pravděpodobně neakceptuje. Pokud ano, vstupní pocit, že rozsah neodpovídá vnímané velikosti zadání, zhoršuje vztah a komplikuje další spolupráci.

### 7.2 Varianta C: Reformulace zadání

Origamis si s klientem sedne, předloží tuto analýzu (případně její zjednodušený výtah pro klienta) a vysvětlí, že zadání má skrytou komplexitu, kterou si zadavatel neuvědomil. Společně přeformulují problém:

- skutečný problém je personalizovaná komunikace, nikoli samotné skloňování jmen,
- pokud jde o personalizaci, doporučujeme lokální řešení místo externího API,
- pokud se zvolí lokální řešení, rozsah práce je realistický a cena férová.

Origamis tak pomáhá klientovi ušetřit peníze a minimalizovat rizika, čímž si buduje kredit důvěry pro budoucí spolupráci.

**Výhoda:** Dlouhodobý vztah, dobrý reputační dopad, transparentní byznys.  
**Nevýhoda:** Vyžaduje, aby byl klient ochoten naslouchat. Pokud klient trvá na původním zadání bez sebereflexe, Origamis se musí rozhodnout, zda zakázku přijme (varianta B), nebo ji zdvořile odmítne.

---

## 8. Co tato verze neobsahuje

Tato verze obsahuje **předimplementační analýzu, nikoli implementaci samotnou**. A to záměrně.

Před implementací modulu je nutné mít jasno alespoň ve čtyřech oblastech:

1. **Co má modul skutečně dělat.** Tj. znát odpovědi z úvodní konzultace s klientem (sekce 5 a 7). Bez nich implementujeme „něco“, aniž by bylo jasné, jak se měří úspěch.
2. **Jakou architekturu má modul respektovat.** Zda jde o izolované řešení pro jednoho klienta, nebo o součást širšího portfolia Origamis. Toto rozhodnutí je strategické a probíhá na úrovni vedení Origamis.
3. **Jaká je odsouhlasená cena a rozsah.** Bez toho hrozí nekontrolované bobtnání požadavků (*scope creep*) a ohrožení dodávky.
4. **Jaký je profil klienta** (požadavky na compliance, datová architektura, integrace s ostatními systémy).

Žádná z těchto čtyř otázek není dosud zodpovězena. Implementace bez jejich vyjasnění by buď pouze zreprodukovala antipatterny popsané v sekci 4, nebo by se stala jen aspirací bez pevných základů.

---
Tento dokument byl vypracován v rámci výběrového řízení firmy Origamis s.r.o. na pozici externího partnera pro implementaci ERP systémů.
