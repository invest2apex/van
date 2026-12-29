# CLAUDE.md

## Vad det här är

Dokumentation för ett självbygge av husbil på **Fiat Ducato 35 Maxi L4H3** (2.2 MultiJet3
180 hk, AT8-automat, 3 500 kg som uppviktas till 4 250 kg). Repot innehåller ritningar,
strukturkarta, elschema, bygglista, viktbudget och kostnadskalkyler.

**Det här är inte ett kodprojekt.** Det finns ingen applikation, inga beroenden, inget
byggsteg, inga tester och ingen paketmanager. Behandla innehållet som teknisk
dokumentation: värdena i dokumenten är underlag för att kapa plåt, beställa komponenter
och räkna på axeltryck. Ett fel i en siffra blir ett fel i verkligheten.

Språket i allt innehåll är **svenska**. Mått anges i mm, vikter i kg, priser i kr, med
tunt mellanslag som tusentalsavgränsare (`4 250`, `1 295`). Följ det i alla ändringar.

## Struktur

```
docs/                   publiceras via GitHub Pages
├── index.html          startsida, länkar till alla dokument
├── struktur/           strukturkarta — bärande delar, mått, regler ur Fiats manual
├── el/                 elschema 230V/50Hz, Victron, EU-kabelfärger
├── planlosning/        planlösning och garage i skala (uppdateras efter mätning)
├── ekonomi/            bygglista, totalkostnad, lastfördelning, viktbudget, prisunderlag
├── _arkiv/             föråldrade dokument — läs, men ändra och återanvänd inte
└── .nojekyll           krävs, se nedan
matningar/matprotokoll.md    de tolv mått som ska tas i bilen
kallor/fiat-manual-noteringar.md   avlästa värden ur Fiats påbyggarmanualer
README.md               dokumentstatus, beslut, öppna frågor
```

`README.md` är projektets översikt: revisionstabell över aktuella dokument, tagna beslut,
öppna frågor. **Uppdatera README när ett dokument byter revision eller ett beslut ändras** —
den tabellen är den enda platsen som säger vilken rev som gäller.

## Publicering

GitHub Pages serverar `docs/` från `main` → https://invest2apex.github.io/van/
Push till `main` är publicering. Det finns inget staging-steg.

`docs/.nojekyll` måste ligga kvar. Utan den kör Pages Jekyll, och Jekyll hoppar över
kataloger som börjar med understreck — då blir hela `docs/_arkiv/` en 404.

## Hur dokumenten är byggda

Varje dokument är **en fristående HTML-fil**: `<style>` inline i `<head>`, ritningar som
handskriven inline-SVG, eventuell interaktivitet som inline `<script>` (t.ex.
axeltrycksberäknaren i `lastfordelning.html`). Inga delade CSS-filer, inga byggverktyg,
inga JS-bibliotek. Enda externa resursen är Google Fonts (Barlow Semi Condensed + Inter).

Behåll det så. När du ändrar ett dokument:

- Redigera HTML-filen direkt — inget genereras från någon källa.
- Håll designspråket. Alla filer delar samma `:root`-variabler (`--ink`, `--paper`,
  `--amber`, `--red`, `--green`, `--blue`) och samma komponentklasser (`.board`, `.note`,
  `.note.warn`, `.est`, `.ok`, `.fill`). Kopiera mönstret från en befintlig fil hellre än
  att hitta på ny styling.
- Inför inte ett byggsteg, ett ramverk eller en delad stylesheet utan att fråga.

## ARBETSVÄRDE — den viktigaste konventionen

Bilen är inte uppmätt ännu. Mått som **inte** är avlästa ur Fiats påbyggarmanual är
uppskattningar och märks i texten med `ARBETSVÄRDE` (i HTML: `<span class="est">ARBETSVÄRDE</span>`).

Regler:

- **Ta aldrig bort märkningen från ett värde som fortfarande är uppskattat**, och lägg
  aldrig till ett nytt uppskattat mått utan att märka det.
- Presentera aldrig ett arbetsvärde som manualdata. Bekräftade värden ur manualen
  (lastförankring 775 mm, skjutdörrens överkant 1 520 mm, takhöjd 2 172 mm, invändig
  bredd 1 870 mm) är en annan kategori och ska hållas isär.
- Arbetsvärdena ersätts först när kolumnen **Uppmätt** i `matningar/matprotokoll.md` är
  ifylld. Checklistan sist i det dokumentet listar exakt vad som ska uppdateras när det
  sker — följ den, den är inte uttömmande av misstag utan avsiktligt skriven.
- Det mest kritiska: **stolplägen och stolpbredd** (punkt 4 och 5 i mätprotokollet).
  Flarens urtag är 1 295 mm brett och skulle med nuvarande arbetsvärden skära genom
  stolpe P3. Behandla ingen flare-relaterad siffra som avgjord förrän mätningen är gjord.

## Delade värden måste uppdateras tillsammans

Samma siffra förekommer i flera fristående filer. Det finns ingen enda källa som
propagerar — ändrar du på ett ställe måste du söka igenom repot och ändra på alla.
Exempel som gäller idag:

| Värde | Finns i |
|---|---|
| Totalvikt 3 500 / 4 250 kg | `viktbudget`, `lastfordelning`, `totalkostnad`, `elsystem-priser`, `storkomponenter-priser`, `index.html`, `README.md` |
| Komponentvikter | `viktbudget.html` och `lastfordelning.html` (samma poster, olika vy) |
| Kostnadsscenarier (748/777/962 tkr) | `totalkostnad.html`, `index.html`, `README.md` |
| Elsystemets specifikation (MultiPlus-II 12/3000, 300 Ah) | `elschema-eu`, `bygglista`, `elsystem-priser`, `lastfordelning`, `viktbudget`, `totalkostnad`, `index.html`, `README.md` |
| Sängmått och sängbottens höjd | `planlosning.html`, `bygglista.html`, `README.md` |
| Strukturmått (stolplägen, hjulhus, invändig bredd) | `strukturkarta.html`, `planlosning.html`, `matprotokoll.md`, `fiat-manual-noteringar.md` |

Rutin vid varje måttändring: `grep -r "<gamla värdet>" docs matningar kallor README.md`,
uppdatera alla träffar utom de i `docs/_arkiv/`, och kontrollera att summeringar
(viktbudget, totalkostnad) fortfarande går ihop efter ändringen.

Priser och vikter i bygglistan är underlag för summorna i `totalkostnad.html` och
`viktbudget.html`. Ändrar du en post där, räkna om summan i berörda dokument också.

## Arkivet

`docs/_arkiv/` innehåller dokument som är fel — ritade för L3 i stället för L4, skjutdörr
på fel sida, mått gissade före strukturkartan, revisioner som slagits ihop. De sparas för
historik. **Uppdatera dem inte, korrigera dem inte och citera inte siffror ur dem.**
Om ett arkiverat dokument behöver ersättas, skriv ett nytt i rätt katalog och lämna
arkivfilen orörd.

## Källor och upphovsrätt

Måtten och reglerna kommer ur *Fiat Professional — Converters Manual, Ducato (2017)*
kapitel 2, och *New Fiat Ducato Conversion and fitting-out manual (2008)*. Manualerna är
upphovsrättsskyddade och ligger **inte** i repot och ska inte läggas in. Egna avlästa
värden och noteringar hör hemma i `kallor/fiat-manual-noteringar.md`.

## Säkerhetsrelevant innehåll

Ansvarsfriskrivningen i README (230V av behörig elektriker, gasol och värme av certifierad
installatör, alla mått verifieras mot fordonet före kapning) ska stå kvar och inte tonas
ned. Vid ändringar i elschema, gasol- eller värmeavsnitt: föreslå inget som flyttar
arbetsmoment från certifierad installatör till egenbygge.
