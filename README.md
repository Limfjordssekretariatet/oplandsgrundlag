# Oplandsgrundlag

Præberegnet hydrologisk grundlag til QGIS-pluginnet **Automatisk udfyldning af
N-regneark (LIMF)**, som beregner vandløbsoplande og direkte opland til
vådområdeprojekter.

Selve grundlaget ligger som **[releases](../../releases)** — ét zip-arkiv pr.
vandløbsopland. Dette repo indeholder kun beskrivelsen.

## Hvorfor

Konditioneringen af terrænet og beregningen af strømningsretninger afhænger kun
af terrænet og parametrene — ikke af hvor projektområdet ligger. Den kan derfor
laves én gang pr. opland og genbruges af alle projekter deri. For et projekt
betyder det sekunder i stedet for at hente en terrænmodel og konditionere den
forfra, hver gang.

## Hvad en flise indeholder

| Fil | Indhold |
|---|---|
| `00_dem_analyse.tif` | Terrænet i 2 m, før konditionering |
| `01_dem_hydro.tif` | Hydrologisk konditioneret terræn — strømningsvejene er beregnet på det |
| `02_d8_pointer.tif` | D8-strømningsretning |
| `02_d8_akkumulering.tif` | D8-akkumulering, i celler |
| `02_streams.tif` | Det beregnede vandløbsnet |
| `Channel_Networks.gpkg` | Strømningsvejene som linjer, med Strahler-orden i `ORDER` |
| `daekning.gpkg` | Det område flisen dækker |
| `manifest.json` | Parametre, træfprocent og dækning af de kortlagte vandløb |

`index.json` i hvert release er fortegnelsen: pluginnet henter den først, finder
den flise der dækker projektområdet **og** er beregnet med brugerens egne
parametre, og henter kun den ene.

## Sådan er det beregnet

Terrænet kommer fra DHM/Terræn i 0,4 m, aggregeret til 2 m med middel. Derefter:

1. Vandflader vippes umærkeligt mod deres udløb — helt flade flader kvæler
   breaching, og maskering ville fjerne landskabets udløb.
2. DHM/Hydros tilpasningslinjer påtrykker deres koter, så broer og
   rørunderføringer ikke bliver kunstige vandskel.
3. Det kortlagte vandløbsnetværk brændes ind med påtvunget monotont fald.
4. Breaching før fill — ren fill laver plateauer med vilkårlig strømningsretning,
   og i dansk lavland bliver oplandsgrænserne så algoritmeartefakter.
5. D8-strømningsretning og -akkumulering.

Strømningsvejene udvides så de dækker de kortlagte vandløb hele vejen —
akkumuleringstærsklen stopper ellers nettet i toppen af hvert forløb — og klippes
til oplandets eget opstrøms-areal, så nabooplandenes vandløb ikke følger med.

Hver flise er kontrolleret mod det kortlagte netværk. `manifest.json` indeholder
både træfprocenten (falder modellens vandveje sammen med de kortlagte?) og
dækningen (når nettet hele vejen op ad hvert forløb?).

## Forbehold

- **Oplandene er hydrologisk komplette inden for `daekning.gpkg`.** Et
  projektområde der ikke ligger helt inden for det, skal ikke bruge flisen —
  pluginnet afviser den selv og konditionerer terrænet lokalt i stedet.
- **Kloak- og regnvandsoplande er ikke med.** I byområde følger vandet rør,
  ikke terræn.
- **Fordelingen mellem direkte og vandløbsopland afhænger af hvor fuldstændigt
  det kortlagte vandløbslag er.** Tilløb der ikke findes i laget, tæller som
  direkte opland.

## Kilder

- DHM/Terræn, Dataforsyningen (Styrelsen for Dataforsyning og Infrastruktur)
- AIS-vandløbsnetværket
- DHM/Hydro, hydrologiske tilpasningslinjer

## Version

Grundlagsversionen står i `index.json` og i hver flises `manifest.json`.
Pluginnet bruger kun fliser med den version det selv forventer — ændres
beregningen, udgives et nyt release, og gamle fliser bliver ikke taget i brug ved
en fejl.
