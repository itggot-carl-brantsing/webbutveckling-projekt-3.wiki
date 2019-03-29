#### Vad blev jag stoltast över?
Jag är stoltast över utseendet på min sida. Jag tycker att jag fick ihop det bra och så att det ser i alla fall lite ut som en riktig sida. Jag är också stolt över att jag lyckades fixa min menu till desctop, det var svårt.
#### Vad var svårast?
Svårast var grid och menu till desctop.
#### Vilka förbättringar kan du göra?
Grid. Om jag hade gjort ett bättre grid i början och hade bättre förståelse för grid så skulle omkodningen av mobil till desctop inte vara så svårt. 
### 19-03-29
#### Vad har jag gjort idag?  
Jag har gjort en favicon för min sida.Jag tänkte att eftersom jag inte kommer att vissa upp alla mina desctop versioner så försöker jag förbättra min mobil version. Jag gjorde foto optimering för desctop.
#### vilka problem stöte jag på?
Inga problem idag förutom tid. Jag hann klart med min index.html för desctop men inte mer.
### 19-03-28
#### Vad har jag gjort idag?  
Idag har jag börjat med media curies, men jag hinner inte bli klar med min desctop version. Jag har gjort klart min index.html. Behöver endast ändra bilder till lämplig pixelstorlek. 
#### vilka problem stöte jag på?
Problemet som jag stöte på var med menyn. Det delar upp sig i ett grid fel och ett position fel, fast de är lite beroende av varandra. Då menyn var tvungen att vara framme på desctop versionen så fick jag börja med att ta bort/stänga av lite kod. Den satt sig konstigt och länk iconerna vissade inte sig. Problemet vissade sig att vara position fixed gjorde så att flera lådor la sig på varandra. Första steget var att ta bort alla position fixed. Detta fixade länkarna men ett nytt problem skapades i mobil versionen funkade inte animationen. Då fick jag skapa en madia curie som gav vilkoret att när det är mobilstorlek ska position fixed aktiveras. För att lösa grid problemet (mina lådor la sig tillsammans med menu) så skapade jag ett grid i main med tre columer.
#### Vad ska jag göra nästa gång? 
Se till så att mina andra sidor ser ut som de ska och lägga in alla bilder (optimerade). 
#### Vad ska jag tänka på tills nästa gång?
Position är farligt som ger massor av svåra fel. 
### 19-03-27
#### Vad har jag gjort idag?  
Idag har jag gjort klart min info.html och båda mina äventyr sidor. Under arbetet försökte jag jobba med semantisk HTML så mycket som möjligt för att förtydliga för mig själv och andra. 
#### vilka problem stöte jag på?
Problemet återstod från senaste gången. Jag var tuvungen att fixa så att mina lådor där mina bilder ska ligga i info.hmtl. Jag löste detta efter lite snack att jag var tvungen att skapa ett grid i ett grid. Så jag skapade en div som jag döpte till content och den omsluter alla bilderna i main. För fixa gridet sedan skrev jag in display: grid, grid-template-columns: auto auto och grid-template-rows: auto auto. Eftersom jag hade fyra stycken lade de sig två och två. Till problemet med footern så valde jag att efter lite tankegång så valde jag att istellet anpassa de andra då jag finner detta mer givande i slutändande och som talesättet "mer kött på benet" på varje sida. 
#### Vad ska jag göra nästa gång? 
Nästa är media curis och optimera alla bilder och lägga in dem. 
#### Vad ska jag tänka på tills nästa gång?
Tänka på vad jag ska skriva i föräldraclasses och vad som ska skrivas i barnclasses.
### 19-03-26
#### Vad har jag gjort idag? 
Idag har jag gjort klart min web.html och i princip min info.hmtl. Jag har photoshopat mina bilder som ska representera mina äventyr. Sedan har jag skapat två div class= "nav" under varje äventyr. Dessa kommer agera som namnskyltar eller pris på äventyret. Sedan har jag i princip gjort klart min info.html. Där har jag skapat de lådor som ska finnas i den, lagt till en footer och gjort den till lämplig storlek. 
#### vilka problem stöte jag på?
När jag skulle följa mina skisser så funkar inte riktigt konceptet med att ha % av allting, detta gav resultat som inte alls liknade det jag hade tänkt mig. Jag löste detta genom att pröva mig fram enligt mina erfarenheter med storlekar i pixlar och %. Till sist hittade jag lämpliga storlekar. Samma typ av problem stötte jag på med margin. För att centrera utan att förändra storleken på mina lådor satte jag margin auto istellet för "hårda" pixlar.
#### Vad ska jag göra nästa gång? 
Göra klart min info och båda mina äventyr sidor. 
#### Vad ska jag tänka på tills nästa gång? 
frågor: hur fixar jag info.html hur fixar jag så att footer är stor på ena och liten på andra
### 19-03-22 
### Vad har jag gjort idag? 
fixade snabbt mina innerindex lådor.
finns inget mer att säga
### 19-03-21
#### Vad har jag gjort idag?
Idag har gjort klart min index.html sida. Jag har också gjort klart min layout, som styr utseende för headern. På min index lade jag till en nav då jag sa att jag skulle göra det. Jag valde också att inte lägga till en circel i mitten. Anledningen är att jag inte såg poängen i det. När jag tänkte efter vad min nav skulle ha för funktion så kom jag på att menyn kan ligga där i. Så jag skapade en nav som ligger längs upp ovanpå min header. Sedan gjorde jag den helt transparante och gjorde den faderclassen till min class= "menu". Det jag gjorde för min layout idag var att jag anpassade en bild i ph till lämplig storlek. Idag har jag också gjort klart mina länkar till de andra sidorna. Jag lade de i menyn som omplanerat. Till sist idag försökte jag lägga till en bild i main delen av min meny som planerat. 
#### vilka problem stöte jag på?
De problem jag stötte på idag var: min shadow lade sig över hela min sida, bilden i manu main lade sig över hela och JS ville inte funka för de andra sidorna. Problemet med min shadow som kommer fram när man trycker på menu button var att den lade sig också över min menu. Jag löste detta genom att flytta den ur body och lade den i header samt ändrade z-index till större tal, från 10 till 100. Bilden har jag inte hunit ändra helt ännu för att deb ska se bra ut. I alla fall för att fixa bilden skrev jag i menu  background-position-y: 25vh och background-repeat: no-repeat. För att fixa JS så behövde jag lägga menu i min layout. Detta hade jag glömt och därför funkade det bara för min index sida där jag hade lagt menu.
#### Vad ska jag göra nästa gång? 
Nästa gång ska jag se till att få klart min web och infos body uppbygnad. 
#### Vad ska jag tänka på tills nästa gång? 
Jag måste tänka hur jag lägger mina classer gentemot sina föräldrar för det förekom flera gånger att detta problemet hände.
### 19-03-07
#### Vad har jag gjort idag?
Idag har jag jobbat med olika tags. Framför allt har jag jobbat med divs och sedan olika classer. Jag har gjort klart mitt grid. Jag har också gjort klart så att min div som heter meny funkar. 
#### vilka problem stöte jag på?
Jag stöte på problemet att min footer la sig ovan på min main. Jag möte också problemet att min text inte ville centrera sig. Jag fixade det första problemet genom att (med lite hjälp av david) göra om min grid-templet-rows. Jag hade skrivit att den skulle ta upp en viss plats och sedan skrev jag i sjävla classen att den inte skulle göra det. Det andra problemet var enkelt att fixa, då jag endast la knappen före min rubrik som jag centrerat. Alltså de låg i fel årdning i html documentet. 
#### Vad ska jag göra nästa gång? 
Jag ska göra lite ändringar. Jag ska lägga till en nav och där ha en cirkel i mitten. Sedan ska jag istellet för att ha länkarna i headern ska jag lägga dem i menyn. Sedan tror jag att jag ska lägga till bilderna i index. Om jag hinner med mer så är planen att börja på de andra. 
#### Vad ska jag tänka på tills nästa gång?
Strukturen är key. Ha koll på att namnen på mina classer är väll anpassade efter deras syfte. 
### 19-03-07
#### Vad har jag gjort idag?
Idag har jag börjat med layouten för mina sidor. Jag har också börjat med index.html. Efter problem och glömska från föra gången så började jag med att skapa ett grid för mina sidor. Denna gången var jag också extra noga med att se till så att min map struktur är korrekt och namnen på filer, bilder och classes är anpassade efter deras syfte. 
#### Vilka problem stöte jag på?
Det värsta av alla: glömska. Det gick lite segt i början då jag inte visste vad jag skulle börja eller riktigt skriva. Men efter ett tag kom codminnet (som muskelminnet fast för cod) igång och jag körde på utifrån mina skisser. 
#### Vad ska jag göra nästa gång? 
Nästa gång tänker jag se till att min layout är helt fädrig och att index börjar bli klar.
#### Vad ska jag tänka på tills nästa gång? 
Se till att jag gör rätt. 



### 19-02-28
#### Vad har jag gjort idag?
Gjrot skisser till arbetet. 
#### Vilka problem stöte jag på?
inga eller kanske att jag inte alltid viste hur jag ville att den skulle se ut.
#### Vad ska jag göra nästa gång? 
Börja med projektet. Tänker fokusera på layouten, grid och index.html.
#### Vad ska jag tänka på tills nästa gång? 
Följ planen men se till att om jag ändrar mig målar jag upp detta.