# Modellazione di una saliera
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/ok.JPG)
Ho iniziato la modellazione di una saliera: come primo passaggio ho caricato l'immagine raffigurante l'oggetto e l'ho posta sul piano, da lì ho creato il primo solido che consiste nel corpo principale della saliera, un tronco di cono
![](https://github.com/FrancescaDosselli/labmod17_ex1/blob/master/img/tutorial/1:%20tronco%20di%20cono.png)
ho in seguito bucato il solido, in modo tale che all'interno risultasse vuoto; ho sottratto due solidi della stessa forma, uno leggermente più piccolo dell'altro (margine di 0,5 cm) utilizzando il comando "proboolean" con "subtraction".
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/2%3A%20buco%20il%20cono.png)
Successivamente ho creato la parte superiore dell'oggetto, creando una cupola con il solido sfera:
![](https://github.com/FrancescaDosselli/labmod17_ex1/blob/master/img/tutorial/3:%20creo%20cupola.png) 
con lo stesso procedimento del tronco di cono, ho prima creato una sfera tagliata a metà "slice on" di 180° e ho sottratto due sfere (differenza raggi: 0,5 cm) in modo tale da creare una cupola cava all'interno
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/4%3A%20cupola%20bucata.png)
e infine ho unito i due solidi. 
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/5%3A%20unisco%20.png)
La saliera ha sulla parte superiore un ulteriore corpo sferico, leggermente ruotato rispetto all'asse, che ho creato sempre con il soldio sfera, tagliato a metà e succssivamente bucato;
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/6%3A%20creo%20cupola%20superiore.png)
poi ho applicato la cupola superiore alla saliera, ruotandola con il comando "rotate".
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/7%3A%20unisco%20cupola%20superiore.png)
## Modellazione
Ho iniziato la modellazione per rendere l'oggetto il più veritiero possibile: ho convertito l'oggetto in un "edit poly", comando fondamentale che permette di modficare il modello e di modellarlo il meglio possibile e ho utilizzato in un primo momento il comando "turbosmooth" per creare superifici più morbide;
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/8%3A%20turbosmooth.png)
successivamente ho creato delle ulteriori linee con "circle" che ho poi scalato in base al risultato che desideravo ottenere utilizzando "scale", ho poi utilizzato il comando "chamfer" per rendere l'oggetto più smussato.
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/9%3A%20chamfer.png).
### Preparazione per il render
Ho scelto la risoluzione del rendering e ho impostato lo sfondo bianco, poi ho aggiunto un box che ho posto come base dell'oggetto e ho aggiunto una luce di tipo "skylight".
Ho scelto i materiali cercando di dare all'oggetto un effetto vetro (in quanto è il materiale autentico della saliera) e infine ho impostate 3 visuali dell'oggetto con accanto la fotografia rappresentativa dell'oggetto posto frontalmente; 
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/11%20impostazione%20per%20render.png)
infine ho avviato il render.
![](https://raw.githubusercontent.com/FrancescaDosselli/labmod17_ex1/master/img/tutorial/12%20render.png)



