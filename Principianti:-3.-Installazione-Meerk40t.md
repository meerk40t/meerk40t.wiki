È possibile eseguire MeerK40t sia da un eseguibile autonomo (per Windows a 32 o 64 bit, MacOS, OSX, Linux, Raspberry Pi a 32 o 64 bit) sia dal codice sorgente Python (forse su altre piattaforme, se i driver sono disponibili).

La maggior parte delle persone tende a eseguire da un eseguibile autonomo, se ne esiste uno per la propria piattaforma.

Una volta letta e assimilata questa pagina, il passo successivo nella formazione per principianti consiste nel [comprendere le basi della masterizzazione laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser).

Se non avete già letto le questioni di sicurezza elencate nella sezione [La sicurezza è importante](./Principianti:-1.-Questioni-di-Sicurezza) e controllato le questioni relative alla sicurezza dell'hardware elencate nelle pagine dedicate alla [Preparazione dell'hardware del K40 e non solo](./Principianti:-2.-Preparazione-Hw-K40-e-non-solo), vi consigliamo di tornare indietro e leggerle.

Per tornare all'indice dei principianti, fare clic [qui](./Principianti:-0.-Index).

## Contenuti
* [Quale versione utilizzare](quale-versione-utilizzare)
* [Binari precompilati](binari-precompilati)
* [Esecuzione dal sorgente Python](esecuzione-dal-sorgente-Python)
* [Quale versione utilizzare]([quale-versione-utilizzare)

## Quale versione utilizzare
Al momento dell'aggiornamento di questo paragrafo, c'erano due rami di MeerK40t in fase di rilascio:
0.6.x - la versione precedente di MeerK40t
0.7.x - l'ultima versione di produzione
0.7.x.by - una versione beta di una nuova versione di produzione con piccoli miglioramenti
0.8.0.bx - una prima versione della prossima iterazione principale, non adatta alla produzione.

Gli utenti che non sono esperti di MeerK40t, o che eseguono lavorazioni di "produzione" in cui vogliono ridurre al minimo i guasti legati al software, dovrebbero utilizzare la versione stabile 0.7.x di MeerK40t.

## Binari precompilati
I binari precompilati sono disponibili all'indirizzo https://github.com/meerk40t/meerk40t/releases.

Nella maggior parte dei casi, dovrebbe essere semplice scaricare i binari e installarli utilizzando le normali funzioni del sistema operativo.

Sono disponibili istruzioni dettagliate per i seguenti sistemi operativi:

* [ARM: Linux: Raspberry Pi](./Istalla:-Raspberry-Pi)
* [Intel: Linux: Mint](./Istalla:-Linux-Mint)
* [Intel: Linux: Ubuntu](./Istalla:-Linux-Ubunt)
* [Intel: Linux: Ubuntu 18.04.03](./Istalla:-Linux-Ubuntu-18.04.03)
* [Intel: Mac OSX](./Istalla:-Mac-OSX)
* [Intel: Windows](./Istalla:-Windows)

Da fare: come si può vedere, ci sono alcune voci duplicate o non coerenti. Se siete disposti a dare una mano e potete testare queste istruzioni, segnalare o provvedere a eliminare le parti duplicate o correggere incongruenze ed errori. Ogni aiuto è gradito

## Note:
I binari precompilati non dispongono di traduzioni complete e/o per tutte le lingue. Sebbene, questo potrebbe non essere un problema, potete fornire il vostro contributo alla [traduzione](./Tech:-Foreign-Language-Translations), in tal modo la situazione potrebbe cambiare.

## Esecuzione dal sorgente Python
Gli eseguibili preconfezionati di cui sopra consistono di interprete Python compilato, in qualsiasi pacchetto Python compilato e in un'istantanea del codice sorgente di MeerK40t.

Un'alternativa all'installazione e all'esecuzione di un eseguibile è quella di installare separatamente Python, i pacchetti Python correlati e una copia (snapshot o clone Git) del codice sorgente di MeerK40t.

## Perché farlo?

* Non è disponibile un eseguibile per l'architettura hardware e il sistema operativo in uso, ma sono disponibili una versione di Python e tutti i pacchetti Python necessari.
* Si vuole contribuire allo sviluppo di MeerK40t stesso o di un plugin.
Ciò richiede una certa conoscenza tecnica di Python e sarà più difficile da supportare rispetto a un eseguibile confezionato.

Seguire le istruzioni di installazione dettagliate per l'esecuzione da sorgente Python.

## Pagina successiva
Dopo aver installato MeerK40t, il passo successivo nella formazione per principianti consiste nel [comprendere le basi della masterizzazione laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser)


Per tornare all'indice dei principianti, fare clic [qui](./Principianti:-0.-Index).

---
### Autori
Il team di MeerK40t è grato per l'aiuto di @Sophist-UK nella creazione di questa pagina. Se **tu** pensi che possa essere migliorata ulteriormente, sentiti libero di modificare la pagina e di aggiungere il tuo userid a questo elenco. 😃