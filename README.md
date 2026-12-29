# Project Van — Fiat Ducato L4H3 Maxi

Dokumentation för självbygge av husbil på Fiat Ducato L4H3 Maxi.
Ritningar, bygglista, elsystem och kostnadskalkyl.

**Läs dokumenten online:** https://invest2apex.github.io/van/

---

## Fordonet

| | |
|---|---|
| Modell | Fiat Ducato 35 Maxi L4H3 |
| Motor | 2.2 MultiJet3, 180 hk |
| Växellåda | 8-stegs Aisin automat (AT8) |
| Totalvikt | 3 500 kg → uppviktas till 4 250 kg |
| Generator | 180 A |
| Tank | 90 L |
| Lastlängd | 4 070 mm |
| Invändig höjd | 2 172 mm (bar plåt) |

Körkort: B taget före 1996 → räcker för över 3,5 ton, ingen C1 krävs.

---

## Dokumentstatus

### Aktuella

| Dokument | Rev | Innehåll |
|---|---|---|
| [`docs/struktur/strukturkarta.html`](docs/struktur/strukturkarta.html) | D | Bärande struktur, höjdnivåer, sidor, tak, golv, hjulhus, regler ur Fiats påbyggarmanual, mätprotokoll |
| [`docs/planlosning/planlosning.html`](docs/planlosning/planlosning.html) | A | Planvy, garaget uppifrån och vänster vägg i skala. Höjd tvärsäng, mått, beslut och kända konflikter |
| [`docs/el/elschema-eu.html`](docs/el/elschema-eu.html) | B | Elsystem 230V/50Hz, Victron, 300 Ah, EU-kabelfärger |
| [`docs/ekonomi/bygglista.html`](docs/ekonomi/bygglista.html) | C | 108 poster i 15 block, Standard/Premium-växling |
| [`docs/ekonomi/totalkostnad.html`](docs/ekonomi/totalkostnad.html) | B | Fem scenarier, bil + bygge |
| [`docs/ekonomi/lastfordelning.html`](docs/ekonomi/lastfordelning.html) | A | **Komponentregister** — vikt, mått och läge per komponent + interaktiv axeltrycksberäkning |
| [`docs/ekonomi/viktbudget.html`](docs/ekonomi/viktbudget.html) | B | Komponentvikter mot chassits maxlast (översikt) — vikterna synkade mot komponentregistret |
| [`docs/ekonomi/elsystem-priser.html`](docs/ekonomi/elsystem-priser.html) | B | Marknadspriser på elkomponenter, var man köper |
| [`docs/ekonomi/storkomponenter-priser.html`](docs/ekonomi/storkomponenter-priser.html) | A | Marknadspriser: kyl/frys, snurrstolar, luckor, våtrum, värme, gasol |

### Arkiv

`docs/_arkiv/` innehåller föråldrade dokument som sparas för historik men **inte ska användas**:

- `byggbar-yta-L3.html` — ritad för L3, fordonet är L4
- `planlosning-utkast.html` — skjutdörren på fel sida
- `vanster-vagg-sektion.html`, `garage-planvy.html`, `elcentral-uppstallning.html` — bygger på gissade mått från före strukturkartan
- `strukturkarta-vanster-revA.html`, `strukturkarta-hoger-revA.html` — sammanslagna till Rev C

---

## Öppna frågor

### Blockerande — kräver mätning i bilen

Se [`matningar/matprotokoll.md`](matningar/matprotokoll.md). Tolv mått måste tas innan ritningarna kan bli konstruktionsritningar.

**Kritiskt:** stolplägen på vänster sida. Flarens urtag är 1 295 mm brett — med nuvarande arbetsvärden skulle det skära genom en stolpe. Mät innan beställning.

### Planlösning

- [ ] Sängbotten på 1 100 mm — bekräfta
- [ ] Passagen mellan våtrum och kök blir bara ≈380 mm (ARBETSVÄRDE) — tejpa upp i bilen
- [ ] Dieselpannans läge — får inte plats bredvid tankarna
- [ ] Antal skärmar — ritningen har tre, viktbudgeten räknar med två
- [ ] Soleffekt — beslutet är 450–550 W, priserna och elschemat räknar med 300–400 W

### Att bekräfta med leverantör/myndighet

- [ ] Elpaket med montering — kan det anpassas till vår specifikation, och ingår installationsintyg? (Wildernesswheels, se `elsystem-priser.html`)
- [ ] Uppvärmd framruta — finns den på fordon 9260466? (Kögler)
- [ ] CoC-dokumentation för 4 250 kg — medföljer eller beställs separat? (Kögler)
- [ ] Momsläge för lagerbil som "nytt transportmedel" (Skatteverket)
- [ ] Registreringsklass och körkortskrav (Transportstyrelsen)
- [ ] Intyg för egeninstallerad 230V — vad kräver försäkringsbolaget?

---

## Beslut som är tagna

| Område | Beslut |
|---|---|
| Bas | Nytt tomt skåp, importerat från Tyskland |
| Stomme | Trä (inte aluprofil) |
| Värme | Vätskeburen dieselvärme med golvslingor + frostskyddsslinga i garaget |
| El | Victron MultiPlus-II 12/3000, 300 Ah LiFePO4, 230V EU |
| AC | Nej — nordiska somrar motiverar inte vikt och takyta |
| Bädd | Höjd tvärsäng längst bak, 1 600 mm djup, ≈1 950 mm liggyta med flare på förarsidan (ARBETSVÄRDE) |
| Sängbotten | 1 100 mm över durk — väntar på slutlig bekräftelse |
| Garage | Bakre 1 100 mm för två cyklar (framhjul av), avdelare, främre 500 mm för tankar och lådor som nås framifrån |
| Elpanel | Vänster vägg i garaget, ovanför hjulhuset. Batteriet på golvet |
| Arbetsplats | Fram till vänster, tre fällbara skärmar, vridbara stolar |
| Bilens utrustning | Vit lack, enkelt passagerarsäte, Traktion+, allsäsongsdäck, reservhjul, ingen dragkrok |
| Våtrum | Vario-våtrum med skjutvägg, vänster sida |
| Kök | Höger sida runt skjutdörren, uppfällbar bänkflik |
| Takluckor | MaxxFan över köket (zon 2), Heki över sängen (zon 4) |
| Solceller | Zon 1 och 3, ca 450–550 W |
| Arbetsfördelning | Egenbygge + elektrikerkompis; proffs bara på värme och gasol |

---

## Kostnad

| Scenario | Totalt |
|---|---|
| Bil + helt DIY | ≈ 748 000 kr |
| **Bil + egenbygge (grundarbetsplan)** | **≈ 777 000 kr** |
| Bil + egenbygge, premium | ≈ 837 000 kr |
| Bil + delvis proffs | ≈ 920 000 kr |
| Bil + helt proffs | ≈ 962 000 kr |

Detaljer i [`docs/ekonomi/totalkostnad.html`](docs/ekonomi/totalkostnad.html).

---

## Källor

Måtten och reglerna i strukturkartan är avlästa ur **Fiat Professional — Converters Manual, Ducato (2017)**, kapitel 2 "Bodywork and Chassis", samt **New Fiat Ducato Conversion and fitting-out manual (2008)**.

Manualerna är upphovsrättsskyddade och ingår **inte** i detta repo. Våra egna noteringar och avlästa värden finns i [`kallor/fiat-manual-noteringar.md`](kallor/fiat-manual-noteringar.md).

---

## Struktur

```
docs/
├── index.html          startsida med länkar
├── struktur/           strukturkarta (bärande delar, mått, regler)
├── el/                 elsystem
├── planlosning/        planlösning och garage (uppdateras efter mätning)
├── ekonomi/            bygglista, kostnad, vikt
└── _arkiv/             föråldrat, används ej
matningar/              mätprotokoll att fylla i
kallor/                 noteringar ur Fiats manualer
```

---

## Ansvarsfriskrivning

Alla mått märkta **ARBETSVÄRDE** är uppskattningar för planering, inte manualdata. Verifiera mot fordonet innan kapning. 230V-installation ska utföras och kontrolleras av behörig elektriker. Gasol- och värmeinstallation kräver certifierad installatör för besiktningsintyg.
