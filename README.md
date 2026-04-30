# Případová studie pro Origamis s.r.o.

Repo obsahuje výstupy úkolů v rámci výběrového řízení Origamis s.r.o. na pozici
externího partnera pro implementaci ERP systémů (duben 2026).

## Obsah

### [01-code-review/](./01-code-review/)
Audit Odoo modulu `sale_product_image` od Cybrosys Technologies. Posouzení
kvality kódu, výkonu, bezpečnosti a doporučení pro nasazení v klientském
prostředí. Výstup ve formátu strukturovaného technického reportu.

### [02-partner-vocative/](./02-partner-vocative/)
Předimplementační analýza vlastního Odoo modulu rozšiřujícího model `res.partner` o:
- oddělená pole pro křestní jméno a příjmení,
- preferenci tykání/vykání a oslovení jménem/příjmením,
- automatické generování oslovení v 5. pádu přes API
  [sklonovani-jmen.cz](https://www.sklonovani-jmen.cz).

Modul bude určen pro Odoo 18.

## Autor

Roman Viktor Dvořák
[roman@romanviktor.cz](mailto:roman@romanviktor.cz) · [linkedin.com/in/romanviktor](https://linkedin.com/in/romanviktor) · [romanviktor.cz](https://romanviktor.cz)

## Licence

MIT — viz [LICENSE](./LICENSE).
