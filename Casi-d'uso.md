# Use Case 1: Partita Risiko
## Scope: Giocare una partita a Risiko
## Level: User
## Primary Actor: Giocatore

## Main Success Scenario:
1.	Il Player richiede l’inizio di un nuovo gioco ed inserisce il numero di avversari.
2.	Ad ogni avversario viene assegnato un colore diverso.
3.	Viene casualmente scelto un Player che inizia il gioco.
4.	Vengono assegnati territori, obiettivi e numero di carrarmati tra i Player.
5.	Secondo un dato ordine, un Player svolge il proprio turno:


*a.	Il giocatore posiziona i carrarmati bonus che ha ricevuto all’inizio del proprio turno.
*b.	Il giocatore decide se dichiarare un attacco. (Ripetere questo punto fino a quando il giocatore decide di terminare la fase d’attacco oppure non possiede più territori con un numero di carrarmati superiore a 1 e confinanti con un territorio nemico).
*c.	Il giocatore decide se spostare, una volta per turno, un numero a sua scelta di carrarmati da un suo territorio ad un altro suo territorio, confinante con il precedente.
*d.	Se durante il turno il giocatore ha conquistato almeno un territorio, allora guadagna una carta.
*e.	Il giocatore passa il turno al giocatore successivo.

Ripetere il passo 5 fino a che un giocatore vince, raggiungendo così il suo obiettivo.
