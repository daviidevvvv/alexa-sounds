# CI e risorse di build — alexa-sounds

Assegnazione del 23 novembre 2026, basata sul repository al commit `39ddcec611f5`.
Tipo di progetto: Archivio audio.

## Assegnazione operativa

| Compito | Esecuzione |
| --- | --- |
| Provider attuale | Nessun runner: repository di asset |
| Controlli di sviluppo | Controllo nomi, dimensioni e riproduzione dei soli file audio cambiati. |
| Build e pacchetti | Non necessaria: nel tree sono presenti soltanto tre file audio. |
| Pubblicazione | Aggiornamento degli asset già richiesto; nessun packaging automatico. |
| Azure / altri CI aggiuntivi | Non attivati e non assegnati a questo progetto in questa fase. |

## Responsabilità degli agenti

- Curare provenienza, nomi e integrità dei file audio.
- Non introdurre un progetto npm/Rust o una pipeline di compilazione per questo archivio.
- Lavorare sullo stato corrente del branch e conservare modifiche concorrenti; aggiornare questa assegnazione se l'architettura cambia davvero.
- Riutilizzare i controlli esistenti senza ridurre test di sicurezza o affidabilità per risparmiare minuti. Eseguire soltanto le verifiche pertinenti alla modifica; il gate di release rimane completo quando richiesto.

## Verifiche e riferimenti

Non è richiesta una compilazione cloud. Usare le verifiche applicabili indicate sopra e nei documenti del progetto.

## Consumo e decisioni

- Nessun workflow e nessuna esecuzione Actions rilevati. La quota cloud assegnata è zero.
- Le quote GitHub sono condivise dall'account proprietario; eventuali quote Azure sono condivise dall'organizzazione DevOps, non rinnovate per ogni repository.
- Microsoft sarà collegato separatamente. Questo documento non attiva pipeline, abbonamenti o consumo cloud aggiuntivo.
- Se la quota non basta, riportare il blocco e il job necessario; non spostare automaticamente il lavoro su un altro provider o su runner a pagamento.
