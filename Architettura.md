L'architettura del progetto è del tipo Model-View-Controller (MVC), l'obbiettivo di questa architettura è la separazione tra i dati, la loro rappresentazione e l'interazione da parte dell'utente. 
Questa architettura è divisa in tre parti:
* Model: si occupa di mantenere i dati e le operazioni che li manipolano
* View: gestisce la parte di presentazione dei dati e gestisce l'interazione tra questi ultimi e l'utente
* Controller: riceve i comandi dell'utente tramite la View e li comunica al Model e alla View

![](https://upload.wikimedia.org/wikipedia/commons/a/a0/MVC-Process.svg)

# View
La parte di view è gestita tramite FXML e JavaFX, implementate tramite SceneBuilder
# Controller
### MenuController
Richiama il menù iniziale di gioco dove l'utente inserisce i nomi dei giocatori e se sono AIPlayer o no. Inoltre dal menù iniziale si possono visualizzare le regole del gioco in italiano e in inglese. 
Una volta inseriti il numero e il nome dei giocatori richiama la grafica della plancia di gioco e il GameController. 
### GameController
Gestisce le fasi e i turni di gioco per i giocatori, collega fra loro i diversi controller. In qualsiasi momento può accendere o spegnere l'audio di gioco, richiama la schermata per visualizzare la missione del giocatore, richiama la finestra di info dei vari player, solo nella fase di Attack permette di aprire la finestra di attacco, solo nella fase di Fortify permette di spostare le truppe da un territorio ad un altro aprendo la finestra apposita. Controlla che la missione sia stata completata e in caso di vittoria mostra la schermata di vittoria
### AttackController 
Gestisce la fase di attacco e difesa, permette inoltre di usare il blitz (attacca il territorio avversario fino alla vittoria o fino a quando il territorio posseduto possiede solo un tank)
### CardSceneController
Controlla che le carte in nostro possesso possano formare un tris valido per ottenere dei tank bonus
### DisplacementController
Utilizzata nella fase Fortify e in caso di vittoria contro un territorio avversario permette di spostare un numero a nostra scelta di tank da un territorio ad un altro
### InfosWindowController
In base alla fase di gioco richiama una finestra richiama una finestra che ci mostra delle informazioni utili al gioco
### MissionImageController
Permette di visualizzare una finestra con le informazioni relative alla missione che dobbiamo svolgere
### PlayerInfoController
Richiama una finestra che mostra delle informazioni dettagliate per ogni giocatore
### SoundController
Gestisce i vari suoni di gioco durante le varie fasi
### WinSceneController
In caso di vittoria mostra le informazioni dettagliate del player vincente e della missione che doveva svolgere

# Model
Nel model sono contenute le informazioni dei Player, delle carte, dei territori, dei continenti, delle missioni e dei dadi. La classe RisikoGame contiene tutte le informazioni di gioco necessarie
