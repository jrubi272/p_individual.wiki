L'objectiu d'aquesta pràctica és realitzar el joc Memory de cartes, ja treballat anteriorment, en VUE i Phaser.io.

En entrar a la pàgina apareixen 7 botons:

-Jugar al mode de joc normal
-Jugar al mode infinit, on la dificultat va augmentant a mesura que es superen els nivells
-Carregar partida
-Veure el rànquing en el mode infinit
-Opcions del mode normal
-Opcions del mode infinit
-Sortir al menú  anterior

Els canvis més rellevants del codi estan situats en el document "game.js". A l'inici de l'arxiu s'inicialitzen les variables
necessaries, com en cada programa, com per exemple l'array de les cartes o l'array de les parelles/cartes ja correctes, per després 
poder guardar correctament la partida.
Dintre la funció create(), just a l'inici, hi ha un "if" per a comprovar si hi ha partides guardades. Més endavant es troba un if-else
per a comprovar si s'empra una partida guardada, per tant, el jugador vol carregar una partida, en aquest cas es passen tots els valors
de la partida guardada a les variables. En el cas de que el jugador inicia una nova partida s'agafen els valors introduïts pel jugador
i es donen a les variables.

Més endavant es troba una funció per a comprovar si el jugador acerta o falla, si acerta, s'insereix la carta a l'array de correctes,
pero si falla, primer es comprova quina és la dificultat de la partida i es mostren un temps determinat les cartes.

Finalment es troba la funció per a guardar la partida.

----

Comentaris i problemes:

-Les cartes no es giren un cop iniciat el joc, no trobo l'error.
-El mode infinit, obviament tampoc funciona, encara que he fet algunes funcions que servirien per al mode, com l'augment de cartes
 i de dificultat(temps de mostrar cartes).
-El guardar i carregar partida tampoc funciona, he comentat en el codi el botó de guardar.
-He creat un menu d'opcions apart pel mode infinit, encara que no funciona del tot bé.
-El rànquing, com no es pot jugar, tampoc funciona bé, encara que he fet la funció d'ordenar les partides.

