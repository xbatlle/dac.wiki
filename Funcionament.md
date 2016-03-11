Descripció del funcionament esperat d'en DAC.

## En DAC és un robot autònom i complidor. Té un interruptor que permet engegar i apagar.

En engegar:
* S'encén un LED verd a baixa intensitat quan ja s'ha carregat el programa. Vol dir que està a l'espera de rebre instruccions.

Quan rep una instrucció:
* Si és de tipus programa, la memoritza. El LED verd augmenta d'intensitat un segon.
* Si és FES, realitza per ordre les instruccions memoritzades. El LED verd augmenta d'intensitat un segon.
* Si és de còpia, realitza una còpia de la següent targeta a la posterior. El LED blau s'encén fins que hi posem la targeta a copiar, aleshores baixa d'intensitat fins que hi posem la targeta destí. Aleshores queda intermitent fins que acaba de copiar i queda altra vegada en estat d'espera.

## Instruccions tipus programa CONJUNT A
Les instruccions de programa són les següents.
* Avança. Instrucció que fa avançar en DAC 20cm.
* Gira dreta. Instrucció que fa girar 90 graus en DAC a la dreta.
* Gira esquerra. Instrucció que fa girar en DAC 90º cap a l'esquerra.
* Verd. Instrucció que engega el LED verd 2 segons.
* Blau. Instrucció que engega el LED blau 2 segons.
* Vermell. Instrucció que engefa el LED vermell 2 segons.
* Sirena. Instrucció que posa el LED en format sirena multicolor.

## Instruccions tipus programa CONJUNT B
* Avança. Instrucció que espera un nombre a continuació que indica els cm que avança.
* Gira dreta. Instrucció que espera un nombre a continuació que indica els graus de gir a la dreta.
* Gira esquerra. Instrucció que espera un nombre a continuació que indica els graus de gir a l'esquerra.
* LED. Instrucció que espera 2 arguments: COLOR i DURADA en segons.

