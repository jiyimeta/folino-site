---
layout: policy
locale: nl
kind: privacy
permalink: /privacy-policy/nl/
---
# Privacybeleid van folino

Laatst bijgewerkt: 30 december 2026

Dit Privacybeleid beschrijft hoe folino, de bladmuziekapp die door Harmolo (hierna "wij" of "ons") wordt aangeboden, informatie verwerkt op iPhone, iPad, Mac, Android en Windows. Op de andere apps van Harmolo is het [Privacybeleid van Harmolo](https://harmolo.com/privacy-policy/nl/) van toepassing.

folino werkt zonder account. Voor het lezen, afspelen, bewerken en annoteren van partituren hoef je niet in te loggen, en je partituren blijven op je apparaat tenzij je inlogt of de AI-agent gebruikt. Wat hieronder onder "Account, synchronisatie en gedeelde groepen" wordt beschreven, gebeurt alleen als je ervoor kiest in te loggen.

## Informatie die wij verzamelen en het doel ervan

1. **Crash- en diagnostische gegevens**
   folino verzamelt crash- en diagnostische informatie — zoals crash-stacktraces, een kort logboek van de stappen voorafgaand aan een probleem en standaard apparaatgegevens (apparaatmodel, versie van het besturingssysteem, app-versie) — via een crashrapportagedienst (Firebase Crashlytics) om de stabiliteit te verbeteren en fouten op te lossen. De software van de dienst kan ook technische diagnostische signalen over haar eigen werking verzenden. Je kunt crashrapportage uitschakelen in "Settings → Privacy" (Instellingen → Privacy). Deze gegevens worden niet gekoppeld aan je identiteit.

   Op Windows verzendt folino deze crash- en diagnostische informatie in plaats daarvan naar een crashrapportagedienst (Sentry). Gebruikersnamen in bestandspaden worden op je apparaat verwijderd uit de berichten en logboeken die erin zitten, en de dienst is zo ingesteld dat resterende gebruikersnamen worden gemaskeerd voordat het rapport wordt opgeslagen. Je kunt crashrapportage uitschakelen in "Settings → Privacy" (Instellingen → Privacy).

   Als je in het besturingssysteem van je apparaat hebt toegestaan dat crashrapporten met app-ontwikkelaars worden gedeeld, kunnen Apple of Microsoft ons die rapporten ook verstrekken.

2. **Gebruiksgegevens**
   folino verzamelt gebruiksgegevens, zoals schermweergaven, de gebruikte functies en aantallen items, via een analysedienst (Google Analytics for Firebase) om de functionaliteit te verbeteren. De analysedienst registreert ook standaard contextgegevens — app- en besturingssysteemversie, apparaatmodel, taal, begin en duur van de sessie — samen met een ID voor de app-installatie, en leidt uit het netwerkadres een geschatte locatie (op stadsniveau) af. Er worden geen namen, e-mailadressen, account-ID's of inhoud (zoals titels of bestanden) naar de analysedienst verzonden, en deze gegevens worden niet gekoppeld aan je identiteit. Je kunt gebruiksanalyse uitschakelen in "Settings → Privacy" (Instellingen → Privacy).

   Op Windows stuurt folino deze gebruiksgegevens rechtstreeks naar Google Analytics. Het registreert dezelfde standaard contextgegevens, behalve het apparaatmodel, en in plaats van een geschatte locatie op basis van je netwerkadres stuurt het alleen het land uit je regio-instelling van Windows. Er wordt dezelfde soort willekeurige ID voor de app-installatie gebruikt, en je kunt gebruiksanalyse uitschakelen in "Settings → Privacy" (Instellingen → Privacy).
   {: #windows-analytics}

3. **Microfoon** (Mac, Windows)
   Op de Mac en op Windows gebruikt de toonhoogtebalk de microfoon om de toonhoogte van je stem of instrument in realtime weer te geven. Deze audio wordt uitsluitend op je apparaat verwerkt. Deze wordt nooit opgenomen, opgeslagen of naar ons of derden verzonden.

4. **Account, synchronisatie en gedeelde groepen** (alleen als je inlogt)
   Inloggen is optioneel en maakt het mogelijk je bibliotheek tussen je apparaten te synchroniseren en met een groep te delen. Als je inlogt, verzamelen wij het volgende, en dit wordt aan je account gekoppeld:

   - **Accountgegevens.** Je kunt inloggen met Apple, met Google of met een inloglink die naar je e-mailadres wordt gestuurd. Wij ontvangen een account-ID, je e-mailadres (bij "Verberg mijn e-mailadres" van "Log in met Apple" een doorstuuradres) en, als de inlogdienst er een verstrekt of je er zelf een invoert, je naam. Wanneer je een inloglink aanvraagt, wordt je e-mailadres naar onze server gestuurd, die de link aanmaakt en de e-mail verstuurt via onze e-mailbezorgdienst (de pagina waarop je een AI-app verbindt, verstuurt op dezelfde manier een 6-cijferige code in plaats van een link); wij bewaren eenrichtingshashes van het adres en van het netwerkadres waar de aanvraag vandaan kwam, met de tijdstippen van de aanvragen, uitsluitend om herhaalde aanvragen te beperken, en verwijderen ze automatisch zodra er sinds de laatste aanvraag een dag is verstreken.
   - **Profiel.** De weergavenaam die je kiest en, als je er een toevoegt, een profielfoto. Foto's worden vóór het uploaden verkleind en ontdaan van locatie- en camerametadata. Je profiel wordt getoond aan de leden van de groepen waartoe je behoort, en andere ingelogde gebruikers van folino die je account-ID kennen, kunnen het opvragen.
   - **Je partituren en annotaties.** Wanneer synchronisatie is ingeschakeld (je kunt synchronisatie op elk moment uitschakelen in "Settings" [Instellingen]), worden de partituurbestanden in je bibliotheek, de bijbehorende gegevens (zoals titel, componist, bestandsgrootte en of ze als favoriet zijn gemarkeerd), je annotaties, de audiobestanden die je aan partituren koppelt (met hun uitlijning op de tellen) en een geschiedenis van de nootbewerkingen die je uitvoert (inclusief het apparaat waarop ze zijn uitgevoerd) in de cloud opgeslagen, zodat je andere apparaten ze ontvangen.
   - **Verbeteren van de partituurherkenning.** Wij kunnen gesynchroniseerde partituurbestanden (pdf's en wat folino daaruit heeft gelezen) gebruiken om te beoordelen en te verbeteren hoe nauwkeurig folino partituren leest, inclusief het trainen van machinelearningmodellen. Dit gebruik blijft intern bij Harmolo, staat los van je accountgegevens en de gegevens worden nooit aan derden verstrekt. Neem contact met ons op als je wilt dat wij hiermee stoppen.
   - **Gedeelde groepen.** Groepen zijn alleen op uitnodiging toegankelijk. Wat je aan een groep toevoegt — partituren en de audio die eraan is gekoppeld, de annotaties die je als gedeeld markeert, de naam en afbeelding van de groep — is zichtbaar voor de leden van de groep, samen met je weergavenaam en profielfoto. Annotaties die je als privé markeert, worden bij de groep opgeslagen maar niet aan andere leden getoond; de beheerder van de groep heeft er technische toegang toe, zodat ze bij het verwijderen van een groep kunnen worden verwijderd, en folino toont ze nooit aan de beheerder.
   - **Activiteit bij gedeelde en gesynchroniseerde partituren.** Terwijl je een gesynchroniseerde of gedeelde partituur geopend hebt, kunnen je andere apparaten en de leden van die groep zien dat je deze bekijkt of bewerkt en waar je cursor staat. Deze informatie wordt verwijderd wanneer je de partituur sluit of offline gaat. Terwijl je een gesynchroniseerde partituur bewerkt, wordt een kortstondige bewerkingsvergrendeling met je weergavenaam bewaard, zodat niet twee personen tegelijk bewerken.
   - **Apparaat-ID.** Een willekeurige ID die voor elke installatie van de app wordt aangemaakt, wordt samen met de bovengenoemde activiteit, bewerkingsvergrendeling en bewerkingsgeschiedenis opgeslagen, zodat je eigen apparaten van elkaar kunnen worden onderscheiden. Deze wordt niet gebruikt voor advertenties of tracking.
   - **Abonnementen.** Het kopen van folino plus of folino pro is optioneel en vereist een account waarmee je bent ingelogd; het plan hoort bij dat account, en partituren maken en bewerken blijft gratis. De aankoop wordt verwerkt door de App Store (iPhone, iPad, Mac), Google Play (Android) of de Microsoft Store (Windows); wij ontvangen nooit je betaalkaart- of factureringsgegevens. Om het plan toe te passen, stuurt de app de ondertekende transactiegegevens van de store naar onze server, die deze bij de store verifieert en een abonnementsrecord bewaart (de store, het product – plan en periode –, de status van het abonnement, de aankoop- en vervaldatum en de transactie-ID van de store) samen met een aankooptoken dat de aankoop aan je account koppelt; alleen het resulterende plan (bijvoorbeeld "plus") wordt in het account zelf opgeslagen, en de app leest alleen dat. De store (Apple) meldt verlengingen, opzeggingen en terugbetalingen aan onze server, en onze server controleert ook periodiek de status van het abonnement bij de store om het record actueel te houden. Deze gegevens worden uitsluitend gebruikt om je plan te leveren, niet voor advertenties of tracking.
   - **Meldingen en feedback.** Als je een lid of een groep meldt, of feedback stuurt, opent je eigen e-mailapp een bericht aan ons met de ID's die nodig zijn om er actie op te ondernemen (bijvoorbeeld de groep, het lid en je account-ID) en je app-versie, besturingssysteemversie en apparaatmodel. Er wordt niets verzonden tenzij je die e-mail verstuurt.

   Wij gebruiken deze informatie uitsluitend om deze functies te leveren (inloggen, synchroniseren, delen met je groepen, het toepassen van een abonnementsplan en het afhandelen van meldingen) en voor het hierboven beschreven verbeteren van de partituurherkenning. De gegevens worden opgeslagen bij onze cloudaanbieder en zijn niet end-to-end versleuteld, zodat ze voor ons als exploitant van de dienst toegankelijk zijn; wij verschaffen ons alleen toegang tot de gegevens wanneer dat nodig is om de dienst te exploiteren, de partituurherkenning te verbeteren, op een melding te reageren of aan de wet te voldoen.

5. **AI-agent** (Mac, Windows, alleen als je die instelt)
   Met het AI-agentpaneel kun je een AI-agent die je al gebruikt — Claude Code van Anthropic of Codex van OpenAI — je partituren laten lezen en bewerken. Het doet niets totdat je het instelt, en voordat een agent voor het eerst wordt gebruikt, vraagt folino je om toestemming om je gegevens naar die agent te sturen. Wanneer je de agent gebruikt, worden je berichten, de lijst met partituren in je bibliotheek, de inhoud van de partituur waarmee het paneel werkt en van de andere partituren die de agent leest (ook groepspartituren), en de pagina's van bijgevoegde bestanden die de agent bekijkt, door het programma van die agent onder je eigen account naar Anthropic of OpenAI gestuurd; de voorwaarden en het privacybeleid van dat bedrijf zijn van toepassing. Niets hiervan loopt via onze servers, en wij ontvangen het niet. Je kunt je toestemming intrekken in "Settings → Agent" (Instellingen → Agent).

   De agent kan ook op het web zoeken en webpagina's openen om je te antwoorden. Waarnaar hij zoekt, wordt naar Anthropic of OpenAI gestuurd. Wanneer Claude Code een webpagina opent, ontvangt de website de gebruikelijke verzoekgegevens, zoals je netwerkadres, en wordt de inhoud van de pagina naar Anthropic gestuurd.

   Een AI-agent die je zelf met folino verbindt, bijvoorbeeld vanuit een terminal, leest de geopende partituur. Andere partituren in je bibliotheek leest die alleen zolang "Allow reading other scores in the library" is ingeschakeld in "Settings → Agent" (Instellingen → Agent); dit staat standaard uit.

6. **Andere AI-apps verbinden** (alleen als je er een verbindt)
   Je kunt AI-apps zoals Claude of Muse met je folino-account verbinden. Zodra de AI-app is verbonden, krijgt die de lijst met je eigen gesynchroniseerde partituren en leest die, voor zover je verzoeken dat vereisen, de inhoud van die partituren. Als je bewerken toestaat, kan de AI-app ook partituren wijzigen en maken. Deze gegevens gaan via onze server naar het bedrijf dat de AI-app aanbiedt; de voorwaarden en het privacybeleid van dat bedrijf zijn van toepassing. Als je het toestaat, geldt hetzelfde voor de partituren van de groepen waarvan je lid bent. Partituren die je met een groep deelt, kunnen ook worden verstuurd naar AI-apps die andere leden verbinden. De beheerder van een groep kan het gebruik van AI-apps voor de groep uitschakelen.

   Om de verbinding in stand te houden, bewaren wij de naam van de AI-app, wat je de app hebt toegestaan, wanneer de app is verbonden en voor het laatst is gebruikt, versleutelde inloggegevens, en de ID's en het aantal van de partituren die de app heeft bewerkt. Een verbinding eindigt 90 dagen na het laatste gebruik of één jaar nadat ze tot stand is gebracht, en het record ervan wordt dan automatisch verwijderd. De ID's en het aantal van de bewerkte partituren worden ongeveer een maand na de laatste bewerking automatisch verwijderd. Om te stoppen, verwijder je de verbinding met folino in de instellingen van de AI-app. Als je wilt dat ook het record van de verbinding op onze server meteen wordt verwijderd, neem dan contact met ons op via het onderstaande e-mailadres.

folino toont geen advertenties. Wij verkopen geen persoonsgegevens en gebruiken ze niet voor tracking via apps of websites van andere bedrijven.

## Dienstverleners en verstrekking van persoonsgegevens aan derden

Wij verstrekken geen persoonsgegevens aan derden, behalve zoals beschreven in dit beleid of wanneer de wet dit vereist. De volgende dienstverleners verwerken gegevens namens ons:

- **Google (Firebase)** — accountaanmelding (Firebase Authentication), cloudopslag van gesynchroniseerde en gedeelde gegevens (Cloud Firestore, Cloud Storage, Realtime Database), serverfuncties, integriteitscontroles van de app (Firebase App Check), configuratie, crashrapportage (Firebase Crashlytics) en gebruiksanalyse (Google Analytics for Firebase; op Windows Google Analytics).
- **Sentry** — crashrapportage op Windows.
- **Cloudflare** — cloudopslag van de audiobestanden die aan partituren zijn gekoppeld (Cloudflare R2).
- **Resend** — bezorging van inlog-e-mails.
- **Apple en Google** — wanneer je kiest voor "Log in met Apple" of "Inloggen met Google", handelt die dienst je aanmelding af onder zijn eigen privacybeleid. Wanneer je een abonnement koopt, verwerkt de App Store of Google Play bovendien de betaling onder eigen voorwaarden en eigen privacybeleid.
- **Microsoft** — wanneer je op Windows een abonnement koopt, verwerkt de Microsoft Store de betaling onder eigen voorwaarden en eigen privacybeleid.
- **GitHub** — folino downloadt aanvullende instrumentklanken, en het model waarmee het een opname in afzonderlijke sporen (stems) scheidt, van GitHub, dat standaard verzoekgegevens zoals je netwerkadres ontvangt.

Inhoud die je aan een gedeelde groep toevoegt, wordt uit de aard der zaak gedeeld met de leden van die groep.

Als je de AI-agent gebruikt, worden de gegevens die hierboven onder "AI-agent" zijn beschreven onder je eigen account naar Anthropic of OpenAI gestuurd. Zij zijn niet onze dienstverleners, en hun eigen privacybeleid is van toepassing.

Als je een andere AI-app verbindt, worden de gegevens die hierboven onder "Andere AI-apps verbinden" zijn beschreven op jouw verzoek naar het bedrijf gestuurd dat die app aanbiedt. Dat bedrijf is niet onze dienstverlener, en zijn eigen privacybeleid is van toepassing.

Je gegevens kunnen worden opgeslagen en verwerkt in andere landen dan je eigen land, waaronder Japan, Singapore en de Verenigde Staten.

## Bewaring en verwijdering van gegevens

- **Crash- en diagnostische gegevens** worden gedurende een beperkte periode door de crashrapportagedienst bewaard en daarna verwijderd. Firebase Crashlytics bewaart crashgegevens 90 dagen voordat het begint met het verwijderen ervan uit zijn live- en back-upsystemen. Op Windows bewaart Sentry crashgegevens 30 dagen.
- **Gebruiksgegevens** worden door de analysedienst bewaard gedurende de bewaartermijn die wij instellen, maximaal 14 maanden.
- **Account- en gesynchroniseerde gegevens** worden bewaard totdat je je account verwijdert. De geschiedenis van nootbewerkingen wordt ongeveer 12 maanden na elke bewerking automatisch verwijderd. Een partituur die je naar "Recently Deleted" (Recent verwijderd) verplaatst, wordt van je andere apparaten verwijderd, maar de kopie op de server blijft bewaard totdat je je account verwijdert. Een audiobestand dat je van een partituur loskoppelt, wordt ongeveer 30 dagen later van de server verwijderd, en de audiobestanden van een partituur die je naar "Recently Deleted" verplaatst, worden ongeveer 30 dagen na het verplaatsen verwijderd. Wij kunnen audio of andere inhoud ook verwijderen naar aanleiding van een melding van inbreuk op rechten, zoals beschreven in de [Gebruiksvoorwaarden van folino](/terms/en/).
- **Je account verwijderen.** "Settings → Account → Delete Account…" (Instellingen → Account → Account verwijderen…) verwijdert je account samen met de partituren, annotaties, bewerkingsgeschiedenis, het profiel en de foto's die ervoor zijn opgeslagen, en verwijdert je uit je groepen (een groep waarvan je het laatste lid was, wordt verwijderd). Partituren die je hebt toegevoegd aan een groep die blijft bestaan, blijven beschikbaar voor de andere leden van die groep, en kopieën die al naar de apparaten van andere leden zijn gedownload, kunnen niet worden teruggehaald. Gegevens op je eigen apparaat worden niet verwijderd door je account te verwijderen.
- **Het de-installeren van folino op Windows** verwijdert wat folino in zijn eigen opslag op die pc bewaart, zoals je bibliotheek en instellingen. Als je bent ingelogd, worden je inloggegevens alleen in Referentiebeheer van Windows op die pc bewaard en blijven ze daar na het de-installeren staan; log uit in folino voordat je het de-installeert, of verwijder ze in Referentiebeheer.
- **Abonnementsrecords.** Het verwijderen van je folino-account zegt je abonnement bij de store niet op; zeg het op in de abonnementsinstellingen van de App Store, Google Play of je Microsoft-account. Wanneer je je account verwijdert, verwijderen wij het aankooptoken en de koppeling van het record aan je account. Het abonnementsrecord zelf wordt zonder de koppeling aan jou bewaard als vastlegging van een aankoop bij de store, voor de boekhouding en terugbetalingen en zodat Aankopen herstellen (Restore Purchases) later een actief abonnement weer aan een nieuw account kan koppelen.
- Je kunt ook verzoeken om inzage in, correctie van of verwijdering van gegevens die verband houden met je gebruik van folino door contact met ons op te nemen via het onderstaande e-mailadres.

## Wijzigingen in dit beleid

Wij kunnen dit Privacybeleid indien nodig bijwerken. Eventuele wijzigingen worden van kracht zodra ze op deze pagina zijn geplaatst.

## Contact

Aanbieder: Harmolo
E-mail: contact@harmolo.com
