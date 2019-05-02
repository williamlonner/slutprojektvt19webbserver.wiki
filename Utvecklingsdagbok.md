2019-03-21

## Vad har jag gjort idag?
Idag har jag kommit fram till att jag ska göra en webshop som kommunicerar med en bokföringssida för företagare. Jag har skissat på hur databasen ska se ut och alla tabeller i den samt att jag har börjat utveckla hemsidan. 

## Vad var svårt?
Det var svårt att tänka ut ett bra system för hur databasen ska fungera.

## Vad ska jag göra nästa gång?
Jag ska fortsätta att skissa och utveckla hemsidan.

2019-03-28

## Vad har jag gjort idag?
Idag har jag arbetat vidare med css för min hemsida och jag har skapat funktionen för att registrera nya kunder på hemsidan.

## Vad var svårt?
Det som var svårt och som jag inte ännu har löst på ett bra sätt är att effektivt skapa nya id:n till varje kund när id:t inte är ett nummer som auto-inkrementeras.

## Vad ska jag göra nästa gång?
Jag ska göra färdigt registreringsfunktionen och göra det möjligt att logga in med rätt uppgifter.

2019-04-04

## Vad har jag gjort idag?
Under majoriteten av lektionen idag så har jag målat ett ER-diagram till mitt projekt och jag har i samband med detta målat ett sekvens-diagram. Jag har även färdigställt min projektplan så att David och Emil nu kan läsa vad det faktiskt är jag har tänkt göra. Efter det har jag hjälp många kompisar med olika problem som de har haft med sin kod och jag har även färdigställt min signup funktion samt inloggnings funktion för både privata kunder och företag. Allt fungerar nu enkelt och är ordentligt strukturerat i min ruby kod. 

## Vad var svårt?
Det som var extra svårt idag var att göra ett ordentligt ER-diagram och ett ordentligt sekvensdiagram. Jag hade glömt av hur man gör ett sådant och fick sitta mycket med det denna lektionen. Jag hade även ett litet problem i min kod där jag skulle jämföra ifall params['password'] var lika med lösenordet i databasen. Om det var sant så skulle man loggas in på hemsidan men jag hade glömt att byta plats på jämförandet.

## Vad ska jag göra nästa gång?
Nästa gång ska jag se till att lägga till en produktlista på hemsidan så att kunder kan köpa något och att den som äger hemsidan kan se tillagda ordrar på en annan sida. 

2019-04-11

## Vad har jag gjort idag?
Idag har jag utvecklat en produktsida som visar alla produkter från databasen. När man väljer att klicka på en produkt så visas det nu information om produkten och du kan se en bild av produkten och du kan välja att lägga till ett valfritt antal till din kundvagn. Jag har även börjat på en kundvagnsfunktion så att alla produkter som en särskild kund har valt läggs till i kundvagnen.

## Vad var svårt?
Det som var svårt var att se till så att all kod som visar produkterna var generell. Då behövde jag använda mig av session[:id] för produkten och kunden så att när en kund loggade in så visades allt innehåll med alla produktid:n. Sedan när jag klickade på en produkt så var det svårt att få till så att endast en produkts information visades. Detta var något jag arbetade mycket med.

## Vad ska jag göra nästa gång?
Nästa gång ska jag fortsätta att göra en fungerande kundvagn som kunder jag lägga till och ta bort produkter ifrån samt att de skall kunna checka ut med varorna. Jag ska även börja på en sida för admin där ägaren kan lägga till en produkt för kunder m.m.

2019-04-25

## Vad har jag gjort idag?
Idag har jag bestämt mig för att utveckla ett annat slutprojekt. Jag har därmed gjort min sista push för det gamla projektet och jag har fortsatt med mitt nya som jag tidigare utvecklat en del på under min fritid. Jag har därmed ändrat min projektplan och sett till så att den senaste versionen av min kod ligger uppe på github. Under lektionen har jag även sett till att städa upp alla mina namn i databasen och i koden för hemsidan så att de stämmer och är korrekt. Jag har även utvecklat ett eget kommentarsfält för varje event så att man kan se namnet på den som lagt kommentaren och så att man kan se kommentaren för varje specifikt inlägg. 

## Vad var svårt?
Det som var svårt var att städa upp min kod så att allt såg snyggt och bra ut. Jag satt även ett tag med att få kommentarsfältet att fungera men har tillslut lyckats visa namnet på de som skrivit kommentaren och med att visa själva kommentaren.

## Vad ska jag göra nästa gång?
Nästa gång ska jag försöka se till så att min join-knapp fungerar korrekt så att en användare endast kan gå med en gång. Jag ska även se till så att knappen ändrar utseende om du redan har gått med i eventet samt att du ska kunna gå ur eventet. Då ska jag även se till så att ägaren av eventet kan se vilka som har gått med i ditt event m.m. 

2019-05-02

## Vad har jag gjort idag?
Idag har jag försökt att färdigställa mitt projekt så att man kan gå med endast en gång i ett event och så att man efter att man har gått med kan gå ur eventet om man skulle vilja. Jag har även frågat vad som saknades i mitt projekt för att kunna arbeta med att färdigställa projektet då det idag var sista lektionen vi fick på oss att arbeta med projektet. 

## Vad var svårt?
Det som var svårt och som jag fortfarande inte har lyckats med är att visa rätt knapp då man har registrerat att en "user" har gått med i eventet en gång. Om en person har gått med så ska ju knappen under ett event ändras från join till un join och det har just nu inte fungerat som det ska. 

## Vad ska jag göra nästa gång?
Nästa gång blir det inget för vi är klara med projektet men antagligen så kommer jag att behöva komplettera projektet då jag inte har lagt så mycket fokus på undantagshantering.