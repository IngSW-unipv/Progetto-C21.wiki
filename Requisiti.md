# Requisiti funzionali
### Requisiti utente
Il sistema deve permettere di giocare una partita a Risiko. L'utente deve iniziare una partita inserendo il proprio nickname, quello di altri giocatori e eventuali player AI. Durante le fasi di gioco l'utente deve poter visualizzare:
* il numero di tank posseduti
* il numero di territori posseduti
* il numero di carte possedute
* la missione da svolgere per vincere

Durante la fase di "Draft" l'utente deve vedere il numero di tank da posizionare e deve poterli posizionare nei propri territori. 
Durante la fase di "Attack" l'utente può scegliere un territorio nemico da attaccare con un numero di dadi a scelta. 
Durante la fase di "Fortify" l'utente poter selezionare due territori in suo possesso per spostare dei tank. 

### Requisiti di sistema
Il sistema deve:
* in una prima fase poter mostrare le regole del gioco
* far scegliere ad ogni giocatore il proprio nickname
* dare la possibilità di aggiungere player AI
* permettere l'avvio della partita solo se raggiunto un minimo di 3 giocatori
* attivare o disattivare l'audio fornito dal gioco
* in base al numero di giocatori assegnare il corretto numero di territori
* in base al numero di giocatori assegnare il corretto numero di tank
* mostrare il numero di tank presenti su ogni territorio
* in un primo turno far posizionare tre tank per volta 
* nei turni successivi le fasi di gioco verranno divise in tre:
> * fase di draft
> > * in questa fase il giocatore riceve un numero di tank pari a:
> > > * il numero dei territori posseduti diviso per tre (arrotondato per difetto)
> > > * sommato al numero di tank bonus per ogni continente posseduto
> > > * sommato al numero di tank bonus ottenuti dalla combinazione di tre carte possedute dal giocatore
> > * il giocatore deve posizionare tutti i tank ottenuti nei territori da lui posseduti poi può passare alla fase successiva
> * fase di attack
> > * il giocatore deve poter scegliere un suo territorio e successivamente un territorio avversario da attaccare
> > * successivamente il giocatore deve scegliere il numero di dadi con cui attaccare 
> > * in caso di conquista il giocatore sceglie se spostare ulteriori tank nel territorio vinto
> > * in caso di conquista il giocatore riceve una carta
> * fase di fortify
> > * in questa fase il giocatore seleziona due territori in suo possesso e decide quanti tank spostare da uno all'altro
* finite le tre fasi di gioco il turno passa al giocatore successivo
* durante tutte le fasi di gioco l'utente deve poter visualizzare:
> * il numero di tank posseduti
> * il numero di territori posseduti
> * il numero di carte possedute
> * la missione da svolgere per vincere
* quando un giocatore raggiunge la sua missione vince la partita
* quando un giocatore vince appare una schermata di vittoria con i dati del giocatore vincente

# Requisiti non funzionali
### Requisiti di prodotto
* l'interfaccia grafica deve ricordare la tavola da gioco del Risiko
* le dinamiche del gioco devono essere più simili possibile al gioco da tavolo
* il gioco deve essere facilmente comprensibile dall'utente

### Requisiti organizzativi
* il progetto deve essere sviluppato in Java
* utilizzo di JavaFx e FXML per sviluppare la grafica
* utilizzo di JUnit per lo svolgimento di alcuni test