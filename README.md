# entfloskeln

Ein Skill für Claude, der deutsche Texte klar und menschlich macht. Er findet typische Spuren von KI-Schreiben und von Bürodeutsch und schreibt sie um: Gedankenstriche, „nicht X, sondern Y“, Kurzwort-Substantive, Strohmann-Argumente, Dreierlisten, aufgeblasene Bedeutung, LinkedIn-Stakkato und vieles mehr. Was der Text sagt, bleibt gleich. Zitate, Zahlen und Schlussfolgerungen fasst er nicht an.

## Was er kann

- **Prüfen:** zeigt die Stellen und begründet sie, ändert nichts.
- **Überarbeiten:** gibt den fertigen Text zurück.
- **In meinen Ton bringen:** macht aus einer steifen Mail eine, die nach dir klingt.

Die Muster sind in sechs Gruppen sortiert, von der Gedankenführung bis zur Form. Jedes Muster hat eine Stufe: „immer“, „wenn gehäuft“ oder „im Zusammenhang“. So greift der Skill bei echten Ärgernissen jedes Mal ein, lässt aber einzelne harmlose Treffer stehen.

## Einrichten

Für Claude Code:

```
git clone https://github.com/Julelabs/entfloskeln ~/.claude/skills/entfloskeln
```

Danach kennt jede neue Session den Skill. Aufrufen mit `/entfloskeln` oder einfach mit „entfloskel das mal“.

## Deine eigene Stimme

Ohne weitere Einstellungen schreibt der Skill in einem persönlichen, direkten Grundton. Wenn er nach dir klingen soll:

1. Kopiere `stimme-vorlage.md` nach `stimme.md` und fülle aus, was auf dich zutrifft.
2. Leg zwei, drei eigene Texte in einen Ordner `stilproben/`, am besten aus verschiedenen Gattungen.

Beides steht in der `.gitignore` und bleibt privat.

## Herkunft und Lizenz

Von Julia Breyer. Angeregt durch den englischen Skill [humanizer](https://github.com/blader/humanizer) von blader (Siqi Chen). Aufbau und einige Muster stammen von dort, Gruppierung, Gewichtung, eigene Muster und die deutsche Wortliste sind neu. Quellen für die Wortliste stehen in `HERKUNFT.md`.

MIT-Lizenz, siehe `LICENSE`.
