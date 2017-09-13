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

Alla löser samma kedja av ord, även om alla inte alltid är på samma ord. På så sätt får ingen mer eller mindre svåra ord än andra.

> erike: !gemig <br/>
> ladder: DATORSPLE <br/>

> sandell: !gemig <br/>
> ladder: DATORSPLE <br/>
> sandell: DATORSPEL <br/>
> ladder: Korrekt! Nästa är VANTRIVSA <br/>

> erike: !gemig <br/>
> ladder: DATORSPLE <br/>
> erike: SPELDATOR <br/>
> ladder: Korrekt! Nästa är VANTRIVSA <br/>

Om ett ord har flera lösningar så måste alla lösningar hittas:

> erike: !gemig <br/>
> ladder: DATORSPLE <br/>
> ladder: !! Det finns två lösningar !! <br/>
> erike: SPELDATOR <br/>
> ladder: Korrekt, 1 av 2 ord hittat. <br/>
> erike: !gemig <br/>
> erike: DATORSPLE <br/>
> erike: REPSOLDAT <br/>
> ladder: Korrekt! Nästa är VANTRIVSA. <br/>

## Interaktion
Alla interaktion sker i privat-meddelande. Boten svarar inte på något kommando i någon publik kanal.

Vi ska inte räkna med att alla kommer delta. Bara personer som deltar, genom att hämta ett ord, finns med i poängresultatet.

## Poängsättning
En poäng för varje lösning. Två minuspoäng för varje skippat ord.

Poängen återställs måndag morgon kl 8. Poängen räknas alltså under en hel vecka.

Alternativt har man poängen dagligen.

Antingen kan man be om nuvarande poängställning, eller så håller vi ställningen hemlig tills det återställs.

Man skulle också även kunna hålla exakta poängen hemlig, men säga åt varje person plats man har i poängställningen.

> erike: !gemig <br/>
> ladder: DATORSPLE <br/>
> erike: SPELDATOR <br/>
> ladder: Korrekt! Du har nu plats 3. Nästa är VANTRIVSA <br/>

Ett alternativ till att skippa ord är att ge ledtrådar.
Från sandell:

> Eller så har man typ 3p för fullt ord. 1 med en ledtråd. 0med båda ledtrådarna och -5 om man skippar
> 
> Jag gillar det lite för jag gillade Advent of Codes fina scoreboard med Guldstjärnor för komplett lösning, silver för ena och grå plutt för ingen, per dag. Fast nu per ord då.

Man kan också räkna hur lång tid en person tar på sig att lösa nian. Då måste man ha det så att man bara får nästa nia när man ber om det. 

## Veckans bajsord
Sandell föreslog att ha veckans bajsord. Det är det ord som varit mest jobbigt att lösa. T.ex. baserat på hur många försök folk gör totalt, eller hur lång tid det tagit.

## Lagring
All poängställning och var man är i nian måste persisteras.

## Pusselkedja
Alla löser samma ord. Pusselkedjan skulle kunna vara pseudoslumpmässig. När kedjan återställs, t.ex. varje måndag morgon kl 8, så väljs ett slumpfrö ut. Vi använder någon algoritm för att generera en deterministisk kedja ord från det slumpfröet. 

Då skulle man potentiellt kunna lagra bara slumpfröet, och hur många ord man har löst/skippat för varje spelare. Sedan kan kedjan återskapas, om det behövs.