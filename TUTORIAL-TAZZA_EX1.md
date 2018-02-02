##  1.INSERIMENTO IMMAGINE
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/1.importazione%20immagine.PNG)
### Prima di iniziare a modellare inserisco un'immagine frontale della tazza da utilizzare come riferimento sia per la forma dell'oggetto sia per le proporzioni. 
### Per inserirla mi servo di un piano delle dimensioni della fotografia che intendo utilizzare.

## 2.COSTRUZIONE PARALLELEPIPEDO DI BASE
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/2.costruzione%20parallelepipedo%202.PNG)
### Una volta inserita l'immagine possiamo partire col la modellazione.
### Per comodità ho deciso di lavorare con due viewport come si vede in fotografia: in quella di sinistra ero solita tener la visione in pianta dell'oggetto mentre quella di destra mi è servita per apportare le modifiche al modello nel corso dello svolgimento.
### Utilizzando "box" nel menu delle primitive a destra inizio a modellare un parallelepipedo che si sovrappone perfettamente al corpo centrale della tazza e lo converto in "Editable poly". Faccio inoltre in modo che la faccia di base dello stesso sia un quadrato andando ad inserire le misure corrette (prendendo come lato di riferimento la larghezza della tazza ricavata dalla fotografia) aiutandomi con la visione dall'alto nella viewport di sinistra.

## 3.COSTRUZIONE FORO SUPERIORE 
## 3.1.
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/3.%20costruzione%20buco%20sopra.PNG)
### Ora dobbiamo creare la struttura per estrudere verso l'alto un cilindro dal nostro parallelepipedo. Lavoriamo con la vista dall'alto.
### Per farlo inizio ad inserire 4 loop che vanno a delimitare sulla faccia superiore un quadrato i cui lati costituiranno la massima estensione possibile del foro che andremo a fare.
### Una volta creata la faccia quadrata delimitata dai 4 loop la seleziono col comando"Polygon" nella finestra a destra "Selection" e sempre nel menu a destra trovo il comando "Tassellate" in "Edit Geometry" che mi va a suddividere in altri 4 quadrati la faccia.
### A questo punto seleziono i vertici in diagonale col comando "Vertex" e li collego con "Connect" che trovo in "Edit vertices" per entrambe le diagonali.

## 3.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/4.connect%20edges.PNG)
### Ora siamo pronti per realizzare la nostra faccia a cerchio all'interno del quadrato.
### Selezioniamo il vertice centrale del quadrato (nonchè punto d'incontro delle diagonali) e andiamo col comando "Chamfer" a creare un poligono a 8 facce regolando la sua estensione come desiderato.
### Andiamo adesso ad unire i lati del poligono con i lati opposti dei 4 quadrati più piccoli selezionando a due a due i lati ed utilizzando il comando "Connect" aumentando a piacere il numero di collegamenti.

## 3.3
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/5.rendere%20tondo%20il%20foro.PNG)
### E' possibile vedere il risultato di ciò che abbiamo spiegato fin ora.
### Selezioniamo ora tutti i vertici presenti sui lati del poligono creato.

## 3.4
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/6.buco%20sopra%20completo.PNG)
### Andare ora nella lista dei modificatori e cercare "Speriphy" per convertire il poligono in un cerchio perfetto.
### Cliccare ora nel Menu a destra sul modificatore appena inserito col tasto destro, cliccare "Convert All" e poi ancora "Yes".

## 4.ESTRUSIONE CERCHIO CREATO PER CREARE IL CILINDRO SUPERIORE
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/7.estrudi.PNG)
### Selezioniamo ora con "Polygon" la faccia a cerchio appena creata e con il comando "Extrude" la estrudiamo fino all'altezza completa della tazza utilizzando sempre il riferimento della foto.

## 5.CREO SPESSORE ALL'IMBOCCATURA E FORO
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/8.inset.PNG)
### Sempre con la faccia rotonda selezionata servendomi del comando "Inset" creo internamente un cerchio più piccolo lasciando una corona circolare di uno spessore minimo che andrà a costituire lo spessore dell'imboccatura della tazza.
### Il cerchio più interno costituirà il foro, seleziono quindi la faccia e la cancello.

## 6.COSTRUZIONE MANICO 
## 6.1
### ![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/9.loop%20per%20manico.PNG)
### Per relizzare il manico inizio ad inserire opportunamente nel parallelepipedo 4 loop orizzontali e 2 verticali che intersecandosi vanno a creare le due facce che costituiranno i punti di ancoraggio del manico.

## 6.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/10.disegno%20manico%20con%20spline%20e%20lo%20posiziono%20al%20centro%20del%20solido.PNG)
### Rimettiamo nella viewport la visione frontale e con lo strumento "line" nel menu a destra sezione "Shapes" vado a creare una spline che segua la forma del manico in fotografia. Una volta fatto la allontano leggermente verso l'esterno e la posiziono in pianta centralmente rispetto ai loop che delimitano le facce di ancoraggio del manico.

## 6.3
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/11.estrudo%20lungo%20la%20spline.PNG)
### Selezioniamo ora la faccia di ancoraggio del manico come mostrato e con il comando "Exstrude along spline" si andrà a formare la struttura del manico.

## 6.4
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/12.cancello%20le%20ultime%20facce%20x%20connettere%20manico%20a%20tazza.PNG)
### Elimino le facce in eccesso rientranti nella struttura di base nella parte terminale del manico.

## 6.5
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/13.bridge%20manico%20tazza.PNG)
### Vado ora con il comando "bridge" a chiudere l'ancoraggio inferiore del manico selezionando prima i due lati superiori da unire per poi unire gli altri tre restanti come visibile nell'immagine.

## 6.6
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/15.%20raffinamento%20manico.PNG)
### Devo rendere adesso più sottile il manico per riprodurre il più fedelmente possibile l'oggetto in fotografia.
### Seleziono tutti i vertici interni e vado a spostarli leggermente verso quelli esterni. 

## 6.7
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/16.raffinimento%20manico%202%20vertici%20coppie%20.PNG)
### Cerco poi di aggiustare i quadrilateri deformati spostando i vertici interni in coppia

## 7.SMUSSAMENTO ANGOLI 
## 7.1
### ![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/17.%20costruzione%20vertici1.PNG)
### Procedo con lo smussamento degli angoli muovendo verso l'interno i loop posti inizialmente per creare il quadrato per il foro superiore (vedi punto 3).

## 7.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/19.costr%20vertice%203.PNG)
### Muovo i loop fino ad arrivare in prossimità dei vertici del cilindro come mostrato in figura.

## 7.3
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/20.%20fine%20smussamento%20angolo.PNG)
### Seleziono ora i vertici (sia superiori che inferiori) sugli spigoli e vado a muoverli verso l'interno. Il risultato è mostrato nell'immagine.

## 7.4
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/18.costruzione%20vertice%202.PNG)
### Una volta effettuata la procedura per un vertice gli altri li andiamo a ricreare nel medesimo modo aiutandoci con le visioni frontali e dall'alto andando a muovere i loop in modo tale che vadano a sovrapporsi a quelli già creati al fine di realizzare una topologia più regolare.

## 7.5
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/21.%20fine%20smussamento%20angoli%20totale.PNG)
### In figura è mostrato il risultato dopo aver effettuato il procedimento per tutti e quattro gli angoli.

## 8.ESTRUSIONE CIRCONFERENZA INTORNO AL CILINDRO
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/21.1%20estrusione%20cerchio%20concentrico%20sopra%20%2B%20vista%20problema%20angoli.PNG)
### Sul cilindro dell'imboccatura inserisco due loop orizzontali che delimitano la porzione da estrudere verso l'esterno.
### Una volta inseriti seleziono tutte le facce delimitate dai loop e con "Extrude" estrudo verso l'esterno dello spessore desiderato.
### Nell'immagine si vede inoltre che agli angoli mancano dei collegamenti fra i vertici affinchè il modello risulti corretto.

## 9.SISTEMAZIONE ANGOLI E COLLEGAMENTO FACCE CORPO CENTRALE CON IMBOCCATURA CILINDRIC,
## 9.1
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura23%20aggiustamento%20smussamento%20angoli.PNG)
### Procedo quindi con la sistemazione degli angoli.
### Utilizzando il comando "collapse" unisco i lati selezionati.

## 9.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura24%20collapse%20angoli.PNG)
### Risultato dopo aver collassato i due lati.

## 9.3
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura25%20connect%201%20angoli.PNG)
### Con il comando "connect" unisco a due a due i vertici per creare i collegamenti evidenziati in rosso.

## 9.4
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura26%20aggiunta%20loop.PNG)
### Inserisco nella struttura due loop verticalmente allineati coi vertici a cui dovranno poi unirsi.

## 9.5
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura27%20connect%202.PNG)
### Sempre con il comando "connect" creo i due collegamenti evidenziati ed eventuali altri collegamenti necessari o ritenuti opportuni.

## 9.6
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura28modifica%20angoli%20sopra.PNG)
### Accortami di aver creato delle facce triangolari procedo a sistemare cercando un modo per creare delle facce con quattro lati. Di seguito illustro il metodo da me utilizzato.
### Rimuovo i lati evidenziati.

## 9.7
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura29%20(2).PNG)
### Rimuovo anche questi lati evidenziati.

## 9.8
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura30.PNG)
### Con il comando "cut" creo delle facce quadrangolari connettendo i vertici come mostrato nell'immagine.

## 9.9
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura32%20make%20planar.PNG)
### Selezionare le facce contemporaneamente come mostrato ed utilizzare il comando "make plannar". 
### In seguito muovere i loop opportunamente per rendere meno spigoloso il collegamento fra il corpo centrale ed il cilindro.

## 9.10
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura33aggiunta%20cut%20angolo.PNG)
### Inserire nel quadrilatero posto in ogni angolo un vertice che suddivida ogni faccia quadrangolare in due facce quadrangolari utilizzando il comando "cut".

## 10. CREAZIONE FACCIA CIRCOLARE PER BASE INFERIORE TAZZA
## 10.1
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura34elimino%20edges%20bottom.PNG)
### Giriamo ora il solido in modo da visualizzarne la parte inferiore.
### Ci occupiamo ora di sistemare la base di appoggio della tazza.
### I lati selezionati sono da rimuovere e sono il risultato di tutte le operazioni effettuate sulla parte superiore della tazza.

## 10.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura35.PNG)
### Una volta rimossi i lati selezionati questa è la situazione. Nella parte inferiore dobbiamo andare a ricreare con lo stesso procedimento utilizzato per la parte superiore una faccia circolare che costituisce la base di appoggio.
### Modifichiamo quindi le facce rimaste negli angoli spostando i vertici (facendo attenzione a spostarli nella maniera più regolare possibile) in modo tale da lasciare al centro uno spazio sufficientemente esteso per la creazione di un quadrato delle dimensioni minime per la creazione del cerchio di base.

## 10.3
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura36%20GIUSTA.PNG)
### Unendo quindi i vertici sui quattro angoli con "connect" creare il quadrato di partenza per realizzare la faccia circolare.
### Per creare la faccia circolare andremo ora a ripetere il procedimento utilizzato per realizzare la faccia circolare superiore già spiegato nei punti precedenti.
 
## 10.4
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura38inset%20estrude.PNG)
### Una volta creato il cerchio andiamo nuovamente ad utilizzare il comando "inset" per poter creare una corona circolare da estrudere verso l'esterno con il comando "Extrude".

## 10.5
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura39bevel.PNG)
### Selezioniamo ora la faccia circolare interna ed andiamo a farla rientrare leggermente in maniera graduale utilizzando il comando "Bevel".

## 11 SISTEMAZIONE TOPOLOGIA PARTE INFERIORE BASE TAZZA
## 11.1
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura41creazione%20facce%20quadrangolari%20agli%20angoli.PNG)
### Procediamo ora con la sistemazione degli angoli della parte inferiore della tazza e col collegamento del corpo centrale in maniera graduale con la base circolare.
### Iniziamo eliminando in ogni angolo il lato selezionato nell'immagine per andare a creare con "cut" due facce quadrangolari ai lati del quadrilatero coincidente con l'angolo.
 
## 11.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura42faccequadrangolari%20angoli.PNG)
### Andiamo quindi a creare due facce di questo tipo.

## 11.3
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura43connect%20facce%20quadrangolari%20angoli%20smussati.PNG)
### Una volta effettuato su tutti e 4 gli angoli procedere collegando da angolo ad angolo le facce create con "connect" per gestire meglio il controllo della forma.

## 11.4
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura44topologia%20sotto.PNG)
### Qui è possibile vedere il risultato delle operazioni effettuate in merito a quanto spiegato.

## 11.5
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura45.aggiunta%20vertici%20con%20cut%20base%20tazza.PNG)
### Come abbiam già visto per i vertici agli angoli della parte superiore andiamo anche nella parte inferiore con "cut" ad aggiungere un vertice in ogni faccia quadrangolare (facendone risultare quindi due) nell'angolo per gestire meglio nella modellazione la forma dell'angolo.

## 11.6
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura46.vista%20base%20tazza.PNG)
### A seguito di varie sistemazioni di posizioni di vertici, loop, lati in modo da rendere il tutto simmetrico questo è il risultato della topologia della parte inferiore.

## 12 TOPOLOGIA FACCE SUPERIORI
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura47.vista%20dall'alto.PNG)
### Questa è la visione della topologia della parte superiore.

## 13 TURBOSMOOTH
## 13.1
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura48.turbosmooth.PNG)
### Applico il turbosmooth in modalità "hidden line" per far vedere il risultato.

## 13.2
![](https://github.com/martinacarozza/labmod17_ex1/blob/master/img/tutorial/Cattura49.tazza%20solida.PNG)
### Modello tazza con turbosmooth in modalità "Default Shading"
