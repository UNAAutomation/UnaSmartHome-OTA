# UnaSmartHome OTA

Repository pubblico destinato esclusivamente agli aggiornamenti firmware.

- `automatico.json`: Debug 1.0.6 e Release 1.0.18, separati per profilo firmware.
- `manuale.json`: versione 1.0.18 Release su richiesta, indipendente dai canali automatici.
- `una_esp8684_mesh_fissa_1.0.6.bin`: APP ESP8684/ESP32-C2, versione `1.0.6-debug`.

## Versione 1.0.18 Release

Due slider indipendenti di intensita LED: 0..100% nella UI corrisponde al
10..100% del colore scelto. Colori e intensita persistono separatamente.
Con Spento lo slider e' disabilitato senza perdere il valore precedente.
Rele' spento e lampeggi di manutenzione/reset/pairing restano invariati.

Include le ottimizzazioni RAM/web e il profilo TLS GitHub P-256 del C2.
Build, 43 runner host, 7 test Python e UI desktop/mobile verificati. Non e'
una nuova qualifica hardware di LED, RAM HTTPS o RF multinodo: la pubblicazione
non dimostra che un dispositivo abbia scaricato/installato l'aggiornamento.
BLE e accesso web agli slave mantenuti; nessuna credenziale Wi-Fi incorporata.
La rete BLE fissa contiene chiavi pubbliche di collaudo, non per produzione.

APP 1.420.288 byte, 21.504 byte liberi nello slot previsto da 0x160000.
SHA256: ff7b7b1d42b293a57caaf3c5b52b88af0104b8d2435fb726dd772b434918b44f.
Release automatico e manuale aggiornati, Debug invariato alla 1.0.6.

## Versione 1.0.6

Include le correzioni locali 1.0.5: ingressi letti ogni 10 ms con antirimbalzo,
salvataggi I/O differiti, controlli LED nella pagina Dispositivo, box uscite vuoti
nascosti e comandi Accendi/Spegni oppure Riavvia tempo per T Restart acceso.
Corretta l'inizializzazione delle card sui nodi senza layout-view, il recupero
dopo errore iniziale del catalogo e l'identificazione degli asset per evitare cache vecchie.

Build e test locali verificati. La stessa base 1.0.5 e stata provata via USB e
browser sul dispositivo 1; la numerazione 1.0.6 non e stata flashata via USB.
La pubblicazione non certifica l'installazione OTA sui moduli. Restano i problemi
di RAM e rallentamenti durante HTTPS con BLE, e il collaudo fra piu nodi e aperto.

## Collaudo Mesh Fissa

Rete comune incorporata nel codice, senza pairing manuale. Le chiavi sono
pubbliche e SOLO DI TEST: questa rete non protegge un impianto reale.
Un solo gateway con indice zero; slave con indici distinti da 1 a 9.
Tutte le schede nascono 2 luci / 2 rele con indice 1, da cambiare prima di
utilizzarle insieme. Annunci di identita e tipo scheda ogni circa 15 secondi.

OTA automatico predefinito al primo avvio. Una scelta Manuale gia salvata non
viene forzata: cambiarla da interfaccia per ricevere gli aggiornamenti automatici.
Le slave si aggiornano tramite Wi-Fi/OTA; non e un trasferimento firmware via BLE.
Colori LED indipendenti salvati in NVS, blu predefinito, collegati ai rele.
Il gateway mantiene disattivate le proprie uscite fisiche.

Correzione del port NimBLE per il buffer loopback locale e stack OTA ampliato.
Il binario pubblico non incorpora la password Wi-Fi di prova: usa reti salvate.
Non e l'immagine completa per un primo flash.

1.0.4 corregge l'avvio Wi-Fi sulle reti salvate: solo STA, senza AP superfluo.
L'AP di configurazione resta disponibile come fallback in assenza di reti valide.
Aggiornamento automatico reale 1.0.2 -> 1.0.3 verificato sul dispositivo 1,
con impostazioni e colori LED conservati e BLE online dopo il riavvio.
Aggiornamento da file 1.0.3 -> 1.0.4 verificato, con hash ELF e dati conservati.
Il tentativo automatico 1.0.3 -> 1.0.4 non e riuscito per memoria insufficiente.
Stress 1.0.4 BLE + HTTPS + pagine concorrenti: 262 risposte valide e 10 timeout,
nessun panic; la stabilita sotto questo carico NON e ancora raggiunta.

Revisione di collaudo: stack HTTPS corretto e tabelle ECC pre-calcolate in flash.
Riserva RAM aumentata ridimensionando task e buffer senza disabilitare BLE.
Il binario iniziale e stato ritirato per un overflow dello stack durante HTTPS.

Collaudo precedente dispositivo 1: download reale GitHub da 1.0.0 a 1.0.1, progresso 100%,
nuovo hash ELF verificato, impostazioni conservate e BLE attivo dopo il riavvio.
Non e una versione qualificata per produzione: il margine RAM durante HTTPS
con richieste web concorrenti resta molto basso e richiede altre ottimizzazioni.

Il binario non incorpora credenziali Wi-Fi o token GitHub. Mantiene le impostazioni
gia presenti sul dispositivo. Non e un'immagine completa per il primo flash:
richiede la tabella partizioni a due slot OTA prevista dal progetto MESH_IDF.

BLE rimane abilitato. Le credenziali di rete vengono lette dalla configurazione
locale, oppure impostate tramite l'AP `UNA-Smart` quando non ancora associato.

La compatibilita hardware e prevista per il modulo 2 ingressi / 2 uscite
ESP8684H4X: non caricare su altri modelli o configurazioni di partizioni.

## Accesso GitHub Dal Firmware

Il firmware usa l'API Contents con `Accept: application/vnd.github.raw+json`,
verifica CA e nome del server, e negozia TLS 1.2 ECDHE-ECDSA/AES128-GCM per
ridurre il carico RAM rispetto al certificato RSA del server raw.

L'accesso pubblico senza token e soggetto al limite GitHub di 60 richieste/ora
per indirizzo IP: adatto al collaudo, non al polling di molti nodi dietro lo
stesso router. In produzione occorre distribuire gli indici tramite gateway,
cache o un servizio OTA dedicato. Non incorporare token privati nel firmware.

Il campo `sha256` documenta l'impronta del file pubblicato; il firmware attuale
valida l'immagine ESP e il canale/versione, ma non confronta questo campo del
manifest. Non sostituisce una firma digitale del produttore.
## 1.0.7 Release

Canale automatico Release per ESP8684/ESP32-C2, senza DEBUG_MODE e TEST_MODE.
Include configurazione AP e associazione Wi-Fi corretta, default timer 30 secondi,
controlli di laboratorio nascosti e Sleep Wi-Fi opzionale, disattivato di default.
Mantiene reti salvate e impostazioni; richiede la tabella a due slot OTA.

Il canale Debug e il file manuale restano alla versione precedente. Questo e
un binario APP per OTA, non l'immagine completa per il primo flash USB.

Collaudo reale del 3 dicembre 2026: 1.0.6-release -> 1.0.7-release automatico
completato sul modulo USB, progresso 100%, riavvio e hash ELF verificati.
Rete Wi-Fi, IP e ID conservati. Nessun caricamento USB della nuova immagine.

## 1.0.8 Release

Scelta del tipo dispositivo disponibile anche in Release. Scenari abilitati
su gateway e dispositivi Wi-Fi autonomi, con catalogo locale e salvataggio.
Ripristino rele attivo nelle nuove configurazioni, escluse le tapparelle.
Le scelte di ripristino gia salvate vengono mantenute.

Build ESP8684/ESP32-C2 e test host verificati; nessuna password Wi-Fi di
collaudo incorporata nel binario pubblico. Debug e manuale restano invariati.

Collaudo reale del 3 dicembre 2026: aggiornamento automatico 1.0.7 -> 1.0.8
riuscito sul modulo di prova, con hash ELF e cambio slot verificati.
Rete e ID conservati. Test browser mobile/desktop e salvataggio/rimozione
scenario disabilitato superati, senza comandi ai rele e senza aggiornare slave.

## 1.0.10 Release

Scenari distinti per ruolo: Wi-Fi luci/prese con Accendi/Spegni tutto,
Wi-Fi tapparella con Apri/Chiudi tutto, gateway con tutti gli scenari globali.
I miei scenari sempre disponibile. Asset web versionati contro cache obsolete.
Rimosse le diciture di simulazione e il titolo Azioni vuoto nella vista desktop.
In modalita automatica i dettagli del file manuale sono nascosti mantenendo
gli allineamenti; il canale automatico e visibile solo in Debug.

La stessa APP viene offerta dal canale automatico Release e dal file manuale.
Debug rimane invariato alla 1.0.6. Il binario pubblico non include password Wi-Fi.
Conserva impostazioni esistenti, richiede il layout a due slot OTA.
Per il primo flash serve invece il pacchetto completo distribuito separatamente.

Base applicativa provata sul modulo USB come 1.0.9: flash da zero, AP
UNASmartHome-C24404, 192.168.4.1, webserver e avvio verificati.
La 1.0.10 distingue questa consegna con una nuova numerazione.
La pubblicazione non attesta l'avvenuta installazione automatica sui dispositivi.

## 1.0.14 Release

Include le modifiche locali 1.0.11-1.0.14: viola e giallo per entrambi i LED,
Sleep solo sui nodi mesh, nuova scheda 2 luci (cassetta di derivazione).
Solo la cassetta consente Pulsante/Interruttore; in Interruttore il rele segue
il livello dell'ingresso. Gli ID delle schede precedenti restano invariati;
il nuovo tipo usa 2light_junction e richiede un gateway aggiornato per la mesh.

Sulla cassetta 5 cicli completi sullo stesso ingresso entro il primo minuto
dall'accensione aprono l'AP senza cancellazione, non un reset di fabbrica.
Le pressioni lunghe sono disabilitate su questa variante. AP 192.168.4.1.

Caricamento Sistema corretto: trasporto HTTP nativo ESP-IDF, errori di invio
propagati, scansione precedente interrotta per servire una nuova pagina,
buffer radio adeguati solo in Wi-Fi autonomo. Profilo gateway/mesh invariato.
Script Sistema separato, compresso e versionato; HTML ridotto di circa il 37%.
Overlay riavvio e funzioni della pagina conservati.

APP caricata via USB sul modulo ESP8684H4X, Wi-Fi autonomo, 2 luci, con hash
e impostazioni conservate verificati. 8/8 aperture reali desktop/mobile a cache
vuota complete, piu navigazione e ricerca Wi-Fi iniziale/manuale verificate.
Sequenza cassetta verificata via software, non con pulsanti fisici.
Il profilo gateway BLE e il nuovo sottotipo mesh non hanno una nuova verifica
RF in questa consegna. L'immagine completa da zero e distribuita separatamente.

Release automatico e manuale usano la stessa APP 1.0.14. Debug resta 1.0.6.
Nessuna password router incorporata; impostazioni e scelta Manuale gia salvate
restano rispettate. La pubblicazione non dimostra l'installazione OTA sui nodi.

## 1.0.15 Release

Corregge la riconnessione alla rete salvata dopo il riavvio: tre tentativi
all'avvio, disconnessioni volontarie ignorate, configurazione conservata
anche quando la prima ricerca non trova il router. La correzione e stata
provata sul modulo USB con tre riavvii e impostazioni/ID invariati.

Procedure fisiche standard aggiornate a 10 secondi per la manutenzione,
20 secondi per armare il reset e ulteriori 20 secondi per eseguirlo.
Il gateway apre anche il pairing BLE durante la manutenzione fisica e
termina la procedura dopo la configurazione e persistenza del nuovo nodo.
Gli slave BLE non associati restano disponibili al provisioning del gateway.
Gli ID devono essere univoci; i nodi gia associati non vengono riassegnati.
La variante cassetta mantiene la propria sequenza separata di 5 cicli.

Canale automatico Release e manifest manuale aggiornati alla stessa APP.
Debug invariato alla 1.0.6. Nessuna password router incorporata.
Il primo avvio dopo un flash completo e in AP su 192.168.4.1; per gli
aggiornamenti APP le impostazioni esistenti vengono conservate.
La pubblicazione non attesta l'installazione sugli slave ne una nuova
qualifica RF del pairing BLE.

## 1.0.16 Release

Include le correzioni locali del primo accesso AP e del captive portal:
la pagina Wi-Fi resta la destinazione iniziale finche non viene salvata una
rete o scelto esplicitamente Vai al menu principale. Le sole visite e i
controlli automatici del sistema non consumano piu il primo accesso.
DNS anticipato e avvio HTTP senza attesa di stabilita STA in modalita AP;
la sequenza di stabilizzazione della connessione STA resta invariata.
Nuova diagnostica /api/v1/diagnostics/portal con contatori, esiti di invio e
ultimi probe distinti per IP locale. Nessun URL privato o User-Agent completo
memorizzato. La comparsa dell'avviso sul Samsung e stata confermata dall'utente;
non e una garanzia per tutti i sistemi operativi o tutte le condizioni.

Pairing riuscito: lampeggio viola su entrambi i LED per 10 secondi, poi ritorno
normale; priorita all'avviso rosso di reset. Non altera rele o colori salvati.
I test host coprono durata, ripristino, nuovi eventi e rollover del timer;
il comportamento visivo e il pairing RF multinodo restano da verificare.

Le correzioni sono state caricate e provate come build USB locale 1.0.15.
La 1.0.16 e una nuova compilazione per pubblicazione: non riflashata sul modulo
USB in questa consegna. L'immagine completa per il primo flash e fornita a parte.
Canali automatico Release e manuale aggiornati; Debug invariato alla 1.0.6.

