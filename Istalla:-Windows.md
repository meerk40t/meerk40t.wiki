## Prima fase – Installazione driver

Come prima operazione è necessario installare il driver della macchina laser.  
Di norma il driver è fornito insieme al dispositivo: tuttavia, nel caso in cui non sia disponibile per le versioni più recenti di Windows, è possibile utilizzare **Zadig**, che consente di installare un driver compatibile e risolvere il problema.  
(Almeno nel mio caso questa soluzione ha funzionato). In ogni caso, qualora si incontrassero problemi, si può chiedere supporto alla comunità.

I passi seguiti sono:

* Scaricare l'ultima versione di [Zadig](https://zadig.akeo.ie/) e avviare l'eseguibile.
* Selezionare nel menu **Options** la voce **List All Devices**, quindi scegliere dal menu a tendina **USB UART‑LPT**.

<img src="https://github.com/user-attachments/assets/a3fb5ee0-3475-43c5-90ee-6b061fff5bba" width="600" />

* Premere **Replace Driver** e verificare che la procedura vada a buon fine.

* *Talvolta, per ragioni che non analizziamo qui, la scelta del driver proposta da Zadig potrebbe non essere corretta e portare a un errore. In tal caso si può provare a selezionare manualmente un driver alternativo.*

<img src="https://github.com/user-attachments/assets/d8880cdb-16c9-40f9-8707-a3f3753f1774" width="600" />

## Avvio di MeerK40t

Dopo aver scaricato la versione eseguibile stabile, posizionare il file in una cartella di proprio gradimento e avviare MeerK40t.  
È importante verificare che il programma riconosca correttamente la macchina laser: per farlo, aprire il menu **Strumenti**, selezionare **Controllo dispositivi** e quindi la prima voce dell’elenco, che corrisponde al driver installato in precedenza.

In alternativa, è possibile aprire la stessa finestra tramite la riga di comando interna digitando:```window open Controller```

## Avvio Merrk40t dal codice sorgente
* Installazione Python e librerie, configurazione
* Copia in locale di una versione dei sorgenti

Per specifici dettagli si vada alla sezione Installation Guides (versione inglese) ❌ **[DaFare]** [Guida all'istallazione](./Install:-Index)

## Pagina successiva
Dopo aver installato il driver, il passo successivo nel percorso per principianti consiste nel  
[comprendere le basi delle lavorazioni laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser).

Per tornare all’indice dei principianti, fare clic [qui](./Principianti:-0.-Index).

## Pagina successiva
Dopo aver installato il driver, il passo successivo nel percorso per principianti consiste nel  
[comprendere le basi delle lavorazioni laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser).

Per tornare all’indice dei principianti, fare clic [qui](./Principianti:-0.-Index).

---
### Autori
Il team di MeerK40t è grato per l'aiuto di @Betaeta nella creazione di questa pagina. Se **tu** pensi che possa essere ulteriormente migliorata, sentiti libero di modificare la pagina e di aggiungere il tuo userid a questo elenco. 😃