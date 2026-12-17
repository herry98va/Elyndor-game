ELYNDOR 0.7 – Dialoghi NPC con Groq

IMPORTANTE: questo progetto include una Netlify Function. Il semplice caricamento drag-and-drop di soli file statici non sempre pubblica le funzioni. Per distribuire correttamente la funzione, collega il progetto a un repository GitHub e collega quel repository al sito Netlify, oppure pubblica tramite Netlify CLI.

FILE
- index.html: gioco web
- netlify/functions/npc-chat.mjs: backend sicuro che chiama Groq
- netlify.toml: configurazione Netlify Functions

ISTRUZIONI (GitHub + Netlify)
1. Crea un repository GitHub nuovo, per esempio elyndor-game.
2. Carica nel repository TUTTI i contenuti di questa cartella (index.html, netlify.toml e cartella netlify/functions/npc-chat.mjs) nella radice del repository.
3. In Netlify, importa il repository GitHub come nuovo sito oppure collega il repository al sito esistente tramite Site configuration > Build & deploy > Continuous deployment.
4. In Netlify apri Site configuration > Environment variables (o Environment variables nel menu del sito).
5. Aggiungi una variabile:
   Key: GROQ_API_KEY
   Value: incolla la tua chiave Groq privata.
   Non inserirla mai in index.html, GitHub o in chat.
6. (Facoltativo) aggiungi GROQ_MODEL = llama-3.3-70b-versatile. È già il modello predefinito del codice.
7. Salva e avvia un nuovo deploy. Se modifichi le variabili, fai un nuovo deploy.
8. Apri il sito HTTPS, vai su Personaggi, scegli Elira e invia un messaggio.

NOTE
- La chiave resta sul server Netlify, non viene inviata al browser.
- Il piano Groq gratuito ha limiti e disponibilità soggetti alle condizioni del servizio.
- Le conversazioni sono mantenute nel browser durante la sessione e le ultime battute vengono inviate al backend per dare contesto. Non è ancora una memoria permanente condivisa tra dispositivi.
- Prima di rendere il gioco pubblico, aggiungi protezione anti-abuso/rate limiting alla funzione: chiunque trovi l'endpoint pubblico potrebbe tentare di usarlo e consumare la quota API.
- Modello predefinito: llama-3.3-70b-versatile. Se Groq indica che non è disponibile per il tuo account, scegli un ID attivo dalla pagina https://console.groq.com/docs/models e imposta GROQ_MODEL in Netlify.
