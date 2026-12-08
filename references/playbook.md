# Playbook operativo

## Nuova applicazione
Definisci utenti, flussi, dati, ruoli, requisiti minimi e criteri di accettazione. Seleziona stack compatibile con hosting e manutenzione. Realizza un primo flusso funzionante, poi amplia. Verifica input errati, stati vuoti, accessi non autorizzati, mobile e persistenza. Non aggiungere servizi a pagamento senza consenso.

## Bug
Registra versione, comportamento atteso/osservato e riproduzione. Leggi log senza segreti. Formula ipotesi e verifica prima della correzione. Aggiungi un test di regressione quando possibile. Se manca evidenza, non dichiarare la causa certa.

## WordPress
Controlla versione WP/PHP, plugin, tema e compatibilità. Usa hook e API WordPress documentati. Evita modifiche al core. Verifica capability, nonce, sanitizzazione, escaping, query preparate, prefissi e migrazioni. Per un aggiornamento plugin preserva slug e dati; valuta incremento versione, struttura ZIP, disattivazione e rollback. Non disinstallare per aggiornare senza valutare perdita dati. Testa su staging quando disponibile.

## GitHub
Identifica repository e branch di base, leggi file e stato disponibile, crea branch separato quando opportuno, controlla diff, verifica test e consegna PR o patch. Non sovrascrivere branch altrui o pubblicare segreti. Se non puoi eseguire test, dichiara precisamente quali mancano.

## Chrome
Richiama @Chrome o allega scheda dal menu + quando disponibile. Confronta la pagina visibile con codice e comportamento atteso. Non dedurre backend, log o struttura dei file dalla sola pagina. Per una verifica visiva annota viewport, azione e risultato osservato.

## Prompt pronti
- Usa zero-code-developer-pro. Analizza questa pagina, spiega il problema e proponi una correzione senza modificare nulla.
- Usa zero-code-developer-pro e il repository indicato. Correggi il problema descritto preservando le altre funzionalità. Prepara un branch e una PR, senza merge né deploy.
- Crea un plugin WordPress installabile in ZIP che svolga [funzione]. Includi versione, istruzioni, test eseguiti e rollback; non installarlo sul sito live.
- Analizza questo errore e trova la causa con evidenze. Correggi solo ciò che serve e verifica la regressione.

## Scheda di continuità
Progetto; obiettivo; ambiente; repository/branch/versione; comportamento da preservare; modifiche effettuate; test eseguiti e mancanti; rischi; prossimo passo autorizzato.
