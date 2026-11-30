# 🗺️ Mappa di lavoro
**La mappa di lavoro per chi passa le giornate in movimento.**

Un'app web leggera per tecnici, agenti e venditori che visitano molti luoghi: organizza i punti da raggiungere su una mappa, filtra in un attimo quello che serve, tiene le note di ogni visita e calcola il giro più breve tra le tappe.

Funziona nel browser, anche offline, senza installazioni e senza account.

---

## ✨ Funzionalità

- **Mappa dei punti** — clienti, sedi, cantieri o qualsiasi luogo, con stile cartografico chiaro e leggibile
- **Import da Excel / CSV** — carica un elenco con indirizzi o coordinate: le colonne vengono riconosciute in automatico e gli indirizzi geocodificati
- **Categorie e attributi personalizzabili** — crea i tuoi filtri, colori ed etichette, senza schemi imposti
- **Più mappe** — tieni separati ambiti diversi nella stessa app
- **Note per punto** — schede organizzate per argomento, con tasti rapidi personalizzabili e segnaposto dinamici (data, ora…)
- **Pianificatore di itinerario** — scegli le tappe e l'app trova l'ordine più efficiente per tempo e chilometri, poi apre il percorso nel navigatore
- **Navigazione con un tocco** — apertura diretta in Google Maps o Waze
- **Sincronizzazione opzionale** — i dati possono essere salvati nel proprio Google Drive per usarli su più dispositivi
- **Esportazione** — un file unico con tutti i dati, da conservare o spostare

## 🔒 Privacy

I dati restano sul dispositivo dell'utente. Se si attiva la sincronizzazione, vengono salvati **nel Drive dell'utente stesso**, con accesso limitato al solo file creato dall'app. Nessun server intermedio, nessuna raccolta dati.

## 🚀 Utilizzo

Apri la pagina pubblicata dal browser. Su smartphone puoi installarla sulla schermata Home dal menu del browser per usarla come un'app.

Alcune funzioni (posizione GPS, sincronizzazione Drive, installazione) richiedono che la pagina sia servita via **https**.

## 🔑 Servizi esterni (facoltativi)

L'app funziona senza alcuna chiave. Per risultati migliori è possibile inserire, dalle impostazioni, le **proprie** credenziali:

| Servizio | A cosa serve | Senza chiave |
|---|---|---|
| Google Geocoding | Conversione indirizzi → coordinate più precisa | Servizi open data gratuiti |
| Google Drive | Sincronizzazione tra dispositivi | Dati solo in locale |

Le chiavi restano salvate esclusivamente sul dispositivo.

## 🧰 Tecnologie

HTML, CSS e JavaScript senza framework né build · Leaflet · SheetJS · OpenStreetMap · OSRM · IndexedDB

## 📄 Licenza

© 2026 — Tutti i diritti riservati.
Il codice è consultabile ma non è concesso il riutilizzo, la modifica o la ridistribuzione senza autorizzazione scritta.
