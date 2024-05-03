# Informe Treball Individual

## I. Introducció
Aquesta és l'última versió del Memory que hem anat desenvolupant al llarg del semestre.

## II. Descripció del diseny del joc
S'ha seguit les indicacions de l'enunciat. S'han fet dos modes de joc, un de una sola partida i altre infinit amb dificultat incremental en funció del nivell que es troba el jugador. En el mode infinit al acabar la partida es guarden les dades en el localStorage en un array on es guarden les 10 millors puntuacions.

## III. Descripció de les parts més rellevants de la implementació
S'ha intentat donar una mica d'estil difernciat al Memory que havia per defecte i s'ha afegit un nou tipus de carta. En altres aspectes s'ha intentat seguir al màxim el que es demanava pel treball. S'ha fet molt ús del localStorage per poder mantenir les dades entre rondes, per càrregar partides i per saber en quin estat es troba el joc (si es una nova partida, nova ronda o pàrtida carregada).

## IV. Conclusions i problemes trobats
Aquest treball m'ha ajudat molt a compendre els conceptes impartits a clase perquè he pogut veure d'una manera directa com afecten les diferents funcions i he entés el que feien al trobar errors i haver de solucionar-los. Per exemple tema localStorage o JSON no m'habien quedat gaire clars, però al utilitzar-los molt durant el treball els he acabat entenent. En el treball tinc dos problemes que s'han arreglat d'una manera millorable, no he trobat com poder fer una unicá pagina de joc i alterar només les escenes, he hagut de duplicar totes les pagines per tenir dos modes de joc. A part, no he trobat una manera d'exportar les opcions per defecte per poder iniciar partida el primer cop sense pasar per opcions i he hagut de copiar les opcions per defecte.