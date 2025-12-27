È possibile eseguire MeerK40t sia da un eseguibile autonomo (per Windows a 32 o 64 bit, MacOS, OSX, Linux, Raspberry Pi a 32 o 64 bit) sia dal codice sorgente Python (forse su altre piattaforme, se i driver sono disponibili).

La maggior parte delle persone tende a eseguire da un eseguibile autonomo, se ne esiste uno per la propria piattaforma.

Una volta letta e assimilata questa pagina, il passo successivo nella formazione per principianti consiste nel [comprendere le basi sulle lavorazioni laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser).

Se non avete già letto le questioni di sicurezza elencate nella sezione [la sicurezza è importante](./Principianti:-1.-Questioni-di-Sicurezza) e controllato le questioni relative alla sicurezza dell'hardware elencate nelle pagine dedicate alla [preparazione dell'hardware del K40 e non solo](./principianti:-2.-Preparazione-Hw-K40-e-non-solo), vi consigliamo di tornare indietro e leggerle.

Per tornare all'indice dei principianti, fare clic [qui](./Principianti:-0.-Index).

## Contenuti
* [Quale versione utilizzare](#quale-versione-utilizzare)
* [Binari precompilati](#binari-precompilati)
* [Esecuzione dal sorgente Python](#esecuzione-dal-sorgente-python)

## Quale versione utilizzare
Al momento dell’aggiornamento di questo paragrafo erano disponibili diversi rami di MeerK40t:
* **0.8.x** – la versione precedente di MeerK40t  
* **0.9.8.x** – l’ultima versione stabile  
* **0.9.8.x.by** – una versione beta della futura release stabile, con piccoli miglioramenti  
* **0.9.9.bx** – una prima anteprima della prossima versione principale, non adatta all’uso in produzione

Gli utenti meno esperti, o chi utilizza MeerK40t per lavorazioni “di produzione” e desidera ridurre al minimo i problemi legati al software, dovrebbero scegliere la versione stabile **0.9.8**. Comunque controllare sempre [qui](https://github.com/meerk40t/meerk40t/releases/tag/0.9.8100)

## Binari precompilati
I binari precompilati sono disponibili all’indirizzo https://github.com/meerk40t/meerk40t/releases.

Nella maggior parte dei casi è sufficiente scaricare i binari e installarli utilizzando le normali funzioni del sistema operativo.

Sono disponibili istruzioni dettagliate per i seguenti sistemi operativi:

* ❌ **[DaFare]** [ARM: Linux – Raspberry Pi](./Istalla:-Raspberry-Pi)
* ❌ **[DaFare]** [Intel: Linux – Mint](./Istalla:-Linux-Mint)
* ❌ **[DaFare]** [Intel: Linux – Ubuntu](./Istalla:-Linux-Ubunt)
* ❌ **[DaFare]** [Intel: Linux – Ubuntu 18.04.03](./Istalla:-Linux-Ubuntu-18.04.03)
* ❌ **[DaFare]** [Intel: macOS](./Istalla:-Mac-OSX)
* [Intel: Windows](./Istalla:-Windows)

❌ **[DaAmpliare]** come si può notare, alcune voci risultano duplicate o non completamente coerenti. Se potete contribuire testando queste istruzioni, segnalando problemi o correggendo parti duplicate o incongruenti, ogni aiuto è benvenuto.

**Note:**

1. I binari precompilati non includono traduzioni complete e/o per tutte le lingue. Sebbene ciò possa non rappresentare un problema, è possibile contribuire alla [traduzione](./Tech:-Foreign-Language-Translations) per migliorare la situazione.

## Esecuzione dal sorgente Python
Gli eseguibili preconfezionati citati sopra includono un interprete Python compilato, i relativi pacchetti Python e un’istantanea del codice sorgente di MeerK40t.

Un’alternativa consiste nell’installare separatamente Python, i pacchetti necessari e una copia (snapshot o clone Git) del codice sorgente di MeerK40t.

*Perché farlo?*

* Non è disponibile un eseguibile per l’architettura hardware o il sistema operativo in uso, ma è disponibile una versione di Python e tutti i pacchetti necessari.
* Si desidera contribuire allo sviluppo di MeerK40t o di un plugin.

Questa modalità richiede una certa conoscenza tecnica di Python e risulta generalmente più complessa da supportare rispetto all’utilizzo di un eseguibile preconfezionato.

Seguire le istruzioni di installazione dettagliate per l’esecuzione dal sorgente Python.

## Pagina successiva
Dopo aver installato MeerK40t, il passo successivo nel percorso per principianti consiste nel
[comprendere le basi delle lavorazioni laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser).

Per tornare all’indice dei principianti, fare clic [qui](./Principianti:-0.-Index).

---
### Autori
Il team di MeerK40t è grato per l'aiuto di @Sophist-UK e @Betaeta nella creazione di questa pagina. Se **tu** pensi che possa essere migliorata ulteriormente, sentiti libero di modificare la pagina e di aggiungere il tuo userid a questo elenco. 😃