# Mätprotokoll — Fiat Ducato L4H3 Maxi

Tolv mått som måste tas i bilen innan ritningarna kan bli konstruktionsritningar.
Fyll i kolumnen **Uppmätt** och commita — då uppdaterar vi ritningarna efter dina värden.

**Ta med:** måttband, maskeringstejp, tuschpenna, mobilkamera.

**Metod:** markera varje stolpe och ribba på plåten med tejp medan du mäter. Då har du kartan kvar när du börjar isolera. Fotografera varje vägg med tejpmarkeringarna synliga.

---

## Höjder (från durk)

| # | Mät | Hur | Arbetsvärde | Uppmätt |
|---|---|---|---|---|
| 1 | Nedre balkens överkant | Från durk upp till där dubbla plåten slutar | ≈400 mm | |
| 2 | Mittbalkens läge | Från durk upp till mittbalkens centrum (midjelinjen) | ≈1 150 mm | |
| 3 | Övre balkens underkant | Från durk upp till takrailens underkant | ≈1 950 mm | |

**Bekräftat ur manual — behöver ej mätas:** lastförankring 775 mm, skjutdörrens överkant 1 520 mm, tak 2 172 mm.

---

## Stolpar och fack

| # | Mät | Hur | Arbetsvärde | Uppmätt |
|---|---|---|---|---|
| 4 | Stolplägen vänster sida | Från B-stolpen bakåt, centrum till centrum, alla stolpar | ≈1 150 / 2 300 / 3 300 mm | |
| 5 | Stolpbredd | Hur bred varje stolpe är | ≈60 mm | |
| 6 | Fack framför skjutdörren | B-stolpe → dörröppningens framkant | ≈530 mm | |
| 7 | Fack bakom skjutdörren | Dörröppningens bakkant → nästa stolpe | ≈1 350 mm | |
| 8 | Styrskenans utsträckning | Öppna skjutdörren helt — hur långt bakåt når den? | ≈1 250 mm | |

> **Punkt 4 och 5 är de viktigaste av alla.** Flarens urtag är 1 295 mm brett. Med arbetsvärdena skulle det skära genom stolpe P3. Mät innan du beställer flaren.

---

## Tak och golv

| # | Mät | Hur | Arbetsvärde | Uppmätt |
|---|---|---|---|---|
| 9 | Takribbornas delning | Mät varje ribba **inifrån**, från B-stolpen bakåt, centrum till centrum | ≈1 150 / 1 150 / 1 000 / 770 mm | |
| 10 | Golvets tvärbalkar | Känn efter under golvplåten, eller mät under bilen | — | |

> **Punkt 9 avgör takluckorna.** Takräckesfästena visar inte alla ribbor, så mät inifrån. Använd fästena som kontroll: enligt manualen sitter de med 1 620 / 509 / 716 / 576 mm mellanrum på L4H3.

---

## Hjulhus och bredd

| # | Mät | Hur | Arbetsvärde | Uppmätt |
|---|---|---|---|---|
| 11 | Hjulhusets plåtmått | Bredd, djup och höjd över durk — båda sidor | ≈900 × 330 mm | |
| 12 | Invändig bredd | Mellan plåtarna vid midjelinjen, mitt i bilen | 1 870 mm | |

**Notera däckdimension** (225/70 R15 C eller 225/75 R16 C) — den avgör hjulets rörelseutrymme enligt manualens tabell. Maxi med bred spårvidd och 16 tum kräver Z = 460 mm.

---

## Efter mätningen

När värdena är ifyllda ska följande uppdateras:

- [ ] `docs/struktur/strukturkarta.html` — alla ARBETSVÄRDE ersätts med uppmätta
- [ ] Flarens genomförbarhet avgörs (punkt 4 + 5)
- [ ] Takluckornas placering låses mot ribbdelningen (punkt 9)
- [ ] `docs/planlosning/planlosning.html` — planvy, garage och elvägg ritas om med uppmätta mått
- [ ] Elplattans och batteriets plats kontrolleras mot verkligt hjulhusmått (punkt 11)
- [ ] Viktbudgeten stäms av mot registreringsbeviset (tjänstevikt)
