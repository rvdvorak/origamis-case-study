# Audit kvality Odoo modulu `sale_product_image`

**Předmět:** Externí Odoo modul `sale_product_image` v18.0.1.0.1 od Cybrosys Technologies  
**Adresát:** Vedení Origamis s.r.o.  
**Datum:** 2026-04-29  
**Verze auditu:** 9  
**Zpracoval:** Roman Viktor Dvořák  

---

## Obsah

1. [Manažerské shrnutí](#1-manažerské-shrnutí)
   - [1.1 Velikost a struktura modulu](#11-velikost-a-struktura-modulu)
   - [1.2 Licenční dopad](#12-licenční-dopad)
2. [Metodika](#2-metodika)
   - [2.1 Lokální vývojové prostředí](#21-lokální-vývojové-prostředí)
   - [2.2 Reprodukční postupy](#22-reprodukční-postupy)
   - [2.3 Metodologická poznámka — rozlišení Run Manually vs. cron worker](#23-metodologická-poznámka--rozlišení-run-manually-vs-cron-worker)
   - [2.4 Co tento audit neobsahuje](#24-co-tento-audit-neobsahuje)
3. [Ověřené nálezy](#3-ověřené-nálezy)
   - [3.1 Generování PDF reportu selhává v Odoo cron workeru](#31-generování-pdf-reportu-selhává-v-odoo-cron-workeru)
   - [3.2 Modul není připraven na lokalizaci](#32-modul-není-připraven-na-lokalizaci)
   - [3.3 Nekonzistentní cesta k obrázku produktu mezi UI a reportem](#33-nekonzistentní-cesta-k-obrázku-produktu-mezi-ui-a-reportem)
   - [3.4 Velikost obrázků v PDF reportu](#34-velikost-obrázků-v-pdf-reportu)
   - [3.5 UI nereaguje na změnu nastavení do refreshe](#35-ui-nereaguje-na-změnu-nastavení-do-refreshe)
4. [Bezpečnostní posouzení](#4-bezpečnostní-posouzení)
   - [4.1 Rozsah posouzení](#41-rozsah-posouzení)
   - [4.2 Provedené kontroly a výsledky](#42-provedené-kontroly-a-výsledky)
   - [4.3 Co toto posouzení neobsahuje](#43-co-toto-posouzení-neobsahuje)
5. [Indikátory zralosti dodavatele](#5-indikátory-zralosti-dodavatele)
6. [Životní cyklus a perspektiva migrace na novou verzi Odoo](#6-životní-cyklus-a-perspektiva-migrace-na-novou-verzi-odoo)
   - [6.1 Cybrosys release cyklus](#61-cybrosys-release-cyklus)
   - [6.2 Praktický dopad pro klienta](#62-praktický-dopad-pro-klienta)
   - [6.3 Doporučení](#63-doporučení)
7. [Závěr](#7-závěr)

---

## 1. Manažerské shrnutí

Modul `sale_product_image` přidává obrázky produktů do řádků prodejních objednávek a do PDF reportů. V interaktivním provozu, kdy uživatel kliká v prohlížeči, modul funguje a splňuje deklarovanou funkcionalitu.

Audit identifikoval **pět nálezů potvrzených reprodukcí**, z nichž jeden má charakter **blokujícího problému pro automatizovaná nasazení**: PDF report selhává při každém běhu přes Odoo cron worker (background scheduler). Tento problém byl deterministicky reprodukován šesti po sobě jdoucími automatickými spuštěními v rozsahu pěti minut, kdy 100 % pokusů skončilo identickou chybou. Pro klienty plánující automatizovanou generaci reportů (denní e-mailové výpisy, integrace s e-shopem, hromadné exporty) je modul v současné podobě nepoužitelný. Druhý významný nález — modul není připraven na lokalizaci do češtiny — je relevantní pro klientelu Origamis na domácím trhu.

Z hlediska kybernetické bezpečnosti **nebyly v rámci provedeného rozsahu identifikovány žádné nálezy.** Provedený rozsah ale není komplexní bezpečnostní audit a má zdokumentovaná omezení (viz sekce 4.3).

Pro klienty bez automatizace a tolerující anglické UI zůstává modul použitelný, byť s několika výhradami v UX a výkonu PDF výstupu. Pro nasazení u většiny klientů Origamis doporučujeme vytvořit interní fork modulu a opravit minimálně bod 3.1.

| Atribut | Hodnota |
|---|---|
| Verze modulu | 18.0.1.0.1 |
| Cílová verze Odoo | 18.0 |
| Závislosti | `sale_management` |
| Licence | LGPL-3 |
| Autor | Cybrosys Techno Solutions |
| Počet ověřených nálezů | 5 |
| Bezpečnostní nálezy v provedeném rozsahu | 0 |
| Doporučení k nasazení | s výhradami / s opravou ve forku |

### 1.1 Velikost a struktura modulu

Modul je rozsahem malý a strukturně jednoduchý. Pro orientaci vedení:

| Položka | Hodnota |
|---|---|
| Počet souborů celkem | cca 100 (z toho 95 statických marketingových souborů) |
| Aktivních zdrojových souborů | 9 (3 Python, 3 XML, manifest, 2× `__init__.py`) |
| Aktivního Python kódu | cca 25 řádků (zbytek je copyright header a whitespace) |
| Aktivních XML/QWeb řádků | cca 60 řádků |
| Vlastních modelů | 0 (modul rozšiřuje 3 existující přes `_inherit`) |
| Definovaných polí | 3 (1× `Binary`, 1× `Boolean` na sale.order, 1× `Boolean` na res.config.settings) |
| Vlastních HTTP endpointů | 0 |
| Statických assetů (`static/description/`) | 95 souborů, ~5 MB (převážně marketingové obrázky pro Apps Store) |

Při forku doporučujeme složku `static/description/` zredukovat na minimum (`icon.png`, `banner.jpg`, `index.html`) — zbytek je marketing pro Cybrosys, který Origamis nepotřebuje.

### 1.2 Licenční dopad

Modul je publikován pod **LGPL-3**. Pro Origamis jako implementačního partnera to znamená:

- modul lze **modifikovat a používat** u klientů bez omezení;
- pokud Origamis vytvoří **interní fork s opravami** a používá ho pouze u svých klientů, **nemá povinnost úpravy publikovat zpět** (LGPL-3 to nevyžaduje, na rozdíl od přísnější GPL);
- pokud by Origamis **redistribuoval modul třetí straně** (např. jako součást placeného balíčku, nebo přes Apps Store), je třeba přibalit kopii LGPL-3 licence a explicitně označit, které soubory byly oproti původní distribuci změněny;
- LGPL-3 **neumožňuje uzavření kódu** — fork nelze prodávat jako proprietární software.

Pro běžnou činnost Origamis (interní fork pro klientskou implementaci) je LGPL-3 prakticky bezproblémová. Pro úvahy o produktu (komerční modul s prefixem `origamis_*` na Apps Store) by bylo vhodné konzultovat s právníkem před tím, než kód z `sale_product_image` přebere významnější části.

---

## 2. Metodika

Audit byl proveden ve dvou krocích:

**Krok 1 — Statická analýza zdrojového kódu** pomocí Claude Opus 4.7. Tento krok identifikoval kandidáty na technické problémy ve zdrojovém kódu modulu (Python, XML, QWeb).

**Krok 2 — Manuální ověření v lokálním vývojovém prostředí.** Každý kandidát byl ověřen v běžícím Odoo, aby se rozlišily reálné problémy od hypotéz. Do tohoto reportu jsou zařazeny **pouze nálezy potvrzené reprodukcí nebo deterministicky doložené** (např. existence/neexistence souboru, výskyt řetězce v kódu).

### 2.1 Lokální vývojové prostředí

| Komponenta | Verze / konfigurace |
|---|---|
| Hostitelský systém | Qubes OS 4.3.0 (AppVM `dev-origamis` na šabloně Debian 13) |
| Container runtime | Docker Engine 29.4.1, Docker Compose v5.1.3 |
| Odoo | 18.0-20260421 (oficiální Docker image `odoo:18.0`) |
| Databáze | PostgreSQL 14.2 (oficiální image `postgres:14.2`) |
| Demo data | Aktivována při inicializaci databáze |
| Lokalizace | Čeština / Czech Republic |
| Modul | Načten z host-mounted složky `addons/`, instalace přes Apps UI |
| Cron worker | Aktivován přes `max_cron_threads = 1` v `odoo.conf` |

### 2.2 Reprodukční postupy

Každý nález byl ověřen jedním nebo kombinací následujících postupů:

- **Manuální UI test** — ovládání Odoo přes prohlížeč, sledování chování UI po definovaných akcích.
- **Odoo Python shell** — volání interních API (`env`, `_render_qweb_pdf`) v Python kontextu mimo HTTP request.
- **Odoo cron worker** — registrace scheduled action a sledování opakovaných automatických spuštění v reálných cron tickách (1minutový interval).
- **Statická prohlídka zdrojového kódu** — `grep` v souborech modulu pro nalezení/vyloučení specifických referencí, kontrola existence souborů a složek.

Pro každý nález je v sekci 3 uvedeno, jakým postupem byl ověřen a co konkrétně bylo pozorováno.

### 2.3 Metodologická poznámka — rozlišení Run Manually vs. cron worker

Při ověřování bodu 3.1 jsme zjistili podstatný rozdíl mezi dvěma způsoby spuštění scheduled action v Odoo, který může vést k nesprávným závěrům:

- **Run Manually** (tlačítko v UI) spouští scheduled action **synchronně v HTTP session prohlížeče**, ze kterého kliknutí přišlo. Dědí HTTP kontext, proměnná `request` je k dispozici. Manuální spuštění v našem testu **opakovaně prošlo bez chyby**.
- **Skutečný cron tick** spouští úlohu v **background workeru bez HTTP kontextu**. Proměnná `request` neexistuje. V našem testu **opakovaně selhalo**.

Funkční ověření scheduled action pouze přes Run Manually tedy **neměří reálné produkční chování**. Toto rozlišení by mělo být součástí standardního testovacího postupu Origamis pro každý modul, který obsahuje scheduled actions nebo používá `request` v Python/QWeb kódu.

### 2.4 Co tento audit neobsahuje

- **Komplexní bezpečnostní audit** — sekce 4 obsahuje statické bezpečnostní posouzení v zúženém rozsahu, popsaném explicitně v dané sekci.
- **Compliance posouzení** (GDPR, ISO 27001, ÚOOÚ, eIDAS, NIS2 a další) — frameworky se vážou na zpracování dat a byznys procesy, nikoli na jednotlivé softwarové komponenty. Modul `sale_product_image` sám o sobě nezpracovává osobní údaje, neukládá vlastní data a nevystavuje vlastní rozhraní pro export či retention. Compliance dopad modulu je v praxi minimální. Compliance posuzování má smysl provádět na úrovni celého Odoo nasazení a obchodních procesů konkrétního klienta, nikoli na úrovni jednotlivých modulů tohoto typu.
- **Výkonové měření na velkých datech** — testovací databáze s demo daty má cca 10 prodejních objednávek, není reprezentativní pro výkonové profily produkčních nasazení.
- **Hodnocení nálezů jednoduchou škálou** (kritický/vysoký/...) — úmyslně vynecháno. Závažnost závisí na profilu konkrétního klienta a je popsána slovně u každého nálezu.

---

## 3. Ověřené nálezy

Nálezy jsou seřazeny od nejzávažnějšího po nejméně závažný podle praktického dopadu na nasaditelnost modulu.

### 3.1 Generování PDF reportu selhává v Odoo cron workeru

**Soubor:** `report/sale_order_report.xml`, řádky 7 a 15

Šablona reportu obsahuje QWeb podmínku:

```xml
<t t-if="request.env['ir.config_parameter'].sudo().get_param('...')">
```

Proměnná `request` je platná pouze v kontextu HTTP requestu (kdy uživatel kliká v prohlížeči). V Odoo background cron workeru `request` neexistuje a šablona selže s `RuntimeError: object is not bound`.

**Co to konkrétně způsobuje:**

PDF report nelze automatizovaně generovat přes scheduled action / cron. Scénáře, ve kterých modul selže:

- automatizované e-maily s nabídkou v příloze (cron job zasílající denní výpis),
- hromadný export reportů v noci přes scheduled action,
- batch generace PDF přes Odoo CLI nebo externí Python skript,
- integrace s externími systémy (e-shop, mobilní aplikace), které volají generaci reportu mimo HTTP UI session.

Modul je tedy v praxi použitelný **pouze v interaktivním provozu**, kdy uživatel klikne na tlačítko Print v prohlížeči. Pro automatizovaná nasazení je nepoužitelný.

**Postup ověření — třístupňový:**

**(1) Odoo Python shell** — volání generace PDF mimo HTTP kontext:

```python
order = env['sale.order'].search([], limit=1)
report = env['ir.actions.report']._render_qweb_pdf(
    'sale.action_report_saleorder', [order.id]
)
```

Výsledek: selhání s `RuntimeError: object is not bound` a stack tracem ukazujícím na řádek 7 šablony.

**(2) Run Manually z UI** — kontrolní test, kdy se ukázalo, že scheduled action ručně spuštěná z UI prochází bez chyby. Toto chování je **zavádějící** a důvodem, proč jsme provedli třetí krok.

**(3) Reálný cron worker** — registrace scheduled action s 1minutovým intervalem, sledování opakovaných automatických spuštění. Použitý kód úlohy:

```python
order = env['sale.order'].search([], limit=1)
if not order:
    log("No sale.order found, skipping test")
else:
    try:
        report = env['ir.actions.report']._render_qweb_pdf(
            'sale.action_report_saleorder', [order.id]
        )
        log("PDF generated successfully: %d bytes" % len(report[0]))
    except Exception as e:
        log("PDF generation FAILED: %s" % str(e)[:300])
```

**Pozorovaný výsledek:**

V tabulce `ir_logging` evidováno **šest po sobě jdoucích automatických spuštění** v rozsahu pěti minut, kde každé skončilo identickou chybou:

| Čas spuštění | Výsledek |
|---|---|
| 13:05:51 | PDF generation FAILED: object is not bound |
| 13:06:51 | PDF generation FAILED: object is not bound |
| 13:07:51 | PDF generation FAILED: object is not bound |
| 13:08:51 | PDF generation FAILED: object is not bound |
| 13:09:51 | PDF generation FAILED: object is not bound |
| 13:10:52 | PDF generation FAILED: object is not bound |

Stack trace u každého selhání:

```
RuntimeError: object is not bound
Template: sale.report_saleorder_document
Path: /t/t/div/table/thead/tr/t
Node: <t t-if="request.env['ir.config_parameter'].sudo().get_param(
    'sale_product_image.is_show_product_image_in_sale_report')"/>
```

Pro porovnání — čtyři dřívější záznamy ze stejné tabulky pocházející z ručního Run Manually skončily úspěšně:

| Čas spuštění | Výsledek |
|---|---|
| 12:31:17 | PDF generated successfully: 81129 bytes |
| 12:32:54 | PDF generated successfully: 81129 bytes |
| 12:43:12 | PDF generated successfully: 81129 bytes |
| 12:43:52 | PDF generated successfully: 81129 bytes |

Selhání v cron workeru je tedy deterministické (100 % opakování) a koreluje výhradně se způsobem spuštění, nikoli s daty nebo náhodou.

**Rámcový návrh opravy:**

V QWeb šabloně použít místo `request.env...get_param(...)` čtení dat přes proměnnou `doc`, která reprezentuje konkrétní záznam (`sale.order`) a je v šabloně k dispozici v každém kontextu. Konkrétní implementaci ponecháváme na autorovi modulu.

---

### 3.2 Modul není připraven na lokalizaci

**Soubory:** Celý modul.

Modul v Python ani XML zdrojácích neobaluje user-facing stringy do translation funkce `_()`. Žádný z modelových souborů funkci `_` z `odoo` neimportuje. Složka `i18n/` neexistuje, modul tedy neobsahuje žádné překladové soubory ani `.pot` šablonu.

**Co to konkrétně způsobuje:**

Modul **nelze přeložit standardním Odoo mechanismem**. Stringy jako „Image", „Show Product Image In Report", „Show Product Image" zůstanou v UI vždy v angličtině, i kdyby uživatel měl češtinu jako jediný jazyk databáze. I kdyby Origamis manuálně vytvořil český `.po` soubor, **nemělo by to efekt**, protože Odoo translation engine vyhledává jen ty stringy, které jsou v kódu označeny `_()` wrapperem.

Pro plnou lokalizaci do češtiny by bylo nutné vytvořit fork modulu, kde bude každý relevantní string obalen `_()` a doplněn překladový soubor `i18n/cs_CZ.po`. To je netriviální zásah do kódu na všech čtyřech zdrojových souborech.

Pro klientelu Origamis na českém trhu je to relevantní fakt — část zákazníků očekává plně lokalizované UI a anglické popisky v Settings nebo v reportech vnímá negativně.

**Postup ověření:**

```bash
grep -rn "from odoo import" addons/sale_product_image/models/
grep -rn "_(" addons/sale_product_image/  # filtrováno na text. soubory
ls addons/sale_product_image/i18n/
```

**Pozorovaný výsledek:**

```
models/sale_order_line.py:22:from odoo import fields, models
models/sale_order.py:22:from odoo import fields, models
models/res_config_settings.py:22:from odoo import fields, models
```

Žádný import `_` z `odoo`. V textových zdrojácích žádný výskyt `_()`. Složka `i18n/` neexistuje (`No such file or directory`).

**Rámcový návrh opravy:**

Při forku modulu importovat `_` ve všech modelových souborech, obalit user-facing stringy do `_()`, vygenerovat `.pot` šablonu a vytvořit `i18n/cs_CZ.po` s českými překlady.

---

### 3.3 Nekonzistentní cesta k obrázku produktu mezi UI a reportem

**Soubory:** `models/sale_order_line.py:30` a `report/sale_order_report.xml:17`

V modelu je definováno pole na řádku objednávky:

```python
order_line_image = fields.Binary(string="Image",
                                 related="product_id.image_1920", ...)
```

Toto pole je `related` na obrázek produktu a slouží pro UI formulář. V QWeb šabloně reportu je ale obrázek čten **úplně jinou cestou** — přímo z produktu, bez použití pole na řádku:

```xml
<img t-att-src="image_data_uri(line.product_id.image_1920)" class="img-fluid"/>
```

**Co to konkrétně způsobuje:**

UI a report čtou stejná data dvěma různými cestami. Pole `order_line_image` v modelu je polovičním řešením — bylo zamýšleno jako single point of access, ale v reportu to bylo opomenuto. Praktické důsledky:

- Při budoucím refaktoru (např. doplnění per-line custom obrázku, který by přebíjel obrázek produktu) je nutné upravit kód na dvou místech a roste riziko nekonzistence.
- Čtenář kódu nemůže rychle určit, která cesta je „správná", což zvyšuje čas potřebný pro orientaci a ladění.

**Postup ověření:**

```bash
grep -rn 'order_line_image' addons/sale_product_image/
grep -rn 'image_1920\|image_512' addons/sale_product_image/
```

**Pozorovaný výsledek:**

Pole `order_line_image` má dva výskyty (definice v modelu, použití v UI view). Žádný výskyt v adresáři `report/`. V reportu je obrázek čten přímo z `line.product_id.image_1920`, což obchází existující `related` pole.

**Rámcový návrh opravy:**

Sjednotit přístup — buď v reportu používat `line.order_line_image` (využít existující pole), nebo pole na řádku odstranit, pokud je nadbytečné. Volbu ponecháváme na autorovi modulu.

---

### 3.4 Velikost obrázků v PDF reportu

**Soubor:** `report/sale_order_report.xml`, řádek 17

Report používá `image_1920` (originální velikost obrázku produktu, max 1920×1920 pixelů, typicky stovky kB až několik MB v base64) a vkládá ho do PDF jako inline `data:` URI:

```xml
<img t-att-src="image_data_uri(line.product_id.image_1920)" class="img-fluid"/>
```

**Co to konkrétně způsobuje:**

Pro nabídku s více řádky se ve výsledném PDF kumulují obrázky v plné velikosti, ačkoli vizuální plocha v PDF je řádově 100×100 pixelů. Podle profilu produktové fotografie typicky vzniká PDF v řádu desítek MB. Praktické důsledky:

- pomalejší generace PDF (násobně delší doba zpracování v `wkhtmltopdf`),
- velké e-mailové přílohy (riziko odmítnutí mailovým serverem příjemce nebo překročení limitu schránky),
- vyšší zátěž síťového provozu při hromadném zasílání.

V našem testu prošlo úspěšně vygenerované PDF (manuální Run Manually) o velikosti 81 129 bytů pro nabídku s několika málo řádky demo dat. Pro reálné obchodní nabídky s desítkami řádků a profesionálními produktovými fotografiemi by velikost byla výrazně vyšší.

**Postup ověření:**

`grep` na soubory modulu potvrdil, že nikde se nepoužívá menší varianta pole (`image_512`, `image_256`, `image_128`). Jediné použití velikosti v reportu je `image_1920`.

**Rámcový návrh opravy:**

Použít menší variantu pole obrázku produktu, kterou Odoo nabízí v základu. Konkrétní výběr velikosti ponecháváme na autorovi modulu.

---

### 3.5 UI nereaguje na změnu nastavení do refreshe

**Soubor:** `models/sale_order.py`, řádky 28–39

Computed pole `is_image_true` na modelu `sale.order` čte hodnotu systémového parametru bez deklarovaných závislostí:

```python
is_image_true = fields.Boolean(...,
    compute="_compute_is_image_true")

def _compute_is_image_true(self):
    for rec in self:
        rec.is_image_true = True if rec.env[
            'ir.config_parameter'].sudo().get_param(
            'sale_product_image.is_show_product_image_in_sale_report') else False
```

**Co to konkrétně způsobuje:**

Když uživatel zapne v Settings volbu „Show Product Image In Report", zatímco má v jiné záložce otevřenou prodejní objednávku, sloupec s obrázkem se v té objednávce nezobrazí, dokud uživatel stránku ručně nerefreshne. Stejně se chová vypnutí volby. Bug nezpůsobuje výpadek funkce, jen UX inkonzistenci — uživatel se po Save může chvíli divit, proč se nic nezměnilo.

V reálném uživatelském flow je dopad omezený, protože refresh stránky je přirozená reakce uživatele po administrativní změně. Pro povědomí o existenci problému je nutné to zaznamenat — projevuje se zvýšením tiketů typu „proč mi setting nefunguje".

**Postup ověření:**

V Odoo UI:

1. Settings → Sales → Show Product Image In Report → odškrtnout → Save.
2. V druhé záložce otevřít Sales Order, sledovat tabulku Order Lines (sloupec s obrázkem chybí — správně).
3. V první záložce Settings zaškrtnout Show Product Image In Report → Save.
4. Vrátit se na druhou záložku **bez refreshe** — sloupec se neobjeví.
5. Refresh — sloupec se objeví.

**Pozorovaný výsledek:**

Změna nastavení se v otevřené Sales Order projeví **vždy až po refreshi**. Bez refreshe pole `is_image_true` zachovává starou cachovanou hodnotu.

**Rámcový návrh opravy:**

Doplnit chybějící informaci o závislostech computed pole, případně pole úplně zrušit a logiku přemístit jinam (aby se počítala při každém vykreslení view). Konkrétní volbu ponecháváme na autorovi modulu.

---

## 4. Bezpečnostní posouzení

### 4.1 Rozsah posouzení

Bezpečnostní posouzení tohoto auditu je **statické a má omezený rozsah**. Modul byl zkontrolován proti šesti kategoriím rizik typických pro Odoo moduly. Posouzení **není komplexní bezpečnostní audit** a explicitně neobsahuje testy uvedené v sekci 4.3.

### 4.2 Provedené kontroly a výsledky

Ke každé z šesti kategorií rizika byla provedena cílená kontrola pomocí `grep` v zdrojácích modulu. Výsledky:

**(1) Externí závislosti / supply chain.** Modul neimportuje žádné Python knihovny mimo `odoo` standard. Všechny `import` direktivy ukazují buď na vlastní podmoduly (`from . import ...`), nebo na `odoo` framework (`from odoo import fields, models`). Modul nezavádí externí supply chain riziko.

**(2) Síťová volání a OS volání.** V kódu se nevyskytují volání knihoven `requests`, `urllib`, `http`, `socket`, `subprocess`, ani `os.system`. Modul nedělá žádná odchozí síťová spojení a neinvokuje OS příkazy. Hity na text „http" pocházejí pouze z URL v copyright headerech a v poli `website` v manifestu.

**(3) Eskalace práv přes `sudo()`.** Tři výskyty, všechny pro stejný účel: čtení systémového parametru přes `env['ir.config_parameter'].sudo().get_param(...)`. Tento pattern je standardní Odoo cesta pro čtení system parametrů v kontextu uživatele, který by jinak neměl přístup k tabulce `ir.config_parameter`. Odoo dokumentace tuto cestu doporučuje. Použití je omezené na čtení Boolean přepínače a neobsahuje `sudo().write()`, `sudo().create()` ani `sudo().unlink()`.

**(4) Raw SQL dotazy.** Modul nepoužívá `cr.execute()`, `cr.query()` ani jiné raw SQL volání. Veškerá práce s databází probíhá přes Odoo ORM. SQL injection riziko v kódu modulu neexistuje.

**(5) Server-side template injection v QWeb.** V XML/QWeb souborech modulu se nevyskytuje direktiva `t-raw` (která by neescapovala výstup). Pro vykreslování obrázku v reportu se používá `t-att-src`, která je automaticky escapovaná Odoo runtime.

**(6) Vlastní HTTP endpointy.** Modul neobsahuje dekorátory `@http.route` ani složku `controllers/`. Nevystavuje žádný vlastní HTTP endpoint. Tím odpadají rizika autentizačního/autorizačního bypass na vlastním kódu modulu.

| Oblast | Hit | Výsledek |
|---|---|---|
| Externí Python knihovny | žádný | bez nálezu |
| Síťová a OS volání | žádný (kromě URL v komentářích/manifestu) | bez nálezu |
| `sudo()` použití | 3× pro `ir.config_parameter` | oprávněné, standardní pattern |
| Raw SQL | žádný | bez nálezu |
| QWeb `t-raw` (template injection) | žádný | bez nálezu |
| Vlastní HTTP endpointy | žádný | bez nálezu |

**V provedeném rozsahu nebyly identifikovány žádné bezpečnostní nálezy.**

### 4.3 Co toto posouzení neobsahuje

Provedené kontroly jsou **statická analýza** založená na hledání konkrétních patternů v kódu. Tato metoda nezachytí celou škálu bezpečnostních problémů. Konkrétně **mimo rozsah** tohoto posouzení leží:

- **Penetrační test** (dynamický, runtime — pokus o útok proti běžícímu modulu).
- **Authorization model audit** — zda modul pro existující ORM operace správně nastavuje pole `groups`, `record rules`, vlastnictví záznamů. Audit by vyžadoval analýzu access control listů a interakce s Odoo bezpečnostním frameworkem.
- **Race conditions / concurrency** — zda modul má bezpečné chování při paralelním přístupu více uživatelů ke stejným datům.
- **Logické chyby v autorizaci** — zda neexistují cesty, kdy uživatel získá přístup k datům, ke kterým by neměl. Toto vyžaduje hloubkovou analýzu byznysové logiky, kterou statický `grep` nezachytí.
- **Side-channel útoky** — timing attacky, information disclosure přes error messages, log injection.
- **Bezpečnostní audit závisejícího modulu `sale_management`** — zda závislosti modulu samy o sobě nemají zranitelnosti.
- **Audit Cybrosys jako dodavatele** — historie bezpečnostních incidentů, jejich proces release management, schopnost reagovat na CVE.

Pro klienty, kde modul bude součástí infrastruktury zpracovávající citlivá data (osobní údaje, finanční data, B2B kontrakty), doporučujeme rozšířený bezpečnostní audit nad rámec tohoto posouzení.

---

## 5. Indikátory zralosti dodavatele

Kromě konkrétních funkčních a kvalitativních nálezů audit identifikoval dvě drobnosti, které samy o sobě nejsou bug, ale ovlivňují důvěryhodnost dodavatele a tím i rozhodnutí o forku vs. budování vlastního modulu.

**Manifest popis stále zmiňuje předchozí verzi Odoo.** Pole `description` v `__manifest__.py` (řádek 27) obsahuje text „odoo 17", ač modul je deklarován jako verze pro Odoo 18 (řádek 24, `version: 18.0.1.0.1`). Jde o zjevný copy-paste artefakt z portu mezi verzemi Odoo. Pro modul prodávaný na Apps Store je `description` to, co vidí potenciální zákazník v search výsledcích — nesoulad mezi verzí a popisem signalizuje absenci kontroly metadat při release.

**Modul neobsahuje automatizované testy.** Neexistuje složka `tests/` ani žádný soubor s prefixem `test_` či sufixem `_test.py`. Pro modul tohoto rozsahu (cca 60 řádků aktivního Python kódu) absence testů sama o sobě není kritická, ale signalizuje nedostatečnou regresní síť při upgradech Odoo (18 → 19 → 20) nebo při změnách závisejícího modulu `sale_management`. Pro klienta plánujícího dlouhodobý provoz to znamená vyšší riziko, že fix při upgradu Odoo si budou muset zařídit sami.

Cybrosys je etablovaný dodavatel s velkým portfoliem Odoo modulů. Tyto detaily samy o sobě nejsou důvodem k odmítnutí jejich produktů, ale stojí za to s nimi počítat při dlouhodobém plánování.

---

## 6. Životní cyklus a perspektiva migrace na novou verzi Odoo

Modul je v současné podobě cílený na Odoo 18.0. Otázka, která je pro klienta s dlouhodobým horizontem podstatná, je: **co se stane, až klient bude muset (nebo chtít) upgradovat na Odoo 19, 20, 21**?

### 6.1 Cybrosys release cyklus

Cybrosys typicky vydává verzi modulů pro každou major Odoo verzi (vzor `18.0.x.x.x`, `19.0.x.x.x` atd.). Přechod mezi major verzemi Odoo (v rámci roční kadence) typicky vyžaduje úpravy v API, struktuře views, dependency stack. Tyto úpravy Cybrosys obvykle dodá, ale s neurčitelnou prodlevou — od týdnů po několik měsíců po release nové Odoo verze.

Zda nová verze Cybrosys modulu zachová všechny opravy a customizace, které Origamis udělal v interním forku, **závisí na tom, jak hluboko se forky liší od originálu**. Při triviálních úpravách (oprava `request.env` v QWeb, doplnění i18n) je rebase na novou verzi Cybrosys přímočarý. Při významnějších změnách (refaktor architektury, doplnění nových polí) může být rebase pracný a chybový.

### 6.2 Praktický dopad pro klienta

Pro klienta, který nyní nasazuje modul ve verzi pro Odoo 18, jsou relevantní následující scénáře:

- **Klient zůstane na Odoo 18 dlouhodobě.** Cybrosys typicky podporuje předchozí verze Odoo po dobu cca 2–3 roky po vydání. Po této době přestávají vycházet bug fixy a klient zůstane na zmrazené verzi modulu. Pro ne-kritické moduly (jako tento) je to akceptovatelné riziko.
- **Klient upgraduje s každou novou major verzí Odoo (roční kadence).** Vyžaduje koordinaci — Cybrosys verze nemusí být dostupná v okamžiku, kdy klient chce upgradovat, a Origamis bude muset buď posunout upgrade, nebo modul portovat sám. Bez vlastních testů (sekce 5) je riziko regrese při migraci vyšší.
- **Klient upgraduje s prodlevou (každé 2–3 roky).** Pravděpodobně nejstabilnější scénář pro Cybrosys-based moduly, protože nová verze modulu je typicky k dispozici a má za sebou několik fix releases.

### 6.3 Doporučení

Pokud Origamis vytvoří **interní fork** modulu s opravami popsanými v sekcích 3.1 a 3.2, je vhodné v rámci forku:

- **Sledovat upstream (Cybrosys) release notes** pro každou novou major Odoo verzi a posuzovat dopad portu opravných patchů.
- **Doplnit smoke testy** (1–2 testy ověřující základní funkcionalitu) — tím se zachytí regrese při migraci na novou Odoo verzi i bez plné test suite.
- **Dokumentovat patche** v README forku — explicitně, které soubory a které řádky byly oproti originálu změněny. Tím se zjednoduší rebase při příchodu nové verze upstream.

Pro klienty s krátkým horizontem (cca 1–2 roky) je perspektiva migrace prakticky bezvýznamná. Pro klienty s dlouhým horizontem (5+ let) je třeba s ní v plánu nasazení počítat a zahrnout do TCO kalkulace.

---

## 7. Závěr

Modul `sale_product_image` v18.0.1.0.1 je v současné podobě **použitelný pro klienty s interaktivním provozem** — uživatel kliká v prohlížeči a generuje reporty manuálně. Pro klienty s **automatizovanou generací reportů přes Odoo cron je nasazení blokováno** problémem 3.1, který selhává deterministicky při každém background běhu (potvrzeno šesti po sobě jdoucími selháními v testovacím prostředí). Pro **český trh je modul lokalizačně nepřipravený** (problém 3.2) a vyžaduje fork s úpravou stringů. Z hlediska kybernetické bezpečnosti **v provedeném statickém rozsahu nebyly identifikovány žádné nálezy**, ale rozsah posouzení má dokumentovaná omezení (sekce 4.3). Compliance posouzení modulu samostatně nedává smysl — vážné je až na úrovni celého Odoo nasazení.

Doporučujeme:

1. **Pro interaktivní provoz s anglickým UI** — nasadit modul tak, jak je, s informací uživateli, že po změně Settings je nutný refresh stránky a že vygenerovaná PDF mohou být velká.
2. **Pro automatizovaný provoz nebo plně lokalizovaný UI** — vytvořit interní fork modulu s opravou minimálně bodů 3.1 a 3.2, ostatní opravy podle priorit a profilu klienta.
3. **Pro testovací proces Origamis** — zařadit do standardního checklistu rozlišení Run Manually vs. reálný cron tick (viz sekce 2.3) pro každý modul, který používá scheduled actions nebo proměnnou `request` v Python/QWeb kódu.
4. **Pro klienty s citlivými daty** — zvážit rozšířený bezpečnostní audit nad rámec rozsahu uvedeného v sekci 4 (penetrační test, authorization model audit), pokud je modul součástí infrastruktury zpracovávající osobní nebo finanční data.
5. **Pro klienty s dlouhým horizontem (5+ let)** — zahrnout do TCO kalkulace náklady spojené s migrací modulu při upgradech Odoo (viz sekce 6).

---
Tento dokument byl vypracován v rámci výběrového řízení firmy Origamis s.r.o. na pozici externího partnera pro implementaci ERP systémů.
