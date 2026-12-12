# Reaktionskedjan

Reaktionskedjan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://reaktionskedjan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/reaktionskedjan

> Fyll i det ämne som fattas i varje led av en kemisk kedja: svavel till svavelsyra, kväveoxider till salpetersyra, surt regn som möter kalk. Varje led måste stämma atom för atom.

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

Fyll i det ämne som fattas i varje led av en kemisk kedja: svavel till svavelsyra, kväveoxider till salpetersyra, surt regn som möter kalk. Varje led måste stämma atom för atom.

![Reaktionskedjan](public/kort.png)

**Spela:** https://reaktionskedjan.skolappar.org · **På Skolappar:** [skolappar.org/app/reaktionskedjan](https://www.skolappar.org/app/reaktionskedjan) · öppen källkod (MIT)

## Om appen

Reaktionskedjan tränar det som är svårast i kemin på högstadiet: att följa ett ämne genom flera reaktioner och inse att produkten i ena ledet är utgångsämne i nästa.

Spelet visar tre led åt gången. I varje led fattas ett ämne (”CaCO₃ + ▢ → CaSO₄ + CO₂ + H₂O”). Eleven trycker på ett ämneskort i brickan och sedan på den tomma rutan – två tryck, ingen dragning. När hela kedjan är fylld trycker eleven på Kör kedjan.

Blir det fel kostar det ingen stjärna. Kedjan visar i stället vilka atomer som fattas (”rätt ämne måste bidra med två syre”), vilket är själva metoden: massbalans. Efter två fel pulserar rätt bricka.

Fyra kedjor, tolv steg:
1. Svavel i luften: S + O₂ → SO₂, 2 SO₂ + O₂ → 2 SO₃, SO₃ + H₂O → H₂SO₄ – vägen till svavelsyran i surt regn.
2. Kväveoxider: N₂ + O₂ → 2 NO, 2 NO + O₂ → 2 NO₂, 3 NO₂ + H₂O → 2 HNO₃ + NO – trafikens bidrag till surt regn.
3. Kalk i sjön: CaCO₃ + H₂SO₄ → CaSO₄ + CO₂ + H₂O, CO₂ + H₂O → H₂CO₃, H₂CO₃ + CaCO₃ → Ca(HCO₃)₂.
4. Blandade led ur alla tre.

Alla reaktioner är massbalanskontrollerade i appens eget test (verify.cjs, 12 steg, 0 fel) och varje steg förklaras med en mening på svenska som också läses upp. Ingen inloggning, inga annonser, inga länkar ut, inga personuppgifter. Fungerar utan ljud (allt står också skrivet) och med ljud avstängt.

## Läroplanen

Reaktionskedjan följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Materiens uppbyggnad, kretslopp och oförstörbarhet visualiserat med hjälp av partikelmodeller. Grundämnen, molekyl- och jonföreningar samt hur ämnen omvandlas genom kemiska reaktioner. Atomer, elektroner och kärnpartiklar. (KE.7-9.1.1)
- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Några kemiska processer i mark, luft och vatten samt deras koppling till frågor om miljö och hälsa, till exempel växthuseffekten, vattenrening och spridning av miljögifter. (KE.7-9.1.4)

## Om Skolappar

Reaktionskedjan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Reaktionskedjan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
