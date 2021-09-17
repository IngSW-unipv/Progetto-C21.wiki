L'architettura del progetto è del tipo Model-View-Controller (MVC), l'obbiettivo di questa architettura è la separazione tra i dati, la loro rappresentazione e l'interazione da parte dell'utente. 
Questa architettura è divisa in tre parti:
* Model: si occupa di mantenere i dati e le operaiozni che li manipolano
* View: gestisce la parte di presentazione dei dati e gestisce l'interazione tra questi ultimi e l'utente
* Controller: riceve i comandi dell'utente tramite la View e li comunica al Model e alla View

![](https://upload.wikimedia.org/wikipedia/commons/a/a0/MVC-Process.svg)

# View
La parte di view è gestita tramite FXML e JavaFX, implementate tramite SceneBuilder
# Controller
### MenuController
Richiama il menù iniziale di gioco dove l'untente inserisce i nomi dei giocatori e se sono AIPlayer o no. Inoltre dal menù iniziale si possono visualizzare le regole del gioco in italiano e in inglese. 
Una volta inseriti il numero e il nome dei giocatori richiama la grafica della plancia di gioco e il GameController. 
### GameController
Gestisce le fasi e i turni di gioco per i giocatori reali, collega fra loro i diversi controller

# Model

