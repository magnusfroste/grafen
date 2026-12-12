# Grafen

Skriv en funktion och se grafen direkt. Panorera, zooma, läs av värden och hitta nollställen och skärningspunkter.

![Grafen](public/kort.png)

**Spela:** https://grafen.skolappar.org · **På Skolappar:** [skolappar.org/app/grafen](https://www.skolappar.org/app/grafen) · öppen källkod (MIT)

## Om appen

Grafen är ett ritytor-verktyg för gymnasiematematiken. Skriv en funktion – till exempel 2x^2-8 eller 3(x+1) – och grafen ritas direkt. Du kan ha upp till tre funktioner samtidigt och slå av och på dem.

Dra för att flytta, nyp eller scrolla för att zooma, och tryck i grafen för att läsa av en punkt med funktionens värde. Verktyget räknar ut nollställen och skärningspunkter inom det synliga intervallet, och en tabell visar värden för jämna steg.

Uttrycken tolkas lokalt i webbläsaren: komma eller punkt som decimaltecken, pi, e, ln, log, sqrt, sin, cos och tan. Felaktig inmatning ger en tydlig svensk förklaring i stället för en krasch.

Gratis, ingen inloggning, inga kakor. Fungerar på iPad, dator och mobil.

## Läroplanen

Grafen följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Samband och förändring:** Räta linjens ekvation och förändringstakt. Användning av räta linjens ekvation för att beskriva samband. (MA.7-9.5.4)
- **Matematik, åk 7–9 – Samband och förändring:** Funktioner och hur de används för att beskriva samband och förändring samt undersöka förändringstakt. Hur funktioner uttrycks i form av grafer, tabeller och funktionsuttryck. (MA.7-9.5.5)

## Om Skolappar

Grafen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Grafen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Plotta upp till tre funktioner** samtidigt, i blått, cerise och petrol.
- **Pan och zoom**: dra med ett finger, nyp med två, scrolla på datorn eller använd + / −.
- **Läsa av**: tryck i grafen och få punkten (x, y) med två decimaler, plus värdet på varje
  inritad funktion i den punkten.
- **Värdetabell** för valt x-intervall och steg.
- **Nollställen** för vald funktion i det synliga intervallet (upp till fem).
- **Skärningspunkter** mellan två valda funktioner.
- Allt sparas lokalt i webbläsaren (`grafen-v1`) – uttryck och vy finns kvar nästa gång.

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
npm test         # självtest av parser och numerik (node scripts/selftest.mjs)
```

Kräver Node 22 eller senare.

## Så skriver du uttryck

| Du skriver | Betydelse |
|---|---|
| `x^2 - 4` | x i kvadrat minus fyra |
| `2x + 1` | implicit multiplikation |
| `3(x+1)` | tre gånger parentesen |
| `(x+1)(x-2)` | två parenteser multiplicerade |
| `sin(x)`, `cos(x)`, `tan(x)` | trigonometri i radianer |
| `sqrt(x)`, `abs(x)` | kvadratrot, absolutbelopp |
| `ln(x)`, `log(x)`, `exp(x)` | naturlig logaritm, tiologaritm, e^x |
| `e`, `pi` (eller `π`) | konstanterna |
| `1,5x` eller `1.5x` | decimalkomma och decimalpunkt går lika bra |

Prioritet: `^` binder hårdast och är högerassociativ, så `-x^2` betyder `-(x^2)` och
`2^3^2` betyder `2^(3^2)`. Funktioner kräver parentes: skriv `sin(x)`, inte `sin x`.

## Så hittas nollställen och skärningspunkter

Grafen provar funktionen i täta steg över det synliga x-intervallet och letar teckenbyten.
Varje teckenbyte förfinas med bisektion till ungefär 13 värdesiffror. Nollställen där kurvan
bara tangerar axeln (som `x^2`) hittas genom att minimera |f| kring lokala minima. Poler som
`1/x` och `tan(x)` sållas bort genom att kräva att funktionsvärdet verkligen är nära noll –
annars hade varje lodrät asymptot setts som ett nollställe.

Skärningspunkter räknas som nollställen till `f(x) - g(x)`.

## Integritet

- Ingen spårning, inga kakor, ingen analys, inget konto.
- Inga anrop till externa servrar. Typsnittet Fredoka ligger i appen (`public/fonts/`);
  `@fontsource/inter` följer med för etiketterna i grafen. Inga typsnitt hämtas utifrån.
- Det enda som sparas är dina uttryck och din vy, i `localStorage` under nyckeln `grafen-v1`.
  Rensa webbläsardata så är det borta.

## Docker

```bash
docker build -t grafen .
docker run --rm -p 8080:8080 grafen
```

Bygget serveras av nginx på port 8080 med `deploy/nginx.conf`.

## Struktur

```
src/
  App.tsx              gränssnitt: funktionslista, verktygspanel, avläsning
  components/Plot.tsx  canvas, pan, zoom, knappar
  lib/expr.ts          egen uttrycksparser (tokenizer → AST → closures)
  lib/numeric.ts       nollställen och skärningspunkter (bisektion)
  lib/plot.ts          koordinatsystem, rutnät, ritning
  lib/format.ts        svensk talformatering
  lib/storage.ts       localStorage (grafen-v1)
scripts/selftest.mjs   självtest utan webbläsare
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
