☁️ Firebase in 4 passaggi semplici
Cosa devi fare per OGNI nuovo progetto:
Passo 1 - Crea progetto su Firebase (1 minuto)
Vai su console.firebase.google.com

Clicca "Aggiungi progetto" → dai un nome → Crea

Passo 2 - Attiva il database (30 secondi)
Menu a sinistra → Firestore Database → Crea database

Scegli "Avvia in modalità test" → seleziona eur3 → Abilita

Passo 3 - Prendi le chiavi (30 secondi)
Clicca sull'icona </> (accanto al nome progetto)

Copia l'oggetto firebaseConfig (quello con apiKey, authDomain, ecc.)

Incollalo nel tuo codice HTML (dove c'è scritto const firebaseConfig = {...})

Passo 4 - Pubblica online (1 minuto)
bash
firebase init hosting   # scegli . come cartella
firebase deploy         # pubblica
Fine. Ora hai un link tipo https://tuo-progetto.web.app

Come aggiungere dati dal cellulare?
NON PUOI (con le regole di default). Per sicurezza, Firebase blocca le modifiche dall'app.

Come fare allora?
Opzione A (consigliata): Modifichi i dati dalla console Firebase

Apri il link del tuo progetto su Firebase Console

Vai su Firestore Database → Dati

Aggiungi/modifichi/elimini manualmente

L'app mostra le modifiche al prossimo refresh

Opzione B: Apri la scrittura solo quando devi aggiornare

Vai su Regole di Firestore

Cambia allow write: if false in allow write: if true

Fai le tue modifiche dall'app

Torna a allow write: if false

Opzione C: Aggiungi login Google al progetto (più tecnico)

Riassunto per te
Cosa fare	Quando
Creare progetto su Firebase	All'inizio di ogni nuovo progetto
Prendere le credenziali	Una volta per progetto
Pubblicare su Hosting	Quando vuoi vedere l'app online
Modificare i dati	Dalla console Firebase, non dall'app
La regola d'oro
L'app LEGGE i dati. TU scrivi i dati dalla console.

Così nessuno può rovinarti il database e tu hai il controllo totale.