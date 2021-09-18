Abbiamo deciso di testare il metodo Battle della classe RisikoGame. 
Sono stati effettuati diversi test per mostrare alcune delle possibili combinazioni.

### testBattleWinP1()
attaccante con 3 carri     esito dadi 6 6 5 

difensore  con 2 carri	   esito dati 4 3 

vittoria dell'attaccante

### testBattleWinP2()
attaccante con 3 carri     esito dadi 3 2 1 

difensore  con 2 carri	   esito dati 4 3 

vittoria del difensore

### testBattleWinDefender()
attaccante con 2 carri     esito dadi 3 2  

difensore  con 2 carri	   esito dati 3 2 

vittoria del difensore

### testBattleLost1()
attaccante con 2 carri     esito dadi 3 3  

difensore  con 2 carri	   esito dati 3 2 

attaccante e difensore perdono un carro a testa

### testBattleLostAttacker3vs1()
attaccante con 3 carri     esito dadi 5 4 1  

difensore  con 1 carri	   esito dati 6 

vittoria del difensore

***

Questi test coprono una grossa fetta dei possibili esiti di una battaglia su Risiko.
In tutti i casi e' necessario inserire gli esiti ordinati poiche' il metodo rollDices della classe DiceShaker che genera l'esito del lancio dei dadi si occupa di ordinarne il risultato ed esso viene chiamato prima del metodo battle