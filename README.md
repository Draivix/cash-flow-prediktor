# Cash Flow prediktor pro Excel

> 12měsíční prediktor cash flow zdarma — Excel šablona + interaktivní webová verze.
> Pro malé a střední české a slovenské firmy.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Web tool](https://img.shields.io/badge/web-autoerp.cz-1E3A5F.svg)](https://autoerp.cz/cash-flow-prediktor)

---

## Co dostanete

**Cash Flow prediktor** je sada zdarma:

- **`cash-flow-prediktor.xlsx`** — profesionálně formátovaná Excel šablona pro 12měsíční plánování cash flow.
- **Webová verze** — interaktivní kalkulačka cash flow přímo v prohlížeči, bez registrace.

Web tool: <https://autoerp.cz/cash-flow-prediktor>

## Jak to funguje

Šablona obsahuje 4 listy:

### 1. `Měsíční prognóza`
- Vstupní buňka **B5**: počáteční zůstatek na bankovním účtu.
- **PŘÍJMY** (řádky 8–10): Tržby z prodeje, Pravidelné předplatné, Ostatní příjmy.
- Řádek **11** → `=SUM(B8:B10)` napříč 12 měsíci (B–M).
- **VÝDAJE** (řádky 17–24): Mzdy, Nájem & energie, SW & licence, Marketing, Dodavatelé, Daně & odvody, Splátky úvěrů, Ostatní.
- Řádek **26** → `=SUM(B17:B24)` celkem výdaje.
- Řádek **28** → `Net cash flow` = příjmy − výdaje.
- Řádek **30** → `Kumulativní zůstatek` = počáteční zůstatek + běžící součet měsíčních cash flow.
- **Podmíněné formátování** kumulativního zůstatku:
  - červená pro hodnoty < 0,
  - oranžová pro 0–50 000 Kč,
  - zelená pro > 50 000 Kč.
- **Shrnutí roku** (řádky 33–37): MIN / MAX / průměr / koncový zůstatek.

### 2. `Vizualizace`
- Mirror tabulka napojená vzorci na list 1.
- **Runway kalkulačka** — kolik měsíců firma vydrží bez příjmů: `aktuální zůstatek / průměrné měsíční výdaje`.
- Návod na vložení 3 grafů jedním klikem (čárový kumulativní zůstatek, sloupcový příjmy/výdaje, sloupcový net cash flow).

### 3. `Návod`
- 8 kroků v češtině, jak šablonu používat.

### 4. `O šabloně`
- Verze, autor, licence, kompatibilita.

Šablona je uložena ve formátu `.xlsx` (Office Open XML, `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) a otevře se ve **Microsoft Excel 2016+**, **LibreOffice Calc 7+** i **Google Sheets**.

## Stažení

- **Nejnovější release**: <https://github.com/Draivix/cash-flow-prediktor/releases/latest>
- **Hostovaný link**: <https://autoerp.cz/templates/cash-flow-prediktor.xlsx>

## Webová verze

Pokud chcete cash flow modelovat bez stahování čehokoli, otevřete:

**<https://autoerp.cz/cash-flow-prediktor>**

Webová verze umí:
- Posuvníkem nastavit příjmy a výdaje pro každý ze 12 měsíců.
- Živě překreslovat graf kumulativního zůstatku.
- Spočítat runway v měsících.
- Stáhnout vyplněnou šablonu jako Excel.

## Licence

[MIT License](LICENSE) — můžete šablonu používat, upravovat a sdílet, i komerčně. Stačí zachovat copyright notice.

## Autor

[**AutoERP**](https://autoerp.cz) — modulární ERP/CRM pro české a slovenské firmy.
Vyvíjí [Apertia Tech s.r.o.](https://apertia.ai), IČO 27117758, Praha.

## Nahlášení chyby / vylepšení

Našli jste chybu ve vzorci? Chybí vám sloupec? Otevřete issue:

**<https://github.com/Draivix/cash-flow-prediktor/issues/new>**

V issue prosím uveďte:
1. Verzi šablony (najdete na listu „O šabloně").
2. Aplikaci, ve které ji otevíráte (Excel / LibreOffice / Google Sheets).
3. Co se stalo a co jste očekávali.
4. Pokud možno screenshot.

Issues řešíme obvykle do 24 hodin.

## Související nástroje

| Nástroj | Co dělá |
|---|---|
| [Reporting v reálném čase AutoERP](https://autoerp.cz/reporting) | Cash flow počítaný automaticky z faktur, banky a mezd — místo měsíčního přepisování v Excelu. |
| [Fakturační systém AutoERP](https://autoerp.cz/fakturacni-system) | Automatické párování plateb s bankou + hlídání splatnosti. |
| [ERP systém AutoERP](https://autoerp.cz/erp-system) | Kompletní řízení firmy — výroba, sklad, CRM, fakturace, HR. |

## Changelog

Viz [CHANGELOG.md](CHANGELOG.md).
