# Sikkerhetsbrief

En skill som lager en daglig brief på norsk bokmål om cybersikkerhet, AI, personvern, regelverk og store driftsavbrudd. Briefen bygger bare på åpne kilder: NSM, CISAs katalog over aktivt utnyttede sårbarheter (KEV), CERT-er, leverandørvarsler, NRK og andre norske og internasjonale medier.

Briefen lages i fire steg:

1. Et skript henter ferske saker fra RSS-feeds og KEV-katalogen.
2. En kurator velger sakene som betyr noe for en norsk virksomhet.
3. En skribent skriver dem på klar norsk, med kilder.
4. En redaktør kutter og retter.

Resultatet er en brief i Markdown med «Dagens viktigste», saker per tema, «Patch nå», konkrete tiltak for norske virksomheter og «Å følge med på».

## Installer

### Som plugin i Claude Code (anbefalt)

Repoet er både en plugin og sin egen markedsplass. I Claude Code skriver du:

```
/plugin marketplace add krigarkongan/sikkerhetsbrief
/plugin install sikkerhetsbrief@sikkerhetsbrief
```

Fra terminalen:

```bash
claude plugin marketplace add krigarkongan/sikkerhetsbrief
```

```bash
claude plugin install sikkerhetsbrief@sikkerhetsbrief
```

Oppdater senere med `claude plugin update sikkerhetsbrief@sikkerhetsbrief`.

### Som vanlig skill

Kopier mappen `skills/sikkerhetsbrief/` til skill-mappen din:

```bash
cp -R skills/sikkerhetsbrief ~/.claude/skills/
```

Du kan også pakke mappen som en zip-fil og laste den opp som skill der du bruker den.

## Bruk

Be om briefen med vanlige ord, for eksempel:

- «Lag dagens sikkerhetsbrief.»
- «Hva har skjedd innen sikkerhet siden i går? Vi er en kommune som bruker Microsoft 365 og Fortinet.»
- «Gi meg en ukesoppsummering om personvern.»

Som plugin kan du også starte den direkte med `/sikkerhetsbrief:sikkerhetsbrief`.

Henteskriptet kan også kjøres alene:

```bash
python3 skills/sikkerhetsbrief/scripts/hent_kandidater.py --timer 30
```

## Krav

- Python 3.9 eller nyere, bare standardbiblioteket.
- Nettilgang til feedene. Uten den bruker skillen websøk i stedet.
- Ingen API-nøkler, ingen kontoer og ingen innlogging.

## Kilder og personvern

Kildene og lenkereglene står i [`skills/sikkerhetsbrief/scripts/kilder.json`](skills/sikkerhetsbrief/scripts/kilder.json). Skriptet lenker bare til domener på listen. Lekkasjesider, limesider og lenkeforkortere er alltid stengt ute.

Skriptet sender ingen data om deg noe sted. Det leser bare offentlige feeds og identifiserer seg som `sikkerhetsbrief-skill/1.0`.

Briefen lages automatisk. Sjekk kildene før du handler på den.

## Lisens

MIT. Se [LICENSE](LICENSE).
