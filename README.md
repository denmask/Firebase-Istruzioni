☁️ Firebase in 4 passaggi semplici
Cosa devi fare per OGNI nuovo progetto:
🔥 PASSO 1 - CREA PROGETTO SU FIREBASE (1 minuto)
👉 Vai su console.firebase.google.com
👉 Clicca "Aggiungi progetto" → dai un nome → Crea

🗄️ PASSO 2 - ATTIVA IL DATABASE (30 secondi)
👉 Menu a sinistra → Firestore Database → Crea database

👉 Scegli "Avvia in modalità test" → seleziona eur3 → Abilita

🔑 PASSO 3 - PRENDI LE CHIAVI (30 secondi)
👉 Clicca sull'icona </> (accanto al nome progetto)

👉 Copia l'oggetto firebaseConfig (quello con apiKey, authDomain, ecc.)

👉 Incollalo nel tuo codice HTML (dove c'è scritto const firebaseConfig = {...})

🚀 PASSO 4 - PUBBLICA ONLINE (1 minuto)
bash
firebase init hosting   # scegli . come cartella
firebase deploy         # pubblica
✅ Fine. Ora hai un link tipo https://tuo-progetto.web.app

📱 COME AGGIUNGERE DATI DAL CELLULARE?
⚠️ NON PUOI (con le regole di default)
Per sicurezza, Firebase blocca le modifiche dall'app.

💡 COME FARE ALLORA?
🥇 OPZIONE A (consigliata) - Modifichi i dati dalla console Firebase
👉 Apri il link del tuo progetto su Firebase Console
👉 Vai su Firestore Database → Dati
👉 Aggiungi/modifichi/elimini manualmente
👉 L'app mostra le modifiche al prossimo refresh

🥈 OPZIONE B - Apri la scrittura solo quando devi aggiornare
👉 Vai su Regole di Firestore
👉 Cambia allow write: if false in allow write: if true
👉 Fai le tue modifiche dall'app
👉 Torna a allow write: if false

🥉 OPZIONE C - Aggiungi login Google al progetto (più tecnico)
📋 RIASSUNTO PER TE
🎯 COSA FARE	⏰QUANDO
Creare progetto su Firebase	All'inizio di ogni nuovo progetto
Prendere le credenziali	Una volta per progetto
Pubblicare su Hosting quando vuoi vedere l'app online
Modificare i dati dalla console Firebase, non dall'app
🏆 LA REGOLA D'ORO
📖 L'app LEGGE i dati.
✍️ TU scrivi i dati dalla console.
✅ Perché?
Così nessuno può rovinarti il database e tu hai il controllo totale! 🛡️