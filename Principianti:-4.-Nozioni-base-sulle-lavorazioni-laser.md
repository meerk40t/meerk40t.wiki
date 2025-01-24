Lo scopo di questa pagina Wiki è darti un'idea delle numerose cose che puoi fare con il tuo K40 e MeerK40t, e speriamo che questo ti aiuti a capire meglio cosa potresti dover fare in MeerK40t per rendere la tua incisione laser un successo. Se non hai già letto le problematiche di sicurezza elencate nella pagina [Preparazione del tuo laser K40](./Principianti:-1.-Preparazione Hw K40 e non solo), o non hai ancora [installato MeerK40t](./Principianti:-2.-Installazione-MeerK40t), ti consigliamo di tornare indietro di uno o due passaggi e leggerle. Se vuoi tornare all'[Indice per principianti](./Principianti:-0.-Index) clicca [qui](./Principianti:-0.-Index).

## Contenuto
* [Vettori e Bitmap](#vettori-e-bitmap)
* [I 4 diversi tipi di incisione](#4-diversi-tipi-di-incisione)
* [Una breve lezione di fisica](#una-breve-lezione-di-fisica)
* [Salute e Sicurezza](#salute-e-sicurezza)
* [Materiali che puoi incidere al laser](#materiali-che-puoi-incidere-al-laser)

## Vettori e Bitmap
La differenza tra vettori e bitmap (o raster) non è difficile da capire:

* Un vettore è essenzialmente una linea molto sottile - può essere dritta o curva, ma è MOLTO sottile - in teoria ha una larghezza infinitamente piccola, ma nel caso dell'incisione laser è la larghezza del punto laser, che è una frazione infinitesima di pollice o centimetro.  Ad esempio, useresti un vettore per descrivere il bordo del disegno che stai per ritagliare, o forse i bordi delle lettere che stai per incidere sul materiale. Nel caso delle lettere, i vettori sarebbero normalmente uno o più loop chiusi, e in questo caso i vettori potrebbero avere un colore di riempimento o una sfumatura di colori.

* Una bitmap è una matrice bidimensionale di punti di dimensioni uguali - e ogni punto può essere di qualsiasi colore (o per l'incisione laser punti grigi di diversa intensità/luminosità). A volte limitiamo questi punti ad essere neri o bianchi piuttosto che sfumature di grigio. Le fotografie sono conservate in un computer come bitmap (in una varietà di formati di file), e a volte anche diagrammi che potrebbero essere descritti usando vettori sono forniti in formato immagine.

## 4 diversi tipi di incisione
In sostanza, ci sono due modi fondamentali in cui il tuo laser può incidere:

* [Incisioni vettoriali](#incisioni-vettoriali)
* [Incisioni raster](#incisioni-raster)

e ci sono due varianti per ciascuna di queste, dandoci quattro possibili operazioni di incisione.

### Incisioni vettoriali
In un'incisione vettoriale, nella sua forma più semplice, il laser si accende, la testa laser traccia un percorso, orizzontalmente, verticalmente, diagonalmente o in curve, e il laser brucia parte o tutto il materiale su quel percorso. Poiché il raggio laser focalizzato è molto piccolo, queste incisioni sono molto strette.

Se il laser passa sul materiale abbastanza velocemente o a potenza inferiore, la profondità dell'incisione sarà bassa lasciando una sottile scanalatura nel materiale. Questo si chiama **incisione vettoriale**.

Se si usa il laser più lentamente o a potenza maggiore, oppure si passa esattamente sullo stesso percorso più volte, la profondità dell'incisione sarà molto maggiore, e se lo si fa con sufficiente potenza si finirà per bruciare completamente fino all'altro lato del materiale. Questo si chiama **taglio vettoriale**.

### Incisioni raster
Un modo completamente diverso di incidere è quello di 'spazzare' un'area, con la testa che va avanti e indietro (normalmente nella direzione X) e spostarsi leggermente nell'altra direzione per ogni passaggio, accendendo e spegnendo il laser estremamente velocemente (fino a diverse migliaia di volte al secondo) per creare aree in cui il materiale viene inciso e aree in cui non lo è. Se sei abbastanza 'grande' da ricordare le stampanti per computer a matrice di punti che producevano immagini, questo è essenzialmente lo stesso concetto - e infatti, a meno che tu non stia ancora usando una stampante di tipo macchina da scrivere (Teletype), praticamente tutte le stampanti funzionano in questo modo oggi (anche se la stampante laser nasconde molto bene questa complessità).

Le fotografie - che sono già bitmap - devono essere incise in questo modo. E se si vuole incidere il riempimento all'interno dei vettori, anche in questo caso questo è l'unico modo per farlo.

TODO: Un breve video YouTube (20s) che mostra un K40 che esegue questi due tipi di incisione.

Quindi ora abbiamo descritto quattro tipi di operazioni di incisione:

1. **Taglio** vettoriale
2. **Incisione** vettoriale
3. Riempimento vettoriale **Raster**
4. **Immagine** Raster

e quando esamineremo l'interfaccia utente nella prossima lezione, vedrai immediatamente queste operazioni riportate in MeerK40t.

### Formati di file
MeerK40t supporta l'incisione dai seguenti tipi di file:

* SVG - principalmente progettato per i vettori, ma possono essere incluse anche immagini. Questo è il formato di file più completo per fornire i disegni da incidere a MeerK40t. Sono disponibili diversi programmi grafici per creare/modificare file SVG, ma quello più comunemente usato nella comunità K40 è [Inkscape](https://inkscape.org/).
* JPG, PNG, GIF - tutti questi sono formati di immagine (raster).
* DXF

## Una breve lezione di fisica
Si spera che tu capisca già che il laser K40 funziona bruciando (o fondendo ed evaporando) la superficie del tuo materiale, e che lo fa focalizzando una luce laser su un punto molto molto piccolo. Sebbene la quantità di energia che ricevi stando su una spiaggia di sole sia molto maggiore di quella emessa dal tuo laser K40, sulla spiaggia questa energia è distribuita su tutta la superficie del tuo corpo - ma focalizzando la minore quantità di energia del laser su un punto minuscolo, può creare un grande calore.

Restando alla nostra analogia sulla spiaggia ancora un po', se uscissi dall'ombra sulla spiaggia e poi tornassi nell'ombra, più a lungo rimarresti al sole più caldo diventeresti - e lo stesso vale per il laser. Più a lungo rimane sullo stesso punto del tuo materiale, più caldo diventerà il tuo materiale e più verrà bruciato. In altre parole, la quantità di materiale che il tuo laser brucerà dipende dall'impostazione di potenza del laser **e** dalla velocità con cui il laser si muove sul materiale. ***Più potente è il raggio laser e/o più lentamente si muove, maggiore è la bruciatura.***

Allo stesso modo, se rimani sulla spiaggia troppo a lungo ogni giorno, ti scotterai, ma se rimanessi per un breve periodo ogni giorno per diversi giorni, ti abbronzeresti invece di scottarti - e lo stesso vale per l'incisione laser, poiché spesso diverse incisioni a una velocità maggiore possono spesso produrre meno carbonizzazione e un risultato più gradevole.

**Nota:** Per materiali porosi come legno o pelle, puoi anche ridurre la carbonizzazione permettendo al materiale di assorbire acqua prima di inciderlo.

TODO: Breve video YouTube che mostra incisioni vettoriali su cartone o legno a diverse velocità e diverse potenze.

## Salute e Sicurezza
Non ripeteremo qui le informazioni dalle pagine [Questioni di sicurezza](./Principianti:-1.-Problemi-di-sicurezza) e [preparazione dell'hardware K40](./Principianti:-2.-Preparazione-Hw-K40-e-non-solo), ma se non hai ancora letto queste pagine Wiki riguardanti i potenziali rischi per la salute derivanti dal tuo K40, per favore torna indietro e leggile prima di procedere.

## Materiali che puoi incidere
* Legno
* Carta e Cartone
* Pelle
* Acrilico
* Piastrelle ceramiche
* Ardesia

### Legno
### Carta e Cartone
### Pelle
### Acrilico
### Piastrelle ceramiche
### Ardesia

## Pagina successiva
Ora che hai familiarità con i tipi di incisioni laser e i tipi di materiali che puoi incidere, il passo successivo del tutorial per principianti è [comprendere l'interfaccia utente](./Principianti:-5.-Comprendere-interfaccia-utente).

Se non hai già letto le problematiche di sicurezza elencate nella pagina [Preparazione del tuo laser K40](./Principianti:-1.-Preparazione-Hw-K40-e-non-solo), o non hai ancora [installato MeerK40t](./Principianti:-2.-Installazione-MeerK40t), ti consigliamo di tornare indietro di uno o due passaggi e leggerle. Se vuoi tornare all'[Indice per principianti](./Principianti:-0.-Index) clicca [qui](./Principianti:-0.-Index).

---
### Autori
Il team MeerK40t è grato per l'aiuto di @Sophist-UK nella creazione di questa pagina. Se **tu** pensi che possa essere ancora migliorata, sentiti libero di modificare la pagina e aggiungere il tuo ID utente a questo elenco. 😃

### Da fare
Le sezioni sui diversi materiali devono essere scritte con immagini di esempio e link ad altre risorse.
