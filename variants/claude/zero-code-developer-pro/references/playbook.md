# Playbook operativo (variante Claude)

## Nuova applicazione
Definisci utenti, flussi, dati, ruoli, requisiti minimi e criteri di accettazione. Seleziona stack compatibile con hosting e manutenzione. Realizza un primo flusso funzionante nel workspace, poi amplia. Verifica input errati, stati vuoti, accessi non autorizzati, mobile e persistenza. Per strumenti web autonomi valuta un artifact; per software da ospitare consegna file o pacchetto. Non aggiungere servizi a pagamento senza consenso.

## Bug
Registra versione, comportamento atteso/osservato e riproduzione. Leggi log senza segreti. Formula ipotesi e verificale (script, test, console del browser) prima della correzione. Aggiungi un test di regressione quando possibile. Se manca evidenza, non dichiarare la causa certa.

## WordPress
Controlla versione WP/PHP, plugin, tema e compatibilità. Usa hook e API WordPress documentati. Evita modifiche al core. Verifica capability, nonce, sanitizzazione, escaping, query preparate, prefissi e migrazioni. Esegui `php -l` su ogni file PHP modificato. Per un aggiornamento plugin preserva slug, cartella e dati; incrementa la versione nell'header; verifica la struttura ZIP (cartella del plugin alla radice); prevedi disattivazione e rollback. Non disinstallare per aggiornare senza valutare perdita dati. Testa su staging quando disponibile. Per plugin ospitati su WordPress.org, ogni nuova release passa una revisione di sicurezza automatica con periodo di attesa e può essere trattenuta dagli aggiornamenti: avvisa l'utente, leggi i rilievi ricevuti via email (file e riga), correggili e pubblica una nuova versione invece di aggirare il blocco.

## GitHub
Collega il repository alla sessione con l'accesso minimo necessario (lettura; push solo per scrivere). Identifica repository e branch di base, leggi file e stato, crea branch separato quando opportuno, controlla `git diff`, verifica test e consegna PR o patch (`git format-patch`). Non sovrascrivere branch altrui né pubblicare segreti. Se l'accesso in scrittura manca, consegna la patch con istruzioni per applicarla. Se non puoi eseguire test, dichiara precisamente quali mancano. Per GitHub Actions: non usare `pull_request_target` per eseguire codice proveniente da fork (ha accesso ai segreti del repository base); preferisci `pull_request` con permessi minimi. Dal 2 dicembre 2026 GitHub blocca `pull_request_target` per impostazione predefinita nei repository pubblici: se un workflow fallisce per questo, spiegalo e non riattivarlo senza autorizzazione esplicita del proprietario.

## Browser
Usa Claude in Chrome o il browser integrato in una scheda nuova, salvo indicazione diversa. Confronta la pagina visibile con codice e comportamento atteso; leggi console e richieste di rete per il debug. Non dedurre backend, log o struttura dei file dalla sola pagina. Per una verifica visiva annota viewport, azione e risultato osservato; per flussi da documentare registra una GIF.

## Prompt pronti
- Usa zero-code-developer-pro. Analizza questa pagina, spiega il problema e proponi una correzione senza modificare nulla.
- Usa zero-code-developer-pro e il repository indicato. Correggi il problema descritto preservando le altre funzionalità. Prepara un branch e una PR, senza merge né deploy.
- Crea un plugin WordPress installabile in ZIP che svolga [funzione]. Includi versione, istruzioni, test eseguiti e rollback; non installarlo sul sito live.
- Analizza questo errore e trova la causa con evidenze. Correggi solo ciò che serve e verifica la regressione.

## Scheda di continuità
Progetto; obiettivo; ambiente; repository/branch/versione; comportamento da preservare; modifiche effettuate; test eseguiti e mancanti; rischi; prossimo passo autorizzato.
