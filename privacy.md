---
layout: default
title: "Integritetspolicy / Privacy policy"
description: "Hur appen Lagomål behandlar personuppgifter. How the Lagomål app handles personal data."
permalink: /privacy/
bilingual: true
---

<section id="svenska" markdown="1">

# Integritetspolicy för Lagomål

<p class="updated">Senast uppdaterad: <time datetime="{{ site.policy_updated }}">{{ site.policy_updated }}</time></p>

## 1. Vem ansvarar för dina uppgifter?

Personuppgiftsansvarig är {{ site.controller_name | escape }}, som utvecklar och driver Lagomål som privatperson. Kontakt i integritetsfrågor: {% include email.html %}. Om du mejlar oss använder vi din e-postadress och ditt meddelande bara för att svara dig.

Lagomål är en app som visar lunchmenyer i närheten, uppskattar näringsvärden per rätt och hjälper dig välja mat utifrån ditt mål. Den här policyn förklarar vilka uppgifter appen behandlar, varför, var de lagras, vem som behandlar dem åt oss och vilka rättigheter du har.

## 2. Kort sammanfattning

- Du skapar ett konto med e-post och lösenord. Kontot behövs för att spara din profil, dina favoriter och din matlogg.
- Om du vill ha ett personligt dagsmål anger du kön, ålder, längd, vikt, aktivitetsnivå och mål. Det räknas som **hälsouppgifter**. Vi sparar kroppsuppgifterna bara med ditt **uttryckliga samtycke**, och du kan hoppa över steget.
- **Appen skickar aldrig din position** till oss. Den används bara på telefonen, för att sortera ställen efter avstånd och visa var du är på kartan. Kartleverantören ser vilket område kartan visar, och det kan vara området där du är (se avsnitt 5).
- Om du använder **matskanningen** skickas fotot till vår AI-leverantör Anthropic (USA) för att uppskatta näringsvärdena. Vi sparar inte fotot.
- Under testet skickar appen en **användningssignal** med ett slumpmässigt installations-id så att vi ser om appen används igen. Vi ber testarna som vi bjuder in om samtycke innan de får appen. Vi sparar högst en signal per dag utan ditt användar-id och raderar alla signaler när testet är slut, senast 2027-01-31.
- Vi säljer inga uppgifter, visar ingen reklam och spårar dig inte mellan appar eller webbplatser.
- Du kan **radera ditt konto** direkt i appen (Profil → Radera konto). Då raderas profil, kroppsuppgifter, favoriter och matlogg.

## 3. Vilka uppgifter vi behandlar, varför och med vilken rättslig grund

### Kontouppgifter

E-postadress, lösenord (Supabase sparar det bara som en hash), ett internt användar-id och tidpunkter för registrering och inloggning.

- **Varifrån:** du, när du registrerar dig.
- **Varför:** för att skapa och driva ditt konto, låta dig logga in och återställa lösenordet.
- **Rättslig grund:** avtal (art. 6.1 b GDPR).
- **Hur länge:** tills du raderar kontot.

### Profil

Ditt mål (gå ner, behålla eller gå upp), din takt, ditt eget dagsmål om du anger ett, om introduktionen är klar och när du gav dina samtycken (och vilken version av samtyckestexten för kroppsuppgifter du godkände).

- **Varifrån:** du.
- **Varför:** för att räkna fram och visa ditt dagsmål, rangordna rätter efter ditt mål och hålla reda på dina samtycken.
- **Rättslig grund:** avtal (art. 6.1 b). Mål och takt i kombination med kroppsuppgifter behandlas som hälsouppgifter, se nästa avsnitt.
- **Hur länge:** tills du raderar kontot eller ändrar uppgiften.

### Kroppsuppgifter

Kön, ålder, längd, vikt och aktivitetsnivå.

- **Varifrån:** du, frivilligt i introduktionen eller senare via Profil (Räkna om).
- **Varför:** för att beräkna ett personligt kalori- och makromål med formeln Mifflin–St Jeor.
- **Rättslig grund:** ditt uttryckliga samtycke (art. 6.1 a och art. 9.2 a, hälsouppgifter).
- **Hur länge:** tills du tar tillbaka samtycket eller raderar kontot.

### Matlogg

Rätter du markerar med **Jag åt det här** eller loggar själv med **Logga måltid** (även efter en skanning): namn, restaurang, datum, tidpunkten då du loggade rätten och uppskattade näringsvärden.

- **Varifrån:** du.
- **Varför:** för att visa vad du har ätit i dag och hur mycket som finns kvar av dagsmålet.
- **Rättslig grund:** avtal (art. 6.1 b): loggen är en funktion som du själv väljer att använda.
- **Hur länge:** tills du raderar kontot. Loggen gallras inte automatiskt. Dagens måltider kan du ta bort i appen med **Ångra**. Äldre poster raderas när du raderar kontot, eller tidigare om du ber oss.

### Favoriter

Restauranger du har sparat.

- **Varifrån:** du.
- **Varför:** för att visa dina sparade ställen.
- **Rättslig grund:** avtal (art. 6.1 b).
- **Hur länge:** tills du tar bort dem eller raderar kontot.

### Foto för matskanning

Fotot du tar i **Skanna**.

- **Varifrån:** du, när du tar en bild.
- **Varför:** för att uppskatta måltidens näringsvärden.
- **Rättslig grund:** ditt uttryckliga samtycke (art. 6.1 a, och art. 9.2 a i den mån bilden avslöjar något om din hälsa). Appen frågar innan det första fotot skickas.
- **Hur länge:** vi sparar inte fotot. Det skickas till Anthropic för en enskild analys (se avsnitt 5), och appen raderar bildfilerna från telefonen när skanningen är klar.

### Antal skanningar

Hur många skanningar du har gjort per dag (ditt användar-id, datum och antal).

- **Varifrån:** vår server, när du skannar.
- **Varför:** för att begränsa hur många skanningar varje konto kan göra per dag.
- **Rättslig grund:** berättigat intresse (art. 6.1 f): att hålla nere kostnaden och förhindra missbruk.
- **Hur länge:** tills du raderar kontot.

### Position

- **Varifrån:** telefonens platstjänst, bara om du tillåter det.
- **Varför:** för att sortera ställen efter avstånd och visa var du är på kartan.
- **Rättslig grund:** behandlas bara på telefonen. Appen skickar inte positionen till oss. Kartleverantören ser vilket område kartan visar, och det kan vara området där du är (se avsnitt 5).
- **Hur länge:** sparas inte.

### Användningssignal (bara under testet)

Ett slumpmässigt installations-id som skapas och sparas på telefonen, datum, tidpunkten då signalen sparades och plattform (iOS eller Android). Testversionen av appen skickar signalen när du öppnar den, även innan du har loggat in, men vi sparar högst en per dag och installation. Vi tar bort signalen ur appen innan den släpps publikt.

- **Varifrån:** appen.
- **Varför:** för att mäta om appen används igen under testet (återkomst).
- **Koppling till dig:** signalen sparas utan ditt användar-id, men den är inte anonym. Id:t följer appen på din telefon, och om du är inloggad skickas anropet med din inloggning, precis som appens övriga anrop.
- **Rättslig grund:** ditt samtycke (art. 6.1 a). Appen behöver inte id:t för att fungera, så enligt lagen (2022:482) om elektronisk kommunikation (9 kap. 28 §) får det bara sparas på och läsas från telefonen med ditt samtycke. Vi ber varje testare som vi bjuder in om samtycket innan vi skickar länken till appen.
- **Hur länge:** när testet är slut stoppar vi insamlingen och raderar alla signaler, så snart resultatet är nedskrivet och senast 2027-01-31. En ny testperiod kräver ett nytt samtycke och ett nytt datum här. Att du raderar kontot raderar inte signalerna, eftersom de inte sparas med kontot.

### Kontakt med oss och testet

Mejl du skickar till oss, inbjudan till testet och ditt svar på frågan om användningssignalen, och den feedback och de kraschrapporter som når oss via TestFlight (se Apple i avsnitt 5).

- **Varifrån:** du, och Apple för uppgifterna från TestFlight.
- **Varför:** för att svara dig, rätta fel som testet visar och kunna visa vem som har samtyckt till användningssignalen (art. 7.1).
- **Rättslig grund:** berättigat intresse (art. 6.1 f).
- **Hur länge:** mejl tills ärendet är klart. Vår kopia av inbjudan och ditt svar raderar vi när signalerna är raderade, senast 2027-01-31. När testet är slut raderar vi testarnas feedback i App Store Connect och tar bort testarna ur TestFlight, senast 2027-01-31. Kraschrapporter som Apple tar fram sparar Apple enligt sina egna villkor.

### Tekniska uppgifter

IP-adress, tidpunkt och typ av anrop när appen kontaktar våra servrar. Inloggningstjänsten loggar också händelser på kontot, som registrering, inloggning, utloggning och radering, med ditt användar-id och din e-postadress. För din inloggning sparar den dessutom IP-adressen och user agent (en teknisk uppgift om appen och telefonens system).

- **Varifrån:** din telefon, automatiskt.
- **Varför:** för att leverera tjänsten, för säkerhet och för felsökning.
- **Rättslig grund:** berättigat intresse (art. 6.1 f).
- **Hur länge:** loggarna finns hos Supabase. På Free-planen, som vi använder, sparas API- och databasloggarna i 1 dag och inloggningstjänstens händelselogg i 24 timmar. IP-adressen och user agent för din inloggning sparas tills du loggar ut eller raderar kontot. Hur länge Supabases egna systemloggar sparas bestämmer Supabase. Vi kopierar inte loggarna till något eget system.

Vi använder **inte** dina uppgifter för reklam, profilering för marknadsföring eller automatiserade beslut med rättslig verkan. Dagsmålet och rangordningen av rätter är automatiska beräkningar som bara visas för dig, och du kan alltid ändra dem.

### Om dina samtycken

Kroppsuppgifterna sparas bara om du har kryssat i samtyckesrutan i introduktionen. Du kan använda appen utan dem, och då får du ett standardmål för ditt mål. Du kan när som helst ta tillbaka samtycket under Profil → **Ta bort mina kroppsuppgifter**. Då raderas kroppsuppgifterna, din takt och ditt eget dagsmål om du har angett ett. Att du tar tillbaka samtycket påverkar inte lagligheten i behandlingen innan dess.

Samtycket till matskanningen tar du tillbaka under Profil → **Återkalla samtycke för AI-skanning**. Därefter skickas inga fler foton.

Samtycket till användningssignalen ger du när du svarar ja på frågan om den i inbjudan till testet. Appen har ingen knapp för att stänga av signalen, så du tar tillbaka samtycket genom att avinstallera appen. Därefter skickas inga fler signaler.

Signalerna som redan har sparats är inte kopplade till ditt konto, så vi ser inte direkt vilka som är dina. Vill du att de raderas innan testet är slut, skriv till oss och berätta vilken dag och ungefär vilken tid du först öppnade appen. Hittar vi dem raderar vi dem direkt. Har du fått appen utan vår inbjudan, till exempel via en vidarebefordrad länk, har vi inte frågat dig om samtycke. Avinstallera då appen, och skriv till oss på samma sätt om du vill att dina signaler raderas.

## 4. Uppgifter vi inte samlar in

- Din position. Appen använder den bara på telefonen.
- Kontakter, kalender, hälsodata från Apple Hälsa eller annat från telefonen.
- Reklam-id (IDFA) eller spårning mellan appar. Appen innehåller inga analys- eller reklam-SDK:er.

## 5. Vem behandlar uppgifterna åt oss (personuppgiftsbiträden och mottagare)

### Supabase

- **Roll:** personuppgiftsbiträde: databas, inloggning, e-post från inloggningstjänsten (till exempel för lösenordsåterställning) och serverfunktioner.
- **Avtalspart:** Supabase Pte. Ltd. i Singapore. Supabase, Inc. i USA sköter teknisk support och drift.
- **Vad de får:** alla kontouppgifter, profil, kroppsuppgifter, matlogg, favoriter, antal skanningar, användningssignalen och IP-adresser i loggar. Foton passerar serverfunktionen men sparas inte.
- **Var:** databasen och inloggningen ligger i EU, i regionen eu-west-1 (Irland). Serverfunktionerna, till exempel den som tar emot fotot när du skannar, körs i den Supabase-region som ligger närmast dig, så de kan köras utanför Irland. Viss annan data kan behandlas utanför regionen (se Överföring utanför EU/EES).

### Anthropic

- **Roll:** personuppgiftsbiträde: AI-analys av foton från matskanningen.
- **Avtalspart:** Anthropics kommersiella villkor gäller för API:et. Enligt dem är avtalsparten Anthropic Ireland, Limited för kunder i EES.
- **Vad de får:** det nedskalade fotot (cirka 1024 pixlar brett) och en instruktion. Inte din e-post eller ditt namn.
- **Var:** Anthropic, PBC är ett amerikanskt företag, och fotot kan behandlas i USA.
- **Träning:** enligt villkoren får Anthropic inte använda det vi skickar, eller svaren, för att träna sina AI-modeller.

### Apple

- **Roll:** självständigt personuppgiftsansvarig.
- **Vad de får:** kartbilder när du öppnar kartan på iPhone (Apple Maps), vilket ger Apple din IP-adress och vilket kartområde som visas, samt App Store- och TestFlight-uppgifter enligt Apples egen policy.
- **TestFlight:** under testet delas appen via TestFlight. Om du skickar feedback där, till exempel en skärmdump med en kommentar, eller om appen kraschar, får vi feedbacken och kraschrapporten i App Store Connect tillsammans med uppgifter om appen och enheten. Har du gått med via en offentlig länk visas du som anonym, om du inte själv anger din e-postadress när du skickar feedback. Om vi i stället bjuder in dig via e-post finns det namn och den e-postadress som vi angav i inbjudan i App Store Connect, och e-postadressen visas med din feedback.

### Google

- **Roll:** självständigt personuppgiftsansvarig.
- **Vad de får:** kartbilder om kartan visas med Google Maps (Android och webben), vilket ger Google din IP-adress och vilket kartområde som visas. Används inte på iPhone.

### Bildvärdar

- **Vilka:** Pexels (images.pexels.com) och, för Domino's rätter, Domino's egna produktbilder hos Sanity (cdn.sanity.io).
- **Roll:** självständigt personuppgiftsansvariga.
- **Vad de får:** din IP-adress, när appen hämtar en bild på en rätt. En rätt utan sparad bild visar en platshållare och hämtar ingenting.

### OpenStreetMap och unpkg (bara webbversionen)

- **Roll:** självständigt personuppgiftsansvariga.
- **Vad de får:** när webbkartan visas utan Google Maps hämtas kartbiblioteket från unpkg och kartbilderna från OpenStreetMap. Båda får din IP-adress, och OpenStreetMap ser vilket kartområde som visas.

Anthropic används också på våra servrar för att tolka restaurangmenyer och uppskatta näringsvärden per rätt. Det sker utifrån **offentliga menyer**, och där ingår **inga uppgifter om dig**.

Vi lämnar ut uppgifter till myndigheter bara om lagen kräver det.

### Överföring utanför EU/EES

- **Supabase:** databasen ligger i Irland, men Supabase kan behandla viss data utanför regionen, till exempel användningsdata som loggar, telemetri och metadata, och uppgifter vid support och säkerhetsincidenter. Överföringar till Singapore och USA bygger på EU-kommissionens standardavtalsklausuler (genomförandebeslut (EU) 2021/914), som ingår i Supabases personuppgiftsbiträdesavtal. Avtalet är en del av Supabases användarvillkor.
- **Anthropic:** fotot kan behandlas i USA. Anthropics personuppgiftsbiträdesavtal är en del av Anthropics kommersiella villkor och innehåller samma standardavtalsklausuler, som gäller i den mån dataskyddslagstiftningen kräver det.

Avtalen finns hos [Supabase](https://supabase.com/legal/customer-resources/data-processing-addendum) och [Anthropic](https://www.anthropic.com/legal/data-processing-addendum), och du kan också be oss om en kopia.

## 6. Hur länge vi sparar uppgifterna

- **Konto, profil, kroppsuppgifter, favoriter, matlogg och antal skanningar:** tills du raderar kontot. När du raderar kontot tas alla dessa uppgifter bort direkt i databasen. Den Supabase-plan vi använder (Free) har inga automatiska säkerhetskopior av databasen.
- **Foton för matskanning:** sparas inte av oss. Enligt Anthropic raderas indata och utdata i Anthropics API automatiskt inom 30 dagar. Om en förfrågan flaggas för brott mot Anthropics användarpolicy kan den sparas i upp till 2 år och säkerhetsklassningen av den i upp till 7 år, och Anthropic kan spara uppgifter längre när lagen kräver det.
- **Användningssignal:** när testet är slut stoppar vi insamlingen och raderar alla signaler, så snart resultatet är nedskrivet och senast 2027-01-31. Att du raderar kontot påverkar inte signalerna.
- **Kontakt med oss och testet:** mejl tills ärendet är klart. Vår kopia av inbjudan och ditt svar om användningssignalen tills signalerna är raderade, senast 2027-01-31. Testarnas feedback i App Store Connect raderar vi, och testarna tar vi bort ur TestFlight, när testet är slut och senast 2027-01-31. Kraschrapporter som Apple tar fram sparar Apple enligt sina egna villkor.
- **Tekniska loggar:** finns hos Supabase. På Free-planen sparas API- och databasloggarna i 1 dag och inloggningstjänstens händelselogg i 24 timmar. IP-adressen och user agent för din inloggning sparas tills du loggar ut eller raderar kontot. Hur länge Supabases egna systemloggar sparas bestämmer Supabase.
- **Lokala uppgifter på telefonen:**
  - inloggningssessionen: tills du loggar ut (när du raderar kontot loggas du också ut);
  - en kopia av din profil, så att appen kommer ihåg dina inställningar när den inte når vår server: ditt användar-id, mål, takt, ditt eget dagsmål om du har angett ett, om introduktionen är klar och när du gav dina samtycken, samt dina kroppsuppgifter om du har samtyckt till att vi sparar dem. Kopian raderas när du loggar ut (och därmed när du raderar kontot), och om du tar tillbaka samtycket för kroppsuppgifter rensas de ur kopian också;
  - en anteckning om att du har godkänt skanning av måltider (ditt användar-id och tidpunkten). Den tas bort när du loggar ut, raderar kontot eller tar tillbaka samtycket;
  - installations-id:t för användningssignalen (bara i testversionen). Det är inte kopplat till ditt konto, så det tas inte bort när du loggar ut eller raderar kontot. Det finns kvar tills du avinstallerar appen.

När du avinstallerar appen försvinner allt detta.

## 7. Dina rättigheter

Du har rätt att:

- **få tillgång** till dina uppgifter (art. 15) och få en kopia,
- **rätta** felaktiga uppgifter (art. 16). Mål och kroppsuppgifter kan du ändra själv under Profil,
- **radera** dina uppgifter (art. 17). Profil → **Radera konto** raderar kontot och alla kopplade uppgifter direkt, och tekniska loggar raderas enligt avsnitt 6,
- **begränsa** behandlingen (art. 18),
- **få ut dina uppgifter** i ett maskinläsbart format (dataportabilitet, art. 20). Appen har ingen exportfunktion än, så skriv till oss så skickar vi dem som en JSON-fil,
- **invända** mot behandling som bygger på berättigat intresse (art. 21),
- **ta tillbaka ett samtycke** när som helst, utan att det påverkar behandlingen innan dess.

Kontakta oss på {% include email.html %}. Vi svarar inom en månad.

Du har också rätt att klaga hos **Integritetsskyddsmyndigheten (IMY)**, [www.imy.se](https://www.imy.se), eller hos dataskyddsmyndigheten i det EU-land där du bor.

## 8. Säkerhet

All trafik är krypterad (HTTPS). Databasen använder radnivåsäkerhet så att varje användare bara kommer åt sina egna rader. AI-nyckeln finns bara på servern och aldrig i appen. Ingen metod är helt säker, men vi arbetar för att skydda dina uppgifter och meddelar dig och IMY vid en personuppgiftsincident när lagen kräver det.

## 9. Åldersgräns

Lagomål är inte avsett för personer under 16 år. Om du tror att någon under 16 har skapat ett konto, kontakta oss på {% include email.html %} så raderar vi kontot.

## 10. Uppskattningar är inte medicinska råd

Näringsvärden och dagsmål är uppskattningar och inte medicinsk rådgivning. Se våra [användarvillkor]({{ '/terms/' | relative_url }}).

## 11. Ändringar

Vi uppdaterar policyn när appen eller lagen ändras, och datumet överst visar när den senast ändrades. Vid väsentliga ändringar meddelar vi dig också via e-post innan de börjar gälla.

</section>

<section id="english" lang="en" markdown="1">

# Lagomål privacy policy

<p class="updated">Last updated: <time datetime="{{ site.policy_updated }}">{{ site.policy_updated }}</time></p>

The app’s screens are in Swedish, so this page names the Swedish labels, with the English meaning in brackets.

## 1. Who is responsible for your data?

The data controller is {{ site.controller_name | escape }}, who develops and runs Lagomål as a private individual. Privacy contact: {% include email.html %}. If you email us, we use your email address and your message only to reply to you.

Lagomål shows lunch menus near you, estimates the nutrition of each dish, and helps you choose food that fits your goal. This policy covers what data the app processes, why, where it is stored, who processes it for us, and your rights.

## 2. Summary

- You create an account with an email address and a password. The account stores your profile, favourites and meal log.
- For a personalised daily target you can enter sex, age, height, weight, activity level and goal. This counts as **health data**. We store your body details only with your **explicit consent**, and you can skip the step.
- **The app never sends your location** to us. It is used on the phone only, to sort places by distance and show where you are on the map. The map provider sees which area the map shows, and that can be the area where you are (see section 5).
- If you use **meal scan**, the photo is sent to our AI provider Anthropic (USA) to estimate its nutrition. We do not store the photo.
- During the test, the app sends a **usage signal** with a random install id so we can see whether people come back to the app. We ask the testers we invite for consent before they get the app. We store at most one signal a day without your user id, and delete all signals when the test ends, by 2027-01-31 at the latest.
- We do not sell data, show ads, or track you across apps or websites.
- You can **delete your account** in the app (Profil → Radera konto, “Delete account”). This deletes your profile, body details, favourites and meal log.

## 3. What we process, why, and on what legal basis

### Account data

Email address, password (Supabase stores it only as a hash), an internal user id, and sign-up and sign-in times.

- **Source:** you, at sign-up.
- **Purpose:** to create and run your account, let you sign in and reset your password.
- **Legal basis:** contract (GDPR Art. 6(1)(b)).
- **Retention:** until you delete the account.

### Profile

Your goal (lose, maintain or gain), your pace, your own daily target if you set one, whether onboarding is done, and when you gave your consents (and which version of the body-details consent text you agreed to).

- **Source:** you.
- **Purpose:** to calculate and show your daily target, rank dishes for your goal and keep track of your consents.
- **Legal basis:** contract (Art. 6(1)(b)). Goal and pace combined with body details are treated as health data, see the next section.
- **Retention:** until you delete the account or change the data.

### Body details

Sex, age, height, weight and activity level.

- **Source:** you, optionally in onboarding or later through Profil (Räkna om, “Recompute”).
- **Purpose:** to calculate a personal calorie and macro target with the Mifflin–St Jeor formula.
- **Legal basis:** your explicit consent (Art. 6(1)(a) and Art. 9(2)(a), health data).
- **Retention:** until you withdraw consent or delete the account.

### Meal log

Dishes you mark with **Jag åt det här** (“I ate this”) or log yourself with **Logga måltid** (“Log a meal”), also after a scan: name, restaurant, date, the time you logged it, and estimated nutrition.

- **Source:** you.
- **Purpose:** to show what you have eaten today and what remains of your daily target.
- **Legal basis:** contract (Art. 6(1)(b)): the log is a feature you choose to use.
- **Retention:** until you delete the account. The log is not cleaned up automatically. You can remove today’s meals in the app with **Ångra** (“Undo”). Older entries are deleted when you delete the account, or earlier if you ask us.

### Favourites

Restaurants you saved.

- **Source:** you.
- **Purpose:** to show your saved places.
- **Legal basis:** contract (Art. 6(1)(b)).
- **Retention:** until you remove them or delete the account.

### Meal-scan photo

The photo you take in **Skanna** (“Scan”).

- **Source:** you, when you take the photo.
- **Purpose:** to estimate the meal’s nutrition.
- **Legal basis:** your explicit consent (Art. 6(1)(a), and Art. 9(2)(a) where the image reveals something about your health). The app asks before the first photo is sent.
- **Retention:** we do not store the photo. It is sent to Anthropic for a single analysis (see section 5), and the app deletes the image files from your phone when the scan is done.

### Scan count

How many scans you have made per day (your user id, the date and the count).

- **Source:** our server, when you scan.
- **Purpose:** to limit how many scans each account can make per day.
- **Legal basis:** legitimate interest (Art. 6(1)(f)): keeping costs down and preventing abuse.
- **Retention:** until you delete the account.

### Location

- **Source:** your phone’s location service, only if you allow it.
- **Purpose:** to sort places by distance and show where you are on the map.
- **Legal basis:** processed on the phone only. The app does not send your location to us. The map provider sees which area the map shows, and that can be the area where you are (see section 5).
- **Retention:** not stored.

### Usage signal (test only)

A random install id created and stored on the phone, the date, the time the signal was stored, and the platform (iOS or Android). The test version of the app sends the signal when you open it, even before you sign in, but we store at most one per day per install. We will remove the signal from the app before it is released publicly.

- **Source:** the app.
- **Purpose:** to measure whether people come back to the app during the test.
- **Link to you:** the signal is stored without your user id, but it is not anonymous. The id stays with the app on your phone, and if you are signed in, the request carries your sign-in, like every other request from the app.
- **Legal basis:** your consent (Art. 6(1)(a)). The app doesn’t need the id to work, so under the Swedish Electronic Communications Act (2022:482), chapter 9, section 28, it may be stored on and read from your phone only with your consent. We ask every tester we invite for this consent before we send them the link to the app.
- **Retention:** when the test ends we stop collecting the signal and delete all of it, as soon as the result is written down and by 2027-01-31 at the latest. A new test period would need new consent and a new date here. Deleting your account does not delete the signals, because they are not stored with the account.

### Contact with us and the test

Emails you send us, the invitation to the test and your answer to the question about the usage signal, and the feedback and crash reports that reach us through TestFlight (see Apple in section 5).

- **Source:** you, and Apple for the data from TestFlight.
- **Purpose:** to reply to you, fix problems the test shows, and be able to show who consented to the usage signal (Art. 7(1)).
- **Legal basis:** legitimate interest (Art. 6(1)(f)).
- **Retention:** emails until the matter is resolved. We delete our copy of the invitation and your answer once the signals are deleted, by 2027-01-31 at the latest. When the test ends we delete the testers' feedback in App Store Connect and remove the testers from TestFlight, by 2027-01-31 at the latest. Crash reports produced by Apple are kept by Apple under its own terms.

### Technical data

IP address, time and type of request when the app contacts our servers. The sign-in service also logs events on your account, such as sign-up, sign-in, sign-out and deletion, with your user id and email address. For your sign-in it also stores the IP address and user agent (technical details of the app and the phone’s system).

- **Source:** your phone, automatically.
- **Purpose:** to deliver the service, for security and for troubleshooting.
- **Legal basis:** legitimate interest (Art. 6(1)(f)).
- **Retention:** the logs are kept by Supabase. On the Free plan we use, the API and database logs are kept for 1 day and the sign-in service’s event log for 24 hours. The IP address and user agent of your sign-in are kept until you sign out or delete the account. Supabase decides how long it keeps its own system logs. We do not copy the logs into any system of our own.

We do **not** use your data for advertising, marketing profiling, or automated decisions with legal effect. The daily target and dish ranking are automatic calculations shown only to you, and you can always change them.

### About your consents

Your body details are stored only if you have ticked the consent box in onboarding. You can use the app without them, and then you get a default target for your goal. You can withdraw consent at any time under Profil → **Ta bort mina kroppsuppgifter** (“Delete my body details”). This deletes your body details, your pace and your own daily target if you set one. Withdrawing does not affect processing that happened before.

You withdraw the meal-scan consent under Profil → **Återkalla samtycke för AI-skanning** (“Withdraw AI scan consent”). After that, no more photos are sent.

You give consent to the usage signal when you answer yes to the question about it in the invitation to the test. The app has no switch to turn the signal off, so you withdraw consent by uninstalling the app. After that, no more signals are sent.

The signals already stored are not linked to your account, so we can’t directly tell which ones are yours. If you want them deleted before the test ends, write to us and tell us the day and roughly the time you first opened the app. If we find them, we delete them right away. If you got the app without our invitation, for example through a forwarded link, we have not asked for your consent. Please uninstall the app, and write to us in the same way if you want your signals deleted.

## 4. Data we do not collect

- Your location. The app uses it on the phone only.
- Contacts, calendar, Apple Health data, or other on-device data.
- Advertising identifiers (IDFA) or cross-app tracking. The app contains no analytics or advertising SDKs.

## 5. Who processes data for us (processors and recipients)

### Supabase

- **Role:** processor: database, sign-in, email from the sign-in service (for example password reset) and server functions.
- **Contracting party:** Supabase Pte. Ltd. in Singapore. Supabase, Inc. in the USA provides technical support and operations.
- **What they receive:** all account data, profile, body details, meal log, favourites, scan counts, the usage signal and IP addresses in logs. Photos pass through the server function but are not stored.
- **Where:** the database and the sign-in service are in the EU, in the eu-west-1 region (Ireland). The server functions, such as the one that receives the photo when you scan, run in the Supabase region closest to you, so they can run outside Ireland. Some other data can be processed outside the region (see Transfers outside the EU/EEA).

### Anthropic

- **Role:** processor: AI analysis of meal-scan photos.
- **Contracting party:** Anthropic’s commercial terms cover the API. Under them, the contracting party for customers in the EEA is Anthropic Ireland, Limited.
- **What they receive:** the downscaled photo (about 1024 pixels wide) and an instruction. Not your email or name.
- **Where:** Anthropic, PBC is a US company, and the photo may be processed in the USA.
- **Training:** under those terms, Anthropic may not use what we send, or the answers, to train its models.

### Apple

- **Role:** independent controller.
- **What they receive:** map tiles when you open the map on iPhone (Apple Maps), which gives Apple your IP address and the map area shown, plus App Store and TestFlight data under Apple’s own policy.
- **TestFlight:** during the test the app is shared through TestFlight. If you send feedback there, such as a screenshot with a comment, or if the app crashes, we receive the feedback and the crash report in App Store Connect, along with information about the app and the device. If you joined through a public link you appear as anonymous, unless you enter your email address when you send feedback. If we invite you by email instead, App Store Connect holds the name and email address we entered in the invitation, and the email address is shown with your feedback.

### Google

- **Role:** independent controller.
- **What they receive:** map tiles if the map is shown with Google Maps (Android and the web), which gives Google your IP address and the map area shown. Not used on iPhone.

### Image hosts

- **Who:** Pexels (images.pexels.com) and, for Domino’s dishes, Domino’s own product photos on Sanity’s CDN (cdn.sanity.io).
- **Role:** independent controllers.
- **What they receive:** your IP address, when the app loads a dish photo. A dish without a stored photo shows a placeholder and loads nothing.

### OpenStreetMap and unpkg (web version only)

- **Role:** independent controllers.
- **What they receive:** when the web map runs without Google Maps, the map library loads from unpkg and the map tiles from OpenStreetMap. Both get your IP address, and OpenStreetMap sees the map area shown.

We also use Anthropic on our servers to read restaurant menus and estimate per-dish nutrition from **public menus**. **No data about you** is involved.

We disclose data to authorities only when the law requires it.

### Transfers outside the EU/EEA

- **Supabase:** the database is in Ireland, but Supabase can process some data outside the region, for example usage data such as logs, telemetry and metadata, and data handled in support cases and security incidents. Transfers to Singapore and the USA rely on the Standard Contractual Clauses approved by the European Commission (Implementing Decision (EU) 2021/914), which are part of Supabase’s data processing addendum. The addendum is part of Supabase’s terms of service.
- **Anthropic:** the photo may be processed in the USA. Anthropic’s data processing addendum is part of Anthropic’s commercial terms and includes the same Standard Contractual Clauses, which apply to the extent data protection law requires them.

You can read the addenda on [Supabase’s site](https://supabase.com/legal/customer-resources/data-processing-addendum) and [Anthropic’s site](https://www.anthropic.com/legal/data-processing-addendum), or ask us for a copy.

## 6. How long we keep data

- **Account, profile, body details, favourites, meal log and scan counts:** until you delete the account. Deleting the account removes all of these from the database immediately. The Supabase plan we use (Free) has no automatic database backups.
- **Meal-scan photos:** not stored by us. According to Anthropic, inputs and outputs of its API are deleted automatically within 30 days. If a request is flagged as violating Anthropic’s usage policy, it can be kept for up to 2 years and its safety classification for up to 7 years, and Anthropic may keep data longer where the law requires it.
- **Usage signal:** when the test ends we stop collecting it and delete all of it, as soon as the result is written down and by 2027-01-31 at the latest. Deleting your account does not affect it.
- **Contact with us and the test:** emails until the matter is resolved. Our copy of the invitation and your answer about the usage signal until the signals are deleted, by 2027-01-31 at the latest. We delete the testers' feedback in App Store Connect, and remove the testers from TestFlight, when the test ends and by 2027-01-31 at the latest. Crash reports produced by Apple are kept by Apple under its own terms.
- **Technical logs:** kept by Supabase. On the Free plan, the API and database logs are kept for 1 day and the sign-in service’s event log for 24 hours. The IP address and user agent of your sign-in are kept until you sign out or delete the account. Supabase decides how long it keeps its own system logs.
- **Local data on your phone:**
  - the sign-in session: until you sign out (deleting the account also signs you out);
  - a copy of your profile, so the app remembers your settings when it can’t reach our server: your user id, goal, pace, your own daily target if you set one, onboarding status and the dates of your consents, plus your body details if you have consented to us storing them. The copy is deleted when you sign out (and so when you delete the account), and withdrawing the body-details consent clears them from the copy too;
  - a note that you agreed to meal scanning (your user id and the time). It is removed when you sign out, delete your account or withdraw the consent;
  - the install id for the usage signal (test version only). It is not linked to your account, so signing out or deleting the account does not remove it. It stays until you uninstall the app.

Uninstalling the app removes all of this.

## 7. Your rights

You have the right to:

- **access** your data (Art. 15) and get a copy,
- **rectify** inaccurate data (Art. 16). You can edit your goal and body details yourself in Profil,
- **have your data erased** (Art. 17). Profil → **Radera konto** (“Delete account”) deletes the account and all linked data immediately, and technical logs are deleted as set out in section 6,
- **restrict** processing (Art. 18),
- **receive your data** in a machine-readable format (data portability, Art. 20). The app has no export yet, so write to us and we will send it as a JSON file,
- **object** to processing based on legitimate interest (Art. 21),
- **withdraw consent** at any time, without affecting earlier processing.

Contact us at {% include email.html %}. We reply within one month.

You may also lodge a complaint with the Swedish Authority for Privacy Protection (**IMY**, [www.imy.se](https://www.imy.se)) or the data protection authority in the EU country where you live.

## 8. Security

All traffic is encrypted (HTTPS). The database uses row-level security, so each user can only reach their own rows. The AI key exists only on the server, never in the app. No method is perfectly secure, but we work to protect your data and will notify you and IMY of a personal data breach where the law requires it.

## 9. Minimum age

Lagomål is not meant for anyone under 16. If you believe someone under 16 has created an account, contact us at {% include email.html %} and we will delete it.

## 10. Estimates are not medical advice

Nutrition values and daily targets are estimates, not medical advice. See our [terms of use]({{ '/terms/' | relative_url }}).

## 11. Changes

We update this policy when the app or the law changes, and the date at the top shows when it last changed. For material changes we will also tell you by email before they take effect.

</section>
