Welcome to the Progetto-K20 wiki!
REQUISITI FUNZIONALI
Requisiti utente
• Il gestore deve registrarsi e autenticarsi prima di accedere al portale.

• Il gestore deve scegliere il tipo di torneo prima di crearlo.

• Il gestore può creare uno o più tornei.

• Il gestore può iscrivere una o più squadre al torneo.

• Il gestore deve poter registrare tutti i dati di una o più squadre.

• Il gestore deve poter memorizzare tutti i dati dei giocatori per ogni squadra.

• Il gestore deve inserire i risultati delle partite al termine di ogni giornata/turno.

• Il tifoso deve poter visualizzare tutte le informazioni relative ad un determinato torneo.

Requisiti di sistema
• Il torneo può essere di tre tipi: all’italiana, ad eliminazione diretta, misto.

• In un torneo non possono esserci squadre con lo stesso nome.

• Un torneo deve avere un numero prestabilito di partecipanti: un numero pari compreso tra 4 e 16 (all'italiana) e 4, 8 o 16 (ad eliminazione diretta, misto).

• Il calendario è un insieme di giornate e viene generato in maniera casuale.

• Ogni giornata è identificata da un numero.

• La classifica è generata sulla base dei punti di una squadra e in caso di parità di punti viene considerata la differenza reti.

• Ogni partita ha una data e ora di inizio.

• Di ogni partita conclusa bisogna conoscere risultato e relativo vincitore.

REQUISITI NON FUNZIONALI
Requisiti del prodotto
• L’interfaccia utente deve essere realizzata con semplici pagine, potendosi spostare facilmente da una pagina all’altra.

• Il sistema deve essere leggero e veloce, non deve occupare cioè molto spazio e deve garantire tempi di risposta veloci.

• Il sistema deve poter essere utilizzato da diversi sistemi operativi.

Requisiti organizzativi
• Il linguaggio di programmazione deve essere principalmente Java.

• Deve essere utilizzato un database MySQL.

Requisiti esterni
• Il sistema deve poter essere accessibile da più sistemi diversi anche contemporaneamente.

REQUISITI DI DOMINIO
• Il calendario del torneo viene generato usando l'algoritmo di Berger.

• Tipi di torneo:
a) Il torneo a eliminazione diretta è una categoria di torneo in cui il partecipante che perde un incontro viene immediatamente eliminato dalla competizione. E' composto da un tabellone che si compone di vari turni in base al numero iniziale di partecipanti: al completamento di ogni turno, un determinato numero di partecipanti è eliminato fintanto che l'unico partecipante rimasto si aggiudica la vittoria finale.

b) Il torneo all'italiana è una particolare formula delle competizioni con più di due partecipanti, che prevede lo svolgimento di incontri diretti tra tutti i partecipanti in tutti gli abbinamenti possibili. E' composto da un girone che si compone di varie giornate. Per ogni giornata, sono assegnati punti il cui numero varia in funzione dei risultati: normalmente, la squadra sconfitta non riceve alcun punto, la squadra vincente riceve tre punti mentre in caso di parità entrambe le formazioni ottengono un punto.

c) Il torneo misto è articolato su più fasi: un girone seguito da turni ad eliminazione diretta.