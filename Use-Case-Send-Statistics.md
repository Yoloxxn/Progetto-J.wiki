# CASO D'USO - Invio statistiche

1. Il sistema dopo aver erogato registra i dati dell'erogazione: data e ora, prodotto, ingredienti e temperatura di erogazione(se riuscita), stato (riuscita/fallita), desc fallimento (se fallita).
  1. Ogni 5 erogazioni effettua una chiamata al sistema remoto per comunicare i dati registrati.

**Alternativa 1**: in caso di errore di comunicazione il sistema attende le prossime 5 erogazioni prima di effettuare un'altra comunicazione.