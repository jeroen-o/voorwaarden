# TAF — ORV, woonlastenbeschermer, inkomensverzekering & AOV

Documentatie en correspondentie met Jeroen van Lierop (Productmanager TAF, j.vanlierop@taf.nl), naar aanleiding van het opvraagverzoek van Blinqx V&H. Doorgestuurd via Antoine Barkel → Jeroen van Lierop.

**Let op:** dit zijn **mailwisselingen** (PDF's van Outlook-threads), geen officiële polisvoorwaardendocumenten zelf — de genoemde voorwaarden/productkaarten staan achter links naar `taf.nl` en het TAF Tussenpersoon Portaal, die niet zijn bijgevoegd als los bestand. Zie [`documentenoverzicht.md`](./documentenoverzicht.md) voor de volledige lijst met documentcodes/versies zoals door TAF aangeleverd.

## Verloop

1. **8 nov 2026** — Blinqx vraagt bij TAF (via Antoine Barkel) documentatie op voor ORV, woonlastenbeschermer, inkomensverzekering + API-mogelijkheden.
2. **9 nov 2026** — Jeroen van Lierop (TAF) stuurt een volledig overzicht van actuele productdocumentatie (polisvoorwaarden, productkaarten, beroepenlijsten) per verzekeraar/variant, plus API-documentatie (Premium Calculator, Application Form Validator).
3. **12 nov 2026** — Blinqx (Jeroen Oversteegen) stelt 21 concrete controlevragen naar aanleiding van tegenstrijdigheden tussen polisvoorwaarden, productkaarten, beroepenlijsten en API-documentatie.
4. **13 nov 2026** — TAF beantwoordt alle 21 punten (zie tabel hieronder), erkent een aantal fouten/verouderde vermeldingen in productkaarten en kondigt correcties aan.
5. **30 nov 2026** — Aanvullend antwoord op de openstaande API-vragen (punt 19–21) + bevestiging van toegang tot de Premium Calculator via de API-url in de documentatie.

## Beantwoorde controlevragen (9–30 nov 2026)

| # | Onderwerp | Vraag (samengevat) | Antwoord TAF |
|---|---|---|---|
| 1 | ORV-productkaart | Kenmerken (voortzetting na echtscheiding, combinatiedekking BNP Personal, stijgende dekking QL Personal, gedeeltelijke verpanding, gegarandeerde premie) niet teruggevonden in polisvoorwaarden — waar vastgelegd? | Dit zijn administratieve/verzekeraarsafhankelijke mogelijkheden, los van de contractuele productkenmerken. |
| 2 | Premievrijstelling AO | Aanvullende voorwaarden noemen alleen oudere ORV-versies in de kop — gelden ze ook voor actuele Personal/Special-varianten? | Ja, mogelijk bij alle actuele Personal- en Special-varianten van Chubb, iptiQ en Quantum Leben. Oudere versienummers in de kop beperken dit niet. |
| 3 | Precies 80% AO | Staffel "45% tot 80%" en "meer dan 80%" — wat geldt bij precies 80%? | Hoogste categorie: **100% premievrijstelling**. Huidige formulering is onduidelijk bevonden; wordt bij Legal voor verduidelijking neergelegd. |
| 4 | Zurich Special, verkorte premieduur | Geen gelijkblijvende dekking bij Special; premieduur bij looptijd van precies 15 jaar? | Bevestigd: bij <15 jaar loopt premieduur 5 jaar korter; bij precies 15 jaar wordt premieduur met 1/3 verminderd; systematiek geldt ook >15 jaar. |
| 5 | Nieuwe BNP ORV-tarieven | Ingangsdatum en variabelen (Personal/Special/Woongarant)? | Betreft Personal, Special en Woongarant, incl. gelijkblijvende dekkingen. BNP is "deze week" live gegaan. |
| 6 | Link BNP Personal | Link naar polisvoorwaarden BNP ORV 06-2023 werkt niet (`.pdf.pdf`-typefout). | Erkend, polisvoorwaarden recent aangepast en weer online. |
| 7 | Maandlastbeschermer aanvangs-/eindleeftijd | Productkaart (62 jr/70 jr, gekoppeld aan Quantum Leben) vs. voorwaarden (IPT MLB: "jonger dan 62 jaar"; QL MLB: geen aanvangsleeftijd genoemd) | Voor zowel iptiQ als Quantum Leben geldt: verzekerde <62 jr bij aanvang, max. eindleeftijd 70 jr. Documentatie wordt hierop gecontroleerd/verduidelijkt. |
| 8 | Uitkeringsgrens Maandlastbeschermer | Productkaart ">35%" vs. voorwaarden "gelijk aan of meer dan 35%" | Juiste grens: **35% of meer**. Productkaart wordt aangepast. |
| 9 | Verhuizen/woonlasten | Invloed van adreswijziging op uitkering? | Adreswijziging op zich heeft geen invloed op premie/lopende uitkering; gewijzigde woonlasten kunnen relevant zijn, woonlastgegevens kunnen bij claim worden opgevraagd. Toelichting in productkaart wordt verduidelijkt. |
| 10 | Verkorte premiebetalingsduur | Alleen bij iptiQ, niet bij Quantum Leben? | Nee — premiebetaling stopt 6, 12 of 24 maanden vóór einddatum bij **beide** (iptiQ én Quantum Leben), afhankelijk van eigenrisicoperiode. |
| 11 | Beroepenlijst (TAF-LBBAO-MLB-20180710) actueel? | — | Ja, de publiek getoonde lijst is altijd de meest actuele. |
| 12 | Inkomensbeschermer: min. 75% + jaarlijkse inkomenscheck | Niet in IPT TIB 01-2025 — waar vastgelegd? | Dit zijn service-/acceptatieonderdelen, geen zelfstandige/absolute aanspraken uit de polisvoorwaarden. Vanaf 1 dec. weer mogelijk vanaf 70% via de nieuwe InkomensBeschermer. |
| 13 | Uitkering 2e ziektejaar | Hoe werkt de optionele dekking precies? | Uitkering kan al vanaf 1e ziektejaar lopen (optionele dekking), recht op uitkering zolang verzekerde niet arbeidsgeschikt is volgens wettelijke re-integratieregels; WIA-toekenning wordt pas relevant na de eerste 104 ziekteweken. |
| 14 | Vernieuwde Inkomensbeschermer (Squarelife) | Wanneer beschikbaar, wat verandert er? | Aangekondigd 19 okt 2026 (ticket #Q202626733, roadmap IT-34856); gaat **1 december 2026** live. Geen aanvullende technische productinfo nodig volgens Blinqx. |
| 15 | Maandlastbeschermer Zelfstandige: beroeps- vs. passende arbeid | Beroepenlijst zegt "altijd passende arbeid" | Eerste jaar: beroepsarbeidsongeschiktheid; daarna: passende arbeid. Beroepenlijst bepaalt alleen of/met welke beperking beroeps-AO wordt geaccepteerd, wijzigt de claimbeoordeling zelf niet. |
| 16 | GoedGezekerd AOV verhoging: 3 of 6 maanden? | Voorwaarden art. 7.2 vs. productkaart | Voorwaarden (**3 maanden**) zijn juist; productkaart (6 mnd) wordt gecorrigeerd. |
| 17 | BasisGezekerd AOV nog actueel (voorwaarden uit 2017, geen productkaart)? | — | Wordt niet meer regulier actief aangeboden; alleen nog als alternatief bij specifieke AOV-aanvragen zonder andere oplossing. |
| 18 | Schorsing bij premieachterstand "vanaf de ingangsdatum" — bedoeld de premievervaldag? | — | Beoordeling o.b.v. premieachterstand op moment van ontstaan AO; formulering wordt nog eens gecontroleerd op duidelijkheid/aansluiting bij incasso-/claimproces. |
| 19 | API: authenticatie, productie-URL, foutcodes ontbreken in documentatie | — | **Premium Calculator:** geen authenticatie, open. **Application Form Validator:** productie-URL pas verstrekt na geslaagde testimplementatie. Foutmeldingen (bijv. "Het maximale verzekerde bedrag is 6000000") worden verduidelijkt. Documentatie wordt aangevuld met authenticatiemethode, productie-URL, fout-/resultaatcodes en technische implementatie-info. |
| 20 | AFV ondersteunt alleen ORV/GoedGezekerd/InkomenZeker/BasisGezekerd — hoe worden Maandlastbeschermer/Inkomensbeschermer/Hypotheekbeschermer geautomatiseerd aangevraagd? | — | Op dezelfde manier, met andere variabelen; documentatie wordt hierop aangepast. |
| 21 | Documentatiefouten: Premium Calculator noemt nog CL/CLS-varianten (verouderd); AFV-documentatie toont leesbaar test-bearer-token | — | Beide terecht. CL/CLS-verwijzingen worden verwijderd. Test-bearer-token wordt verwijderd/ingetrokken of vervangen; wordt gecontroleerd of het nog actief is. |
| — | Toegang Premium Calculator (premies) | — | Beschikbaar via de API-URL in de documentatie. |

## Aangekondigde wijzigingen richting 2027

- **Nieuwe TAF Inkomensbeschermer met Squarelife Insurance AG** (herverzekeraar: Hannover Re) — live per **1 december 2026**.
- **Beëindiging nieuwe productie Inkomensbeschermer via iptiQ** per 1 december 2026 (bestaande polissen blijven onder oude voorwaarden lopen).
- **Nieuwe BNP ORV-tarieven** voor Personal/Special/Woongarant-varianten (incl. gelijkblijvende dekkingen).

## API

TAF biedt API-functionaliteit voor: premies berekenen/ophalen, beschikbare productvarianten/parameters ophalen, productgegevens verwerken/valideren, beroepen opvragen/verwerken, aanvragen valideren/indienen.

- **Premium Calculator (PrC)** — v0.9.12.0 (documentatie wordt gecorrigeerd: verouderde CL/CLS-verwijzingen worden verwijderd), geen authenticatie vereist.
- **Application Form Validator (AFV)** — v1.0.12, ondersteunt nu: ORV, GoedGezekerd, InkomenZeker, BasisGezekerd. Productie-URL pas na geslaagde testimplementatie. Test-bearer-token in documentatie wordt verwijderd/ingetrokken.
- Polisvoorwaarden, productkaarten en brochures worden **niet** via een aparte documentatie-API ontsloten — alleen via TAF.nl / TAF Tussenpersoon Portaal.
- Contactpersoon technische aansluiting/Blinqx-software: **Milan Akavia**.

## Contact

- **Jeroen van Lierop** — Productmanager TAF, j.vanlierop@taf.nl, 040-7073890
- Interne Blinqx-behandelaars: Antoine Barkel, Rianne Janssen, Alex van Rumpt, Milan Akavia
