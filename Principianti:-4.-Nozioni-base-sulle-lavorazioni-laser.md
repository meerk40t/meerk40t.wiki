Lo scopo di questa pagina della Wiki è offrirti una panoramica delle molte possibilità della tua macchina laser insieme a MeerK40t. L’obiettivo è aiutarti a capire quali operazioni potresti dover eseguire in MeerK40t per ottenere incisioni e tagli di buona qualità.

Se non hai ancora letto le indicazioni di sicurezza riportate nella pagina [Preparazione dell'hardware del K40 e non solo](./Principianti:-2.-Preparazione-Hw-K40-e-non-solo), oppure non hai ancora installato MeerK40t, ti consigliamo di tornare indietro e completare prima quelle sezioni: [Installazione di MeerK40t](./Principianti:-3.-Installazione-Meerk40t)

Se vuoi tornare all'[Indice per principianti](./Principianti:-0.-Index) clicca [qui](./Principianti:-0.-Index).

## Contenuto
* [Vettori e Bitmap](#vettori-e-bitmap)
* [I 4 diversi tipi di incisione](#4-diversi-tipi-di-incisione)
* [Una breve lezione di fisica](#una-breve-lezione-di-fisica)
* [Salute e Sicurezza](#salute-e-sicurezza)
* [Materiali che puoi incidere al laser](#materiali-che-puoi-incidere-al-laser)

## Vettori e Bitmap

La differenza tra vettori e bitmap (o raster) è più semplice di quanto sembri:

* **Un vettore** è essenzialmente una linea molto sottile: può essere dritta o curva, ma rimane sempre estremamente fine. In teoria ha una larghezza infinitamente piccola; nell’incisione laser, invece, la sua larghezza corrisponde al diametro del punto laser, che è una frazione infinitesima di pollice o centimetro.  
  I vettori vengono usati, ad esempio, per definire il bordo di un disegno da ritagliare o i contorni delle lettere da incidere. Nel caso delle lettere, i vettori sono spesso uno o più loop chiusi e possono includere un colore di riempimento o una sfumatura.

* **Una bitmap** è una matrice bidimensionale di punti (pixel) tutti della stessa dimensione. Ogni punto può avere un colore diverso oppure, nel caso dell’incisione laser, un livello di grigio che rappresenta una diversa intensità/luminosità.  
  A volte limitiamo i pixel al solo bianco e nero, senza sfumature. Le fotografie vengono memorizzate come bitmap (in vari formati di file) e anche molti diagrammi che potrebbero essere descritti tramite vettori vengono talvolta forniti come immagini raster.

## 4 diversi tipi di incisione

In sostanza, il laser può incidere in due modi principali:

* [Incisioni vettoriali](#incisioni-vettoriali)
* [Incisioni raster](#incisioni-raster)

Ognuno di questi due metodi ha due varianti operative, per un totale di quattro possibili modalità di incisione.

### Incisioni vettoriali

Nell’incisione vettoriale, nella sua forma più semplice, il laser si accende mentre la testa segue un percorso — orizzontale, verticale, diagonale o curvo — bruciando parte o tutto il materiale lungo quella linea. Poiché il raggio laser focalizzato è molto piccolo, il segno risultante è estremamente sottile.

Se il laser si muove rapidamente o lavora a potenza ridotta, l’incisione rimane superficiale e lascia una scanalatura leggera nel materiale. Questa operazione è chiamata **incisione vettoriale**.

Se invece il laser procede più lentamente, utilizza una potenza maggiore o ripassa più volte sullo stesso percorso, la profondità aumenta fino a poter attraversare completamente il materiale. In questo caso parliamo di **taglio vettoriale**.

### Incisioni raster

L’incisione raster utilizza un approccio completamente diverso rispetto a quella vettoriale. Invece di seguire un singolo percorso, la testa del laser “spazza” un’intera area muovendosi avanti e indietro — di solito lungo l’asse X — e spostandosi leggermente sull’altro asse a ogni passaggio. Durante questo movimento il laser viene acceso e spento a velocità estremamente elevate, anche migliaia di volte al secondo, creando zone incise e zone non incise.  
Il principio è simile a quello delle vecchie stampanti a matrice di punti: riga dopo riga, l’immagine viene costruita tramite una sequenza di punti. In realtà, anche molte stampanti moderne lavorano con una logica di scansione simile, pur nascondendo questa complessità all’utente.

Le fotografie — essendo già immagini bitmap — devono essere incise con questo metodo. Inoltre, quando si vuole incidere il riempimento interno dei vettori (ad esempio per ottenere superfici piene, ombreggiature o pattern), l’incisione raster è l’unica modalità che permette di ottenere questo risultato.

Duebrevi spezzoni di video tratti da YouTube (pochi secondi) che mostrano questi due tipi di incisione.
* [Vettoiriale](https://youtu.be/rt6B5W4JdCA?t=258) taglio/incisione
* [Raster](https://youtu.be/rt6B5W4JdCA?t=585)

Quindi ora abbiamo descritto quattro tipi di operazioni di incisione:

1. **Taglio vettoriale**
2. **Incisione vettoriale**
3. **Riempimento vettoriale (Raster)**
4. **Incisione di immagini Raster**

Quando esamineremo l’interfaccia utente nella prossima sezione, ritroveremo immediatamente queste quattro modalità così come sono presentate in MeerK40t.

### Formati di file

MeerK40t supporta l’incisione a partire dai seguenti tipi di file:

* **SVG** – formato pensato principalmente per i vettori, ma che può includere anche immagini raster. È il formato più completo e versatile per preparare i disegni destinati a MeerK40t. Esistono diversi programmi per creare o modificare file SVG, ma quello più utilizzato nella comunità K40 e più in generare dell'open source è [Inkscape](https://inkscape.org/).

* **JPG, PNG, GIF** – formati di immagine raster. Sono ideali per fotografie, loghi bitmap o qualsiasi grafica basata su pixel.

* **DXF** – formato vettoriale molto diffuso in ambito CAD. È utile per importare disegni tecnici o percorsi creati con software di progettazione meccanica.

## Una breve lezione di fisica

È utile ricordare che il laser K40 incide bruciando, fondendo o vaporizzando la superficie del materiale. Questo avviene perché la luce laser viene concentrata in un punto estremamente piccolo. Anche se la quantità di energia che ricevi stando al sole è molto maggiore di quella emessa dal macchina laser di questa fascia, sulla spiaggia questa energia è distribuita su tutta la superficie del corpo; il laser, invece, concentra una quantità minore di energia in un’area minuscola, generando comunque temperature molto elevate.

Restando ancora per un momento nell’analogia della spiaggia: se esci dall’ombra e ti esponi al sole, più a lungo rimani esposto, più ti scaldi. Lo stesso accade con il laser. Più a lungo il raggio rimane sullo stesso punto del materiale, più quel punto si scalda e più viene bruciato. In altre parole, la quantità di materiale rimosso dipende sia dalla potenza impostata **sia** dalla velocità con cui la testa laser si muove.  
***Maggiore è la potenza e/o più lento è il movimento, maggiore sarà la bruciatura.***

Allo stesso modo, se ti esponi al sole troppo a lungo ti scotti, mentre esposizioni brevi e ripetute portano ad abbronzarti senza scottature. Anche nell’incisione laser vale un principio simile: più passaggi veloci, anziché uno lento e molto potente, possono ridurre la carbonizzazione e produrre un risultato più pulito e gradevole.

**Nota:** Per materiali porosi come legno o pelle, puoi ridurre la carbonizzazione lasciando che il materiale assorba un po’ d’acqua prima dell’incisione.

❌ **[DaFare]** Breve video YouTube che mostra incisioni vettoriali su cartone o legno a diverse velocità e potenze.

## Salute e Sicurezza

Non ripeteremo qui le informazioni presenti nelle pagine [Questioni di sicurezza](./Principianti:-1.-Problemi-di-sicurezza) e [Preparazione dell’hardware K40](./Principianti:-2.-Preparazione-Hw-K40-e-non-solo).  
Se non hai ancora letto queste sezioni della Wiki, che descrivono i principali rischi per la salute e la sicurezza legati all’uso di macchine laser, ti consigliamo di tornare indietro e consultarle prima di proseguire.

## Materiali che puoi incidere
* Legno
* Carta e Cartone
* Pelle
* Acrilico
* Piastrelle ceramiche
* Ardesia

### Legno
Il legno, in tutte le sue varianti, è un materiale che si presta molto bene alle lavorazioni laser. Tuttavia, come già accennato, due parametri fondamentali determinano il risultato finale: **la velocità** e **la potenza** con cui si lavora il materiale.  

È facile intuire che anche **lo spessore** del legno abbia un ruolo importante: non tanto nelle semplici incisioni, quanto soprattutto nelle operazioni di taglio. Più il materiale è spesso, più energia sarà necessaria per attraversarlo completamente.

Nel caso dei pannelli multistrato — come compensati o lamellari — entra in gioco un ulteriore fattore: **la colla** utilizzata per unire gli strati. Alcune colle bruciano facilmente, altre oppongono maggiore resistenza, altre ancora producono fumi o residui che possono influenzare sia la qualità del taglio sia la facilità con cui il laser riesce a penetrare il materiale.

In sintesi, diversi elementi concorrono a determinare il comportamento del legno durante la lavorazione laser. Riassumerli tutti senza dilungarsi è difficile, perché ogni tipo di legno e ogni costruzione del pannello può reagire in modo diverso.

### Carta e Cartone
I materiali cartacei, sebbene possano sembrare intuitivamente “facili”, richiedono in realtà una certa pratica per ottenere risultati puliti. A causa della loro estrema facilità di combustione, è fondamentale calibrare con precisione **velocità**, **potenza** e **messa a fuoco** del fascio laser.

Il taglio può facilmente presentare bruciature evidenti o bordi anneriti, mentre le incisioni possono risultare troppo leggere e poco visibili oppure, al contrario, passanti. Inumidire leggermente il materiale può ridurre la carbonizzazione, ma comporta il rischio di deformazioni permanenti. Inoltre, alcune bruciature molto carbonizzate possono macchiare il lavoro durante la manipolazione.

I cartoni, come i pannelli di legno multistrato, sono fortemente influenzati dalla **colla** utilizzata nella loro produzione: alcune colle bruciano rapidamente, altre oppongono resistenza, e questo può incidere in modo significativo sulla qualità del taglio e dell’incisione.

### Pelle
I pellami sono relativamente facili da incidere e reagiscono bene al laser, producendo un contrasto netto e uniforme. Per quanto riguarda il taglio, l’esperienza può variare: alcuni tipi di pelle si tagliano senza difficoltà, mentre altri — soprattutto quelli più spessi o trattati — richiedono impostazioni più accurate e possono dare risultati meno prevedibili.

### Acrilico
L’acrilico (plexiglass) richiede in genere **velocità basse** e **buona potenza** per ottenere un taglio pulito. È sempre consigliabile effettuare alcune prove preliminari, perché il comportamento può variare in base al tipo di acrilico e allo spessore.

Una velocità troppo bassa combinata con potenza elevata — soprattutto senza un adeguato flusso d’aria — può causare la **fusione dei bordi** del taglio, che tendono ad attaccarsi tra loro, oppure può produrre un bordo di taglio a forma di **V**, poco definito nella parte superiore. In quella inveriore si possono formare macchie da "carbonizzazione per riflessione". 
Con materiali più spessi è possibile ottenere un taglio **non perfettamente ortogonale**, leggermente inclinato, a causa della divergenza del fascio laser.

Procedere invece troppo velocemente può generare una **dentellatura leggera** lungo il bordo e un effetto visivo più **opaco**, dovuto alla minore fusione del materiale e ad un raffreddamento troppo veloce.  
Nonostante questi dettagli, la lavorazione dell’acrilico rimane relativamente semplice, in modo simile a quella del legno.

Prestate attenzione ai **fumi**, che hanno un odore sgradevole e, nel caso di alcune plastiche e fumi possono essere **tossici**.

### Piastrelle ceramiche
Le piastrelle di ceramica smaltate, con le potenze e il tipo di macchine di cui trattiamo, possono essere **solo incise**, non tagliate. Una piastrella lavorata “tal quale” con un laser CO₂ subisce un effetto simile alla **sabbiatura** di una superficie vitrea: lo smalto viene micro‑fratturato e opacizzato. In questi casi, la modalità più efficace è l’**incisione raster**.

Piastrelle prodotte con lavorazioni o smalti differenti possono dare risultati leggermente diversi, ma l’effetto rimane comunque nell’ambito della “sabbiatura”.

Alcuni utenti hanno sperimentato tecniche creative applicando **più strati di vernice** sulla superficie della piastrella e incidendoli poi con parametri accuratamente regolati. Questo approccio può produrre immagini di grande impatto visivo.

### Ardesia
L’ardesia, come le piastrelle ceramiche, reagisce al laser con un processo molto simile: la superficie viene micro‑fratturata e opacizzata, producendo un effetto che ricorda una leggera sabbiatura. È possibile incidere immagini a tinta unita in tonalità di grigio oppure ottenere variazioni più sottili grazie al chiaroscuro generato dalla lavorazione raster.

## Pagina successiva
Ora che hai familiarità con i principali tipi di incisione laser e con i materiali che puoi lavorare, il passo successivo del tutorial per principianti è [comprendere l’interfaccia utente](./Principianti:-5.-Comprendere-interfaccia-utente).

Se non hai ancora letto le problematiche di sicurezza descritte nella pagina [Preparazione del tuo laser K40](./Principianti:-1.-Preparazione-Hw-K40-e-non-solo), oppure non hai ancora [installato MeerK40t](./Principianti:-2.-Installazione-MeerK40t), ti consigliamo di tornare indietro di uno o due passaggi e farlo prima di proseguire.  

Se desideri tornare all’[Indice per principianti](./Principianti:-0.-Index), puoi cliccare [qui](./Principianti:-0.-Index).

---
### Autori
Il team MeerK40t è grato per il contributo di @Sophist-UK e @Betaeta nella creazione di questa pagina.  
Se **tu** ritieni che possa essere ulteriormente migliorata, sentiti libero di modificarla e aggiungere il tuo ID utente a questo elenco. 😃

### Da fare
❌ **[DaFare]** Completare le sezioni dedicate ai diversi materiali, includendo immagini di esempio e link ad altre risorse utili.
