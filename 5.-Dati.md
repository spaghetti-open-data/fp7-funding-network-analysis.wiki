I dati usati per questo progetto vengono dal portale open data della Commissione Europea. I due files originari, in formato Excel, sono 
* [elenco e caratteristiche dei progetti finanziati nell'ambito del 7° programma quadro](https://open-data.europa.eu/en/data/dataset/cordisfp7projects/resource/ad30f0d8-d528-48c5-9b5e-094288944f51)
* [elenco e caratteristiche delle organizzazioni finanziate nell'ambito del 7° programma quadro](https://open-data.europa.eu/en/data/dataset/cordisfp7projects/resource/0c211271-f36e-4e72-bdf6-ecff371a8306)

Sono stati ripuliti usando OpenRefine ed esportati in CSV. La ripulitura ha consistito in:
* conversione di alcuni campi numerici in stringhe: codici identificativi numerici; date, più facilmente trattabili con le librerie Python. Le date sono poi state convertite in tempo UNIX e caricate sul grafo in quel formato. Il campo date aveva alcune difformità (date indicate con formato mese-giorno-anno, altre con formato anno-mese-giorno e così via). L'eccezione è stata gestita con un'istruzione try/except:pass. 
* eliminazione dal file contenente i progetti dell'indicazione dei partecipanti (ricavabili dal file delle organizzazioni).
* eliminazione dal file delle organizzazioni delle colonne relative ai dati personali dei referenti delle organizzazioni.
* riconciliazione del campo "organisationName" per compattare i diversi modi di scrivere il nome della stessa organizzazione

I files ripuliti sono disponibili nella cartella CSV di questo repo.