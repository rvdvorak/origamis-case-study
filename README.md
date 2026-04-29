# Případová studie pro Origamis s.r.o.

Repo obsahuje výstupy technické části výběrového řízení na pozici
Business Analytik v Origamis s.r.o. (duben 2026).

## Obsah

### [01-code-review/](./01-code-review/)
Audit modulu `sale_product_image` od Cybrosys Technologies. Posouzení
kvality kódu, výkonu, bezpečnosti a doporučení pro nasazení v klientském
prostředí. Výstup ve formátu strukturovaného technického reportu.

### [02-partner-vocative/](./02-partner-vocative/)
Vlastní Odoo modul rozšiřující model `res.partner` o:
- oddělená pole pro křestní jméno a příjmení,
- preferenci tykání/vykání a oslovení jménem/příjmením,
- automatické generování oslovení v 5. pádu přes API
  [sklonovani-jmen.cz](https://www.sklonovani-jmen.cz).

Modul je určen pro Odoo 18.

## Předpoklady pro spuštění modulu

- Odoo 18 (Community nebo Enterprise)
- PostgreSQL 14+
- Python 3.10+
- Účet a API klíč na sklonovani-jmen.cz (free trial = 50 callů)

Detailní instrukce k instalaci a konfiguraci modulu jsou v
[`02-partner-vocative/README.md`](./02-partner-vocative/README.md).

## Autor

Roman Viktor Dvořák
[roman@romanviktor.cz](mailto:roman@romanviktor.cz) · [linkedin.com/in/romanviktor](https://linkedin.com/in/romanviktor) · [romanviktor.cz](https://romanviktor.cz)

## Licence

MIT — viz [LICENSE](./LICENSE).
