# Istruzioni per gli agenti — alexa-sounds

## Build, CI e ripartizione dei compiti

Leggere [CI_RESOURCE_POLICY.md](CI_RESOURCE_POLICY.md) prima di cambiare pipeline o avviare build cloud.

- Assegnazione attuale: **Nessun runner: repository di asset**.
- Curare provenienza, nomi e integrità dei file audio.
- Non introdurre un progetto npm/Rust o una pipeline di compilazione per questo archivio.
- L'agente che modifica il prodotto esegue i controlli pertinenti; chi modifica la CI mantiene comandi, cache e criteri di release coerenti con questa assegnazione.
- Per sole modifiche documentali, verificare il diff e i riferimenti: non ricompilare né ripubblicare il prodotto.
- GitHub resta la sorgente canonica. Non duplicare build su più provider e non attivare runner a pagamento o un fallback automatico quando termina la quota.
