# Demokratins väg – rösträtt och folkhem, historia åk 7–9

Demokratins väg – rösträtt och folkhem, historia åk 7–9 is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://demokratinsvag.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/demokratinsvag

> Demokratiseringen i Sverige åk 7–9: en scen ritas i kod och eleven trycker på rätt ruta på tidslinjen 1900–1970, eller på rätt kort om vad reformerna betydde. Förinspelad röst, ingen talsyntes.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Demokratiseringen i Sverige åk 7–9: en scen ritas i kod och eleven trycker på rätt ruta på tidslinjen 1900–1970, eller på rätt kort om vad reformerna betydde. Förinspelad röst, ingen talsyntes.

![Demokratins väg – rösträtt och folkhem, historia åk 7–9](public/kort.png)

**Spela:** https://demokratinsvag.skolappar.org · **På Skolappar:** [skolappar.org/app/demokratinsvag](https://www.skolappar.org/app/demokratinsvag) · öppen källkod (MIT)

## Om appen

Demokratins väg tränar demokratiseringen i Sverige och framväxten av välfärdssamhället – historia åk 7–9 (HI.7-9.3.1).

Varje uppgift börjar med en scen som ritas i koden och en mening som står skriven och läses upp. I nivå 1 och 2 trycker eleven på rätt fack på en tidslinje från 1900 till 1970: allmän rösträtt för män 1909, beslutet om allmän och lika rösträtt 1919, första valet med kvinnlig rösträtt 1921, Brantings regering 1920, krisuppgörelsen 1933, Saltsjöbadsavtalet 1938, barnbidraget 1948, sjukförsäkringen 1955, ATP 1959 och grundskolan 1962. I nivå 3 väljer eleven bland tre kort vad reformerna betydde: rösträtten, folkhemmet, förhandlingarna på arbetsmarknaden, pensionen och kvinnorörelsen (LKPR).

Nivå 1 har välkända reformer med ett tydligt årtionde. Nivå 2 lägger besluten nära varandra i tid, så eleven måste kunna ordningen. Nivå 3 går från årtal till innebörd. 15 uppgifter, en stjärna per uppgift som klarats utan fel. Fel kostar inget: första felet ger en ledtråd, efter två försök lyser rätt ruta och eleven går vidare.

All text står också skriven, så appen fungerar med ljudet avstängt. Rösten är inläst i förväg (OmniVoice) och det finns ingen webbläsartalsyntes i koden. Inga konton, ingen reklam, inga länkar ut och inga uppgifter om barn.

## Läroplanen

Demokratins väg följer Lgr22 och tränar det här centrala innehållet:

- **Historia, åk 7–9 – Demokratisering och ökad globalisering, cirka 1900 till nutid:** Demokratiseringen i Sverige och framväxten av välfärdssamhället. Bildandet av politiska partier, nya folkrörelser, till exempel kvinnorörelsen, och kampen för allmän rösträtt för kvinnor och män. Kontinuitet och förändring i synen på kön, jämställdhet och sexualitet. (HI.7-9.3.1)

## Om Skolappar

Demokratins väg är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Demokratins väg körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
