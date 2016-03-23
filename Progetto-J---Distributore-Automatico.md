Realizzazione di un sistema per la gestione di un distributore automatico di bevande. Il sistema dovrà simulare (tramite interfaccia testuale e grafica) il comportamento del distributore nei confronti dei clienti. Inoltre dovrà comunicare con un sistema remoto di gestione inviandogli statistiche.

Altri elementi:
* gestione di bevande con preparato solubile, tramite capsule o con caffè macinato al momento;
* configurazione (tramite interfaccia remota) della miscela dei prodotti e delle regolazioni di temperatura, etc.;
* monitoraggio dei livelli dei prodotti e richiesta tramite il sistema remoto di ricarica.

## CASI D'USO

* [Acquisto Prodotto (PRINCIPALE)](use-case-buy-product)

CASO D'USO Distributore automatico  
1. Il cliente seleziona un prodotto da comprare.  
2. Il cliente preme il pulsante con numero corrispondente al prodotto desiderato.  
3. Il sistema presenta il numero selezionato con il prezzo del prodotto.  
4. Il cliente introduce i soldi.  
5. Il cliente seleziona di nuovo il prodotto desiderato.  
6. Il sistema autorizza l'acquisto.  


Alternativa: Il cliente non introduce soldi sufficienti  
Il sistema presenta la somma inserita e rimane in attesa   

Alternativa: Il cliente introduce più soldi del necessario 
Il sistema dà il resto .  

