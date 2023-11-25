[feel-it-italian-sentiment)](https://huggingface.co/MilaNLProc/feel-it-italian-sentiment)

Il modello classifica i testi soltanto in due classi (negativo, positivo)

Sul mio dataset second_dataset.csv ha un'accuratezza bassa (0.69).

Ho verificato che il modello classifica erroneramente, come negativi, le seguenti tipologie di messaggi:

* Buongiorno sono utente10 volevo chiedere alcune informazioni relative al servizio5 e dove devo recarmi per poter sbrigare le pratiche relative grazie Giovanni

* Oggetto: Richiesta di Incontro con l'Assessore ai Servizi Sociali Spettabile Assessore Sono Claudia Verdi direttrice del centro sociale "La Fenice" in Piazza Statuto 10. Desidero richiedere un appuntamento per discutere di iniziative a sostegno delle famiglie in difficoltà. Cordiali saluti Claudia Verdi

* Oggetto: Sollecito di Appuntamento per Sviluppo Imprenditoriale Spett.le Assessore Claudia Verdi Sono Paolo Bianchi imprenditore nel settore tecnologico. Desidererei fissare un appuntamento per discutere di incentivi e opportunità per start-up tecnologiche in città. In attesa di un Vostro riscontro invio i miei più cordiali saluti.

...

Essendo stato addestrato su tweet, è probabile che il modello abbia difficoltà su testi più lunghi.

