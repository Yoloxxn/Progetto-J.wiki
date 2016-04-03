# CASO D'USO - Invio richiesta di ricarica

1. Il dispositivo distributore al termine dell'erogazione di un prodotto esegue il check dei livelli degli ingredienti utilizzati.
2. Il dispositivo distributore registra gli ingredienti la cui quantità è al di sotto di una certa soglia.
3. Il dispositivo distributore invia una richiesta di ricarica al sistema di controllo remoto per ogni ingrediente registrato.
4. Il sistema di controllo remoto invia la risposta di registrazione al dispositivo distributore.

Alternativa 1: se il dispositivo distributore non riceve risposta riprova il re-invio della richiesta sino ad un massimo di 3 tentativi.

NOTE: durante il flusso descritto il distributore deve rimanere attivo per la distribuzione.