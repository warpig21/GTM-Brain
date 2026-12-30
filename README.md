# GTM Brain

Una base di lavoro in Markdown per organizzare il go-to-market di un prodotto. Collega le ipotesi sul mercato alle decisioni prese dopo interviste, trattative ed esperimenti.

La repository contiene modelli da compilare, playbook e cinque skill per Claude Code. Le schede sono vuote e i suggerimenti metodologici sono punti di partenza da verificare.

## Come iniziare

1. Crea una copia privata prima di inserire dati di lavoro. Leggi la [guida per Claude Code](CLAUDE.md) se vuoi usare le skill.
2. Descrivi il [prodotto](_brain/context/profile.md) e il [cliente ideale](_brain/context/icp-definition.md). Indica quali affermazioni hai già verificato.
3. Scegli un’[ipotesi sul segmento](_brain/knowledge/icp/hypotheses.md) o un’[ipotesi su un segnale](_brain/knowledge/signals/hypotheses.md). Definisci in anticipo quale risultato ti farebbe cambiare idea.
4. Annota l’esito e aggiorna il [registro delle decisioni](_brain/knowledge/INDEX.md). Mantieni traccia anche delle ipotesi scartate.

## Skill

Apri la cartella principale in Claude Code e chiedi di leggere il documento della skill pertinente. Puoi usare gli stessi documenti anche come guide manuali.

| Skill | Quando usarla |
| --- | --- |
| [setup](_methodology/skills/setup/SKILL.md) | Preparare il contesto iniziale e individuare le informazioni mancanti. |
| [deep-research-gtm](_methodology/skills/deep-research-gtm/SKILL.md) | Verificare una domanda di mercato confrontando fonti e spiegazioni alternative. |
| [gtm-plays-diagnostic](_methodology/skills/gtm-plays-diagnostic/SKILL.md) | Scegliere la prima iniziativa da testare e i criteri per valutarla. |
| [brain-update](_methodology/skills/brain-update/SKILL.md) | Integrare una nuova osservazione e aggiornare lo stato di un’ipotesi. |
| [weekly-update](_methodology/skills/weekly-update/SKILL.md) | Confrontare due periodi e decidere cosa verificare la settimana seguente. |

## Struttura

[`_brain/`](_brain/) raccoglie contesto, contenuti ed evidenze. [`_methodology/`](_methodology/) contiene le procedure per interpretarli e scegliere come agire.

La vista mostra tutte le cartelle e solo i documenti di primo livello di `context/` e quelli di `knowledge/`.

```text
GTM Brain/
├── _brain/
│   ├── content/
│   ├── context/
│   │   ├── personas/
│   │   ├── competitor-radar.md
│   │   ├── icp-definition.md
│   │   ├── offer.md
│   │   ├── positioning.md
│   │   ├── profile.md
│   │   └── value-propositions.md
│   └── knowledge/
│       ├── deals/
│       │   ├── losses.md
│       │   └── wins.md
│       ├── icp/
│       │   ├── confirmed.md
│       │   ├── graveyard.md
│       │   └── hypotheses.md
│       ├── objections/
│       │   └── patterns.md
│       ├── signals/
│       │   ├── confirmed.md
│       │   ├── graveyard.md
│       │   └── hypotheses.md
│       └── INDEX.md
└── _methodology/
    ├── playbooks/
    ├── signals/
    └── skills/
        ├── brain-update/
        ├── deep-research-gtm/
        │   └── references/
        ├── gtm-plays-diagnostic/
        │   └── references/
        ├── setup/
        └── weekly-update/
```

## Origine

La struttura delle cartelle è ispirata a [GTM-Agency di Stefano Martiradonna](https://github.com/stefanomartiradonna/GTM-Agency). I testi, i modelli e le istruzioni delle skill sono stati riscritti per un uso generale.
