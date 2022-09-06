## Sezione Finale
### Diagramma infrastrutturale del deploy
![Diagramma infrastrutturale](https://github.com/jvj00/EasyHealth/blob/3444ddd383779cdba5816e9812b12acbb60ff947/imgwiki/Deploy.jpg)
<br><br>
L'applicazione è stata deployata su Heroku, sia le interfacce API a backend che le pagine statiche fornite per il frontend. Dunque gli script js che girano su browser chiamano direttamente l'applicazione su heroku attraverso l'utilizzo dei fetch. 
Il database è un NoSQL, situato esternamente nei server propri di MongoDB, e richiamato attraverso api con metodi di Mongoose.
Inoltre, è presente un servizio esterno di trasporto mail: Gmail.

### CI/CD
Il continous integration and continous deployment è stato automatizzato attraverso l'utilizzo delle actions di GitHub che ne verificano il corretto funzionamento dei test cases, e poi il tutto viene caricato su Heroku.


### Stack tecnologico utilizzato
![Stack tecnologico](https://github.com/jvj00/EasyHealth/blob/3444ddd383779cdba5816e9812b12acbb60ff947/imgwiki/Stack.jpg)
<br><br>
Gli strumenti utilizzati sono quelli sopra elencati; i linguaggi principali sono JavaScript per Backend, Frontend browser script, test, HTML e CSS per le pagine a Frontend.

### Utenti per accedere alla piattaforma

* in qualità di medico: **Username: _medico@test.cases_  -  Password: _password_**
* in qualità di paziente: **Username: _paziente@test.cases_  -  Password: _password_**
* in qualità di amministratore ospedaliero: **Username: _ao@test.cases_  -  Password: _password_**

### Miglioramenti API v2 rispetto a v1

* api/v2/signup: ora si usa object id al posto della stringa; cambiati i parametri del body in inglese
* api/v2/Medico: aggiunte funzionalità (/:id) per avere alcune informazioni sul medico; modificato un metodo da post a put
* api/v2/Paziente: aggiunte funzionalità (/:id e /all) per avere alcune informazioni sul paziente; modificato un metodo da post a put
* api/v2/PazienteDaAO: modifica di funzionalità ed esposizione interfacce
* api/v2/MedicoDaAO: modifica di funzionalità ed esposizione interfacce

### Sicurezza
Per garantire la sicurezza dell'applicazione vengono prese in considerazione molteplici tecniche per dissuadere un possibile attacco. Alcuni delle approcci usati sono:
1. Hashing delle password
2. Anonimicità degli admin
3. Alcuni codici di API ritornano volutamente dei valori positivi (OK 200), per non dare informazioni sull'esistenza o no di alcune risorse (come utenti)
4. Utilizzo di ruoli nei JWT per differenziare e fornire diverse autorizzazioni

### Completezza
La piattaforma ha tutte le funzionalità più essenziali come definite fin dalla prima parte del corso: le funzionalità tralasciate per motivi di mancanza di tempo sono:
1. Creazione di una routine per gli slot
2. Recensioni del medico
3. Dashboard nelle home pages del medico
4. Fornire lingue diverse


### Conclusioni
L'applicazione realizzata è completa di tutte le funzionalità e pronta per essere commercializzata. E' completa di documentazione per eventuale utilizzo delle interfacce da parte di altre app; si presta inoltre al continuo sviluppo grazie ai test cases che verificano sempre il corretto funzionamento dei principi base sui quali l'app è stata ideata.