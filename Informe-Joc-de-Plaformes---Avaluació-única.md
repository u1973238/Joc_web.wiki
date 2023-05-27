Aquest joc ha sigut creat per l'avaluació única de Disseny i desenvolupament de jocs web en en grau de GDDV.

# Introducció

És un joc de plataformes creat utilitzant VUE.js i Phaser.io. 
En un principi volia crear un joc amb una mecànica semblant al PacMan, la qual recollies les estrelles en un mateix nivell i un cop les recollies totes es resetejava i augmentava la dificultat. M'hauria agradat poder crear un ScoreBoard en el menú principal per poder comparà diferents Scores i veure qui és el millor, però per raons de temps no he pogut.

# Descripció del disseny del joc 

El joc consisteix en un únic nivell en el qual el jugador haurà de recollir estrelles per aconseguir la màxima puntuació possible, evitar les bombes i a l'enemic. Un cop recollides totes les estrelles es creen una altre vegades les estrelles, una bomba més i l'enemic augmenta la seva velocitat.

## Habilitats:

### Doble Jump:

El jugador pot utilitzar un segon salt quan està a l'aire, tant si es perquè ha utilitzat el salt normal o ha caigut d'una plataforma.

### Dash:

El jugador pot transportar-se una distancia fixa en la direcció seleccionada, lo que l'hi permet evitar qualsevol obstacle en el camí. Aquesta habilitat te un Cooldown de 2 segons.

### Ground Pound:

Si el jugador està a l'aire pot utilitzar el ground Pound lo qual el farà baixar més ràpid i si entre amb contacte amb l'enemic el desactivarà durant un temps. Per cada cop que inhabilitis a l'enemic el temps desactivat serà més curt.

## Enemic:

Un enemic que es dirigeix cap a la posició del jugador, si es troca amb el jugador es Game Over. La seva velocitat i vida esta afectada per el nivell de dificultat. Per fe que per-hi vida el jugador haurà de fe Ground Pound sobre d'ell.

# Descripció de les parts més rellevants de la implementació

## Menu:

Segueix quasi la mateixa estructura que el Memory amb l'únic detall del el logo animat al passar el mouse per sobre. He intentat animar el logo en svg i en css però per alguna raó cap de les dues ha semblat funcionar. He acabat fent un .gif amb 4 dibuixos diferents amb svg. L'animació al passar per sobre, llavors l'hem fet al menu_controller, canviant la src de la imatge.

## Joc:

El joc base es el donat a classe o també el vaig trobar per tutorials.

Per la implementació del moviment l'enemic he calculat el vector normal cap el jugador i he fet que l'enemic es mogui amb una velocitat cap allà.

## Save/Load:

Es pot guardar la partida en el menu de pause i caregar-la des del menu principal. He utilitzat l'estructura donada als exemples de classe utilitzant el VUE.js. He tingut molts problemes amb el carregar la partida, ja que no se per quin motiu el joc no funciona i no detecta les col·lisions ni amb les estrelles ni amb els obstacles. L'error ve provocat per l'enemic, ja que si no es crea el load funciona be.

## Pause:

El menu de pausa consisteix en aturà les físiques del joc i activar el text amb les opcions. M'hauria agradat poder fe el menú amb botons en ves de text però s'hauria d'haver fet en icones i no tenia temps per fer els assets normals i per quan hi passes per sobre.
La opció menú retorna el menu pruincipal.
La opció Save guarda la partida i torna al menu principal.
I al opció resume retorna al joc, també es port retornar al joc apratant el botó de paus (ESC)

# Conclusions

Phaser sembla ser dels millors motors per fer jocs a la web amb JS i, veient els exemples que crea la gent, estic segur de que té un potencial molt més gran del que he pogut aprecitar. No trobo que cal sortir d'aquesta pràctica sent experts en Phaser però definitivament serveix com una bona introducció per buscar-hi més a fons.

# Manual d’usuari 

Opcions: Es pot regular la dificultat del joc. Aquesta afecta a la velocitat i vida de l'enemic.

Save/Load: Es pot guardar en meitat de la partida o estant en pause. 

Exit: No hi ha sortida
