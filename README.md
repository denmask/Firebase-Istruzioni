# ☁️ Guida Firebase - Per tutti i tuoi progetti cloud

## Cos'è Firebase

Firebase è una piattaforma di Google che ti permette di aggiungere un **database cloud** alle tue app web **senza scrivere backend**. I dati sono salvati online e accessibili da qualsiasi dispositivo (PC, cellulare, tablet).

---

## Perché usarlo per i tuoi progetti

- **Nessun backend da programmare** - Firebase fa tutto da solo
- **Sincronizzazione automatica** - I dati che aggiungi da PC li vedi anche dal cellulare
- **Persistenza** - I dati non spariscono come con LocalStorage
- **Gratuito** - Per progetti piccoli/personali è gratis per sempre
- **Semplice** - Bastano poche righe di codice per salvare e leggere dati

---

## Cosa ti serve per ogni nuovo progetto

1. **Un progetto su Firebase Console**
2. **Un database Firestore** (il database cloud di Google)
3. **Le credenziali di connessione** (da copiare e incollare nel tuo codice)
4. **Le regole di sicurezza** (per proteggere i tuoi dati)

---

## Passo passo - Da fare per OGNI nuovo progetto

### 1️⃣ Crea un nuovo progetto su Firebase Console

1. Vai su [https://console.firebase.google.com](https://console.firebase.google.com)
2. Clicca **"Aggiungi progetto"**
3. Dai un nome (es. `nome-del-tuo-progetto`)
4. **DISATTIVA** Google Analytics (non ti serve)
5. Clicca **"Crea progetto"**

### 2️⃣ Attiva Firestore Database

1. Nel menu a sinistra, clicca **"Firestore Database"** (sotto "Build")
2. Clicca **"Crea database"**
3. Scegli **"Avvia in modalità test"** (per iniziare)
4. Scegli la regione più vicina a te (es. `eur3` per Europa)
5. Clicca **"Abilita"**

### 3️⃣ Imposta le regole di sicurezza
rules_version = '2';
service cloud.firestore {
match /databases/{database}/documents {
match /{document=**} {
allow read: if true;
allow write: if false;
}
}
}


**Cosa significa:**
- `allow read: if true` → Tutti possono LEGGERE i dati
- `allow write: if false` → NESSUNO può scrivere/modificare/eliminare (solo tu dalla console)

**Clicca "Pubblica"**

### 4️⃣ Prendi le credenziali

1. Nella home del progetto, clicca sull'icona **`</>`**
2. Dai un nome alla tua app (es. `mia-app`)
3. Copia l'oggetto che appare (inizierà con `const firebaseConfig = { ... }`)
4. **Salva queste credenziali in un file di testo** - le userai in ogni progetto

---

## Come usare Firebase in un nuovo progetto HTML

### Struttura base di ogni file HTML che userà Firebase

```html
<!-- 1. Nel <head> o prima di </body>, importa Firebase -->
<script type="module">
  // 2. Importa i servizi che ti servono
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
  import { getFirestore, collection, getDocs, addDoc, deleteDoc, doc } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

  // 3. Incolla le tue credenziali (quelle che hai salvato prima)
  const firebaseConfig = {
    apiKey: "LA_TUA_API_KEY",
    authDomain: "il-tuo-auth-domain",
    projectId: "il-tuo-project-id",
    storageBucket: "il-tuo-storage-bucket",
    messagingSenderId: "il-tuo-sender-id",
    appId: "il-tuo-app-id"
  };

  // 4. Inizializza Firebase
  const app = initializeApp(firebaseConfig);
  const db = getFirestore(app);
  
  // 5. Ora puoi usare db per leggere/scrivere dati
  // (cerca su Google: "Firestore addDoc" per le funzioni)
</script>

LE 4 OPERAZIONI FONDAMENTALI
Vuoi...	Funzione da usare
Leggere tutti i dati	getDocs(collection(db, "nomeCollezione"))
Aggiungere un dato	addDoc(collection(db, "nomeCollezione"), {campo: "valore"})
Modificare un dato	updateDoc(doc(db, "nomeCollezione", "idDocumento"), {campo: "nuovoValore"})
Eliminare un dato	deleteDoc(doc(db, "nomeCollezione", "idDocumento"))

COME TESTARE SU PIU' DISPOSITIVI
Metodo 1: Firebase Hosting (consigliato)
bash
npm install -g firebase-tools    # Installa gli strumenti Firebase
firebase login                   # Login con Google
firebase init hosting            # Inizializza (scegli "." come cartella)
firebase deploy                  # Pubblica online
Ottieni un link tipo: https://nome-progetto.web.app (accessibile da qualsiasi browser)

Metodo 2: Condividi IP locale (stessa rete WiFi)
bash
python -m http.server 8000       # Avvia un server locale
Dal cellulare: apri http://IP_DEL_TUO_PC:8000 (es. 192.168.1.100:8000)

COME MODIFICARE I DATI (aggiungere, cambiare, eliminare)
Con le regole allow write: if false, non puoi modificare i dati dall'app.

Per modificare i dati hai 3 modi:
Modo 1 (più semplice): Modifica manuale dalla console

Vai su Firebase Console → Firestore Database → Dati
Clicca sul documento che vuoi modificare
Cambia i campi che vuoi
Clicca "Salva"

Modo 2: Usa regole con autenticazione (solo tu puoi scrivere)

Aggiungi il login Google al progetto
Cambia le regole in: allow write: if request.auth != null

Modo 3: Regole temporanee (apri la scrittura solo quando servi)

allow write: if request.time < timestamp.date(2025, 12, 31);


CHECKLIST PER OGNI NUOVO PROGETTO

Creare nuovo progetto su Firebase Console
Attivare Firestore Database
Impostare regole di sicurezza (read: true, write: false)
Prendere le credenziali (firebaseConfig)
Incollarle nel file HTML del progetto
Testare in locale
Pubblicare con firebase deploy
Testare dal cellulare


---

Questo è **solo istruzioni**, nessun codice di esempio. Lo puoi usare come template per tutti i tuoi progetti futuri. Ogni volta che inizi un nuovo progetto, segui questa checklist e avrai il cloud funzionante in 5 minuti.