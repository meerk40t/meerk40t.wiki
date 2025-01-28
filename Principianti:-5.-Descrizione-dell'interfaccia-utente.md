AVVERTENZA: Questa pagina è attualmente in fase di sviluppo.

Lo scopo di questa pagina Wiki è di far familiarizzare l'utente con l'interfaccia grafica utente (GUI) di MeerK40t. Se stai leggendo questa pagina, diamo per scontato che tu abbia letto le precedenti pagine wiki per principianti e quindi che tu abbia familiarità con le problematiche di sicurezza e fatto i controlli necessari. Ora è il momento di passare ad imparare ad utilizzare MeerK40t. Se non hai letto le pagine precedenti, ti consigliamo di tornare all'[Indice per principianti](./Principianti:-0.-Index) e leggerle prima di tornare a leggere questa pagina.

## Contenuto
* [Introduzione](#introduzione)
* [Menu](#menu)
* [Pannelli e Finestre](#Pannelli-e-delle-finestre)

### Introduzione
Quando avvii MeerK40t per la prima volta, dovrebbe apparire più o meno così:

![image](https://user-images.githubusercontent.com/3001893/127753148-361eefa5-dad7-4d75-b9d7-05b9739c6062.png)

Questa schermata è stata scattata su Windows, ma dovrebbe apparire abbastanza simile su altri sistemi operativi. Il layout è composto dai seguenti elementi:

1. [Barra dei menu](#menu) - con i menu File, Visualizza, Pannello, Strumenti, Aiuto e Lingue.
2. [Barra multifunzione](#barra-multifunzione) - con pulsanti per accedere a tutte le principali funzioni di MeerK40t.
3. [Barre dei pannelli superiore, sinistro, destro e inferiore](#Barre-dei-pannelli) - queste possono essere configurate per mostrare una varietà di pannelli diversi che possono fornire sia il controllo della macchina laser sia informazioni su ciò che MeerK40t sta facendo. I pannelli possono essere 'bloccati' o non, la maggior parte di essi sono disponibili anche come finestre. La differenza chiave tra pannelli e finestre è (secondo l'autore) che i pannelli dovrebbero essere utilizzati per visualizzare controlli o informazioni che si desidera avere sempre disponibili, e le finestre per controlli o informazioni che si desidera vedere occasionalmente. Il numero di pannelli che vorrai visualizzare dipenderà probabilmente dalle dimensioni/risoluzione del tuo display e dalle tue preferenze.
4. [La "scena"](#la-scena), ovvero una rappresentazione del piano di lavoro del laser.
5. [La barra di stato](#La-barra-di-stato).

### Menu
La barra dei menu contiene i seguenti menu:

* [File:](#File-Menu) Carica e salva file, esci da MeerK40t.
* [Modifica:](#File-Modifica) Copia, incolla, taglia, seleziona, annulla, ripeti, trova e sostituisci.
* [Vista:](#Vista-Menu) Controlla cosa viene mostrato nella "scena".
* [Pannelli:](#Pannelli-Menu) Controlla quali pannelli vengono mostrati come standard, sblocca i pannelli in modo da poterli spostare.
* [Strumenti:](#Strumenti-Menu) Apre le finestre.
* [Aiuto:](#Aiuto-Menu) Accedi a vari siti web di aiuto e supporto.
* [Lingue:](#Lingue-Menu) Imposta la lingua in cui si desidera visualizzare l'interfaccia di MeerK40t.

#### Menu File
![image](https://user-images.githubusercontent.com/3001893/127753386-5306bcd9-32ec-40d6-b646-5b275c0433f2.png)

Il menu File permette di:
* **Nuovo:** Pulisce il progetto esistente da MeerK40t.
* **Apri Progetto:** carica un file vettoriale, immagine o misto.
* **Recenti:** mostra una lista degli ultimi progetti aperti.
* **Importa file:** importa un file vettoriale, immagine o misto.
* **Salva:** salva gli elementi di questi file insieme ai dettagli delle operazioni impostate.
* **Esci da MeerK40t**

La differenza tra Apri Progetto e Importa è la seguente.
* **Apri:** carica un singolo file come documento principale. Il programma lavora *sul* file.
* **Importa:** aggiunge il contenuto di un file a un progetto o documento esistente. Il programma lavora *con* il file, integrandolo nel progetto.
Nel contesto di MeerK40t, "Apri Progetto" carica un file contenente l'intero progetto di incisione laser (vettori, immagini, impostazioni, ecc.), mentre "Importa" aggiunge elementi specifici (vettori, immagini) a un progetto già esistente.

I seguenti formati di file sono supportati per il caricamento e l'importazione:

* SVG
* Immagini - PNG, JPEG, GIF, BMP, ICO, WEBP
* EPS
* Incisione EGV
* Gcode
* RDWorks RD
* Formato di scambio disegno RD
* DXF

I seguenti formati di file sono supportati per il salvataggio:

* **SVG**

#### Menu modifica
[immagine]

* **Incolla dalla clipboard di sistema** si differenzia da "Incolla" perché usa la clipboard interna del programma. "Incolla dalla clipboard di sistema" usa la clipboard del sistema operativo, permettendo l'incolla da altre applicazioni.
* **Seleziona tutti i non assegnati** significa selezionare tutti gli elementi grafici (vettori, immagini, testo, ecc.) che non sono ancora stati assegnati a un processo, ad una lavorazione (taglio, incisione, raster, ecc.). Sono elementi presenti nella scena ma non ancora inclusi in Processi.
* **Gestione dispositivi** Meerk40t permette di avere la lista e la gestione di vari dispositivi fisici.
* **Configurazione del dispositivo** permette di impostare i parametri (del dispositivo selezionato, qualora ve ne siano in numero superiore a uno) di comunicazione e di controllo, e alcuni parametri non propriamente legati al driver della macchina, ma caratteristici del dispositivo. Tipo gli intervalli di potenza, attività da svolgere prima o dopo un processo, o personalizzazione di visualizzazione.
* **Impostazioni** contiene:
* * **Editor variabili di testo** permette di creare, modificare e salvare variabili di testo utilizzabili per automatizzare processi di personalizzazione. 
* * **Gestore dei font** consente di selezionare e gestire i font utilizzati per il testo all'interno dei progetti di incisione laser. 
* * **Layout della tastiera** Il Layout della Tastiera in MeerK40t mappa i comandi del software a specifiche combinazioni di tasti, permettendo controlli rapidi e personalizzabili del software.  Gli utenti possono definire scorciatoie personalizzate per azioni frequenti, ottimizzando il flusso di lavoro.
* * **Preferenze** Consente di personalizzare diversi aspetti del software, come l'aspetto dell'interfaccia, le unità di misura, le impostazioni predefinite per i processi di incisione e altre opzioni. Questa personalizzazione rendono il software più adatto alle esigenze individuali dell'utente.

#### Menu Vista
[immagine]

Il menu Vista controlla essenzialmente ciò che viene mostrato nel piano di lavoro e l'aspetto dell'intera finestra di Meerk40t
* **Zoom:** Ingrandisci, rimpicciolisci o ridimensiona la scena in base allo spazio disponibile.
* **Mostra o nascondi:** 
  * **La griglia,** 
  * **l'immagine di sfondo (se impostata),** 
  * **le guide di misurazione nella parte superiore e sinistra della scena,** 
  * **diversi tipi di grafica SVG - Percorsi, Immagini, Testo, Riempimenti, Tratti,** 
  * **larghezze di tratto ridimensionate,** 
  * **animazione di esecuzione - Laserpath (linee blu cumulative che mostrano il percorso della testa laser), Reticolo (piccolo cerchio rosso che mostra la posizione corrente della testa laser),** 
  * **Selezione - nascondi la casella di selezione quando gli oggetti sono selezionati,** 
  * **Icone/Albero, Caching/Aggiornamento/Animazione immagini,** 
  * **Inverti - immagine negativa della scena,** 
  * **Capovolgi XY - capovolgi gli angoli in alto a sinistra e in basso a destra dello schermo - effettivamente capovolto.** 

#### Menu Pannelli/Strumenti e Barra multifunzione
![image](https://user-images.githubusercontent.com/3001893/127766719-ae6a6a57-57e4-4f5b-ab09-f3a67ec09aa8.png) & ![image](https://user-images.githubusercontent.com/3001893/127766818-71c47047-9592-40f1-a9db-9e790b60b52d.png)

I menu Pannelli e Strumenti consentono di controllare la visibilità dei Pannelli e delle Finestre che forniscono controlli laser e visualizzazione delle informazioni. La maggior parte di essi sono disponibili sia come Pannelli che come Finestre (Pannelli per la visibilità permanente, Finestre per la visibilità temporanea). Il numero di pannelli che si desidera visualizzare dipenderà probabilmente dalle dimensioni/risoluzione del display. I pannelli possono essere posizionati nelle barre dei pannelli sinistro, destro, superiore o inferiore, oppure essere flottanti. È possibile bloccare e sbloccare i movimenti dei pannelli. Le finestre sono sempre flottanti e mobili, e la loro posizione è persistente. La barra multifunzione è un pannello specializzato, ma ci sono anche pannelli barra degli strumenti individuali equivalenti a ciascuna delle barre degli strumenti nella barra multifunzione.

L'elenco dei Pannelli e delle Finestre è il seguente:

| Contenuto | Pannello | Finestra | Barra multifunzione | Contenuto | Pannello | Finestra | Barra multifunzione |
|---|---|---|---|---|---|---|---|
| Albero | x |  |  | Dispositivi | x | x | x |
| Navigazione | x | x | x | Telecamera | x | x | x |
| Posizione | x |  |  | Esegui Job | x | x |  |
| Barra multifunzione | x |  |  | Simula | x | x |  |
| Barre degli strumenti | x | x |  | RasterWizard | x | x |  |
| Stop | x | x |  | Controller | x | x |  |
| Pausa | x | x |  | Configurazione | x | x |  |
| Home | x |  |  | Impostazioni | x | x |  |
| Note | x | x | x | Tastiera | x | x |  |
| Spooler | x | x | x | Rotativo | x | x |  |
| Console | x | x | x | USB | x | x |  |


Ciascuna delle funzioni di cui sopra è rappresentata e brevemente descritta nelle sezioni [Funzioni](#Funzioni) di seguito, con l'intento di fornire solo le informazioni sufficienti per iniziare. I dettagli completi ed esaustivi sono forniti (o saranno forniti una volta scritti) in una pagina del Manuale dettagliato.

Ho un display di dimensioni ragionevoli - quindi questo è il layout che utilizzo...
![image](https://user-images.githubusercontent.com/3001893/128029043-ff8d2ebe-b79f-4c4b-b5a4-8b5308875756.png)

#### Menu Aiuto
![image](https://user-images.githubusercontent.com/3001893/127768528-49451473-472b-4ba5-8151-8c427af0ca1a.png)

Il menu Aiuto fornisce principalmente collegamenti a browser a una varietà di risorse web diverse che possono fornire aiuto o dove è possibile porre domande relative a MeerK40t. La mia esperienza (come utente) è stata che lo sviluppatore di MeerK40t (@Taterize) e altri utenti di vecchia data di MeerK40t sono estremamente competenti (non solo sul software MeerK40t, ma anche sul controller K40) e molto disponibili - e che qualsiasi bug segnalato viene preso sul serio e risolto rapidamente.

* **Aiuto:** Un collegamento a questa Wiki.
* **Github:** Il repository per il codice sorgente di questo progetto (open source), e dove è possibile registrare un problema Github per qualsiasi bug o miglioramento che si desidera. Si prega di notare: i problemi di Github sono per bug confermati e richieste di funzionalità che sono già state discusse con esperti e NON sono un luogo per porre domande su "come faccio". Sarà necessario essere registrati su Github per creare un nuovo problema o commentare uno esistente.
* **Release:** Un collegamento alla pagina Github Releases dove è possibile scaricare l'ultima versione completa o Beta.
* **Facebook:** Un collegamento al gruppo Facebook K40 Meerk40t dove è possibile porre domande ad altri utenti di MeerK40t.
* **Forum Makers:** Un collegamento alla categoria MeerK40t sul Makers Forum, un forum per vari tipi di tecnologia artigianale, inclusi laser, laser K40 e software per laser K40. Un altro luogo per porre domande ad altri utenti di MeerK40t.
* **IRC:** Un collegamento a un client IRC basato sul web che ti porterà al canale #MeerK40t sulla rete IRC Libera.Chat, e dove gli sviluppatori di MeerK40t e gli utenti esperti si incontrano. Se non riesci a trovare aiuto altrove, passa e chiedi aiuto qui.

#### Menu Lingue
[immagine]

Questo menu consente di selezionare una lingua in cui verranno visualizzati i menu di MeerK40t, ecc. MeerK40t è sviluppato in inglese, ma è completamente abilitato per altre lingue non appena vengono forniti i file di traduzione. Gli sviluppatori NON parlano lingue diverse dall'inglese, quindi spetta agli utenti di MeerK40t fornire il testo per altre lingue - ma se lo fai, gli sviluppatori includeranno certamente le traduzioni nella prossima versione. Non preoccuparti se la lingua che desideri fornire non è nell'elenco esistente - può essere aggiunta non appena avremo i file di traduzione.

Se desideri avere MeerK40t nella tua lingua madre o contribuire come ringraziamento per i benefici che ricevi da questo software gratuito, puoi trovare le istruzioni qui.

### Funzioni

#### Albero
[immagine]

Il pannello Albero è un pannello fondamentale quando si utilizza MeerK40t interattivamente utilizzando la GUI - molti dei controlli di incisione di cui hai bisogno sono disponibili solo tramite la GUI da qui, quindi è improbabile che tu voglia chiudere questo pannello. Come puoi vedere dalla schermata sopra senza un progetto caricato, l'Albero ha due rami principali:

* **Elementi:** Quando carichi un file, il file, i suoi gruppi e gli elementi contenuti (percorsi, immagini, ecc.) vengono visualizzati qui in una gerarchia.
* **Operazioni:** Gli elementi sono classificati in Operazioni di incisione, e le Operazioni e gli elementi che contengono sono mostrati qui. Gli elementi possono essere contenuti in zero, una o più Operazioni.

Quando hai caricato un file, l'albero (quando completamente espanso) appare più o meno così:

[immagine]

Quando fai clic sugli elementi nell'Albero, gli elementi corrispondenti verranno selezionati nella "scena". Ci sono molte azioni che puoi eseguire facendo clic con il pulsante destro del mouse su un elemento nell'albero o sull'elemento selezionato nella "scena" - le azioni disponibili dipenderanno dal tipo di elemento su cui fai clic con il pulsante destro del mouse.

#### Navigazione
[immagine] Pannelli
#### Posizione
[immagine] Pannelli
#### Barra multifunzione e Barre degli strumenti
[immagine] Pannello Barra multifunzione
#### Pannelli separati
[immagine] Pannelli
#### Note
[immagine] Pannello
#### Spooler
[immagine] Pannello
#### Console
[immagine] Pannello
#### Dispositivi, Telecamera, Esegui Job, Simula, RasterWizard, Controller, Configurazione, Impostazioni, Tastiera, Rotativo, USB


### Autori
Il team MeerK40t è grato per l'aiuto di @Sophist-UK nella creazione di questa pagina. Se ritieni che possa essere ulteriormente migliorata, sentiti libero di modificare la pagina e aggiungere il tuo ID utente a questo elenco. ??