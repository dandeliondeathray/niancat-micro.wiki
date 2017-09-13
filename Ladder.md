Problemet är att ibland går det väldigt fort att lösa dagens nia. Ibland blir det också svårt att hitta roliga olösningar.

En lösning är att introducera en ny bot som genererar automatiska nian. Tanken är att när man löser en så får man nästa nia. Då kan det bli ett tävlingsmoment, om boten håller koll på hur många pussel man löst.

Man ska även kunna skippa en nian, utifall att man får ett konstigt ord som är svårt att hitta.
Om man håller poäng så bör man då få extra minuspoäng. Eller så får man bara ett visst antal varje dag. Helst ser jag att man får extra minuspoäng, för annars måste man hålla koll på hur många skippade nian man har för en given dag.

## Hur den kommer fungera
Vi kallar boten för "ladder" tills vidare.

Erik hämtar pusslet och löser en:

> erike: !gemig <br/>
> ladder: DATORSPLE <br/>
> erike: SPELDATOR <br/>
> ladder: Korrekt! Nästa är VANTRIVSA <br/>

Felaktiga ord ger samma svar som nian.

> erike: !gemig <br/>
> ladder: VANTRIVSA <br/>
> erike: VANTRAVIS <br/>
> ladder: Ordet VANTRAVIS finns inte med i SAOL. <br/>

Hämtar man ett nytt pussel så får man samma, tills man löst det, eller skippat ordet.

> erike: !gemig <br/>
> ladder: VANTRIVSA <br/>
> erike: !gemig <br/>
> ladder: VANTRIVSA <br/>

Man kan skippa ett ord
> erike: !gemig <br/>
> ladder: VANTRIVSA <br/>
> erike: !skippa <br/>
> ladder: Lösningen var VANTRIVAS. Nästa är PUSSGRUKA <br/>


