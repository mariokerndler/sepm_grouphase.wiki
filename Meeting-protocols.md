This wiki page contains protocols for internal meetings, JFX Meetings as well as Internal and Management reviews. The purpose of these protocols is to capture the discussed topics and results, summarising the meeting semantically. Therefore @11913096 does not claim syntactical or grammatical correctness.\
DISCLAIMER: Internal meetings were held in german, so protocols are too.

<details>
<summary>Table of contents</summary>

[[_TOC_]]

</details>

# Internal Meetings

## Meeting 24.6. 19h

**Agenda:**  
	-Bestandsaufnahme  
	-letzte TODOs aufteilen  
	-offene Fragen fürs MR3 besprechen (welche Designpattern haben wir verwendet? 3 Storylines ausdenken)

Commission-Durchlauf geht schon fast ganz (vielleicht jetzt ganz?)

negotiating macht bis jetzt noch nix, vielleicht noch edit commission einbauen?

Filetype-struggles

references auf artworks anpassen, um nicht zu verwirren

vielleicht: Profilbild rechts oben anzeigen + notifications

in timeline view: add title to know where user is

wir lassen endpoints auf permitAll

oma will commission aufgeben  
oma is gelangweilt in der pension und will artist sein


**TODOs:**  
Daniel: chat tests, make commission price+instructions+deadline date editable, download final artwork  
Steve: artist feed fix many images openable at once  
Miriam: omageschichten, add search button to image search, add spinner to image upload + bugfixing  
Leon: fontsize so 10-20% vergrößern überall  
Mario: admin functionality  
Josef: Party oder so

add artwork and timpelapse to finished commissions in datagen  
einbauen große commissions: canceln nach irgendeinem schritt  
footer fixing??  


## Meeting 20.6. 12:20

**Agenda:**  
	-Plan schmieden

was fehlt?

reviews  
commissions updaten/editen

aktueller stand/wer macht was

**frontend-tuning input von tutor:**  
	-text ragt über button hinaus  
	-edit user zentrieren  
	-description artwork text zu groß für box  
	-artist search nur username anzeigen für übersichtlichkeit  

**TODOs:**  
Josef schreibt notification Tests  
Josef macht Payment  
Daniel sucht sich Testfälle  
Leon macht Timeline fertig  
Mario macht Reviews  
Miriam macht Bugfixing/offene Issues abarbeiten  
Steve macht Bugfixing/offene Issues abarbeiten  

Freitag Mittag/Nachmittag letzte TODOs besprechen  
Sonntag Mittag um 1 final merging


## Meeting 13.6. 12:00

**Agenda:**\
\-Nachbesprechung IR2\
\-Was ist zu tun?

**commission board:**\
\-only show listed/open\
\-only show "request" button to artists

Liste von applicants bei my commissions\
my commissions in sidebar

neuer commission state negotiating, wenn artist chosen, aber noch nicht gezahlt

**TODOs:**\
notification service: Mario\
commission datagen für testArtist und testUser + negotiated in enum (front+back): Steve\
mock payment und Mario helfen: Josef\
css vereinheitlichen:\
Bugfixes+Chat: alle anderen\
Protokolle in Wiki vervollständigen: Josef (IR1), Miri (MR1+2+IR2)

## Meeting 7.6. 16:30

**Agenda:**\
\-Todos/wie gehts weiter?

**Alles für commissions:**\
\-request schicken\
\-annehmen\
\-ablehnen\
\-werte ändern\
\-sketches\
\-feedback\
\-timeline

sketches in backend\
liste von artist kandidaten in commission speichern, damit user auswählen kann\
in progress/cancelled/completed ENUM

chat!!!\
pingpong für ändern/confirmen, so verhandlungsmäßig

**Ablauf:**\
user erstellt commission\
commission kommt auf commission board\
artist "accepted" commission\
diskussion zwischen user und artist im chat: user darf felder noch ändern (deadline, preis, description ausbauen)\
artist muss neue felder akzeptiern\
wenn akzeptiert -> user darf zahlen, commission startet\
wenn nicht -> commission zurück auf commission board

TEURE/BILLIGE commission nach jedem sketch abbbrechen, zahlung pro sketch entweder linear oder log\
"weiterarbeiten"? nur wenn von anfang an angegeben

nach sketchrunden\
submit final artwork\
generate timeline

frontend:\
\-sketch hochladen\
\-review hochladen\
\-commissions fertig in eineinhalb wochen!! stressen!1!!11!!!

issues, falls noch mr2 bugs über sind!\
\-anzeigen, wer eingeloggt ist\
\-user profilbild!!\
\-upload profilbild

farbe auswählen? vielleicht nur header

**TODOs:**\
neue commissionfelder (Miri)\
notification when commission updated/sketch uploaded, accept/reject commission, auth check (Mario)\
upgrade account from user to artist (Josef)\
profile picture alles (hochladen, feld von artist zu user moven) (Josef)\
tests refactoren + admin functionality anfangen frontend (Steve)\
urlaub + ein issue deiner wahl (Leon)

## Meeting 1.6. 22:00

Agenda:\
\-fertig issues ausmisten\
\-letzte branches in dev mergen\
\-fertig branches ausmisten\
\-checkstyle richten (danke mario .\_.)\
\-dev in master mergen\
\-namen entscheiden\
\-präsentation durchgehn

## Meeting 1.6. 16:00

Agenda:\
\-issues ausmisten\
\-branches in dev mergen\
\-branches ausmisten\
\-was ist noch zu tun bis abend?

weiter testen

crud fertigmachen

bugfixing

## Meeting 30.5. 11:30

**Agenda:**\
\-Namen festlegen\
\-Wer macht bis mr2 was?\
(zu vergeben: default artist/user backend, präsentation, tests!!, javadoc basic, reference ifm)

Namen festlegen: umfrage von Daniel weiterschicken

default artist und user: Josef

Leon braucht getById bei Commission

Paar Folien mit grobem Gesprächsfaden: Josef

Timeline Commission: Leon, Miri

Tests: Miri, Josef, e2e Mario, Steve macht seine Artwork/Artist tests fertig

Javadoc in interfaces: wer zeit hat

ifm: reference write/delete (Daniel, sobald commission fertig ist)

in LOG api/v1/messsages bei andren endpoints, mit annotation @Sl4j

was passiert mit masterbranch? merge von Steve reverten und dann dev reinmergen wenns soweit is (vor mr2 noch!)

**interessantes Feature zuteilen:**\
\-Artist profile (Mario)\
\-Commission Experience+Timeline (Miriam)\
\-Image Upload (Leon)\
\-Feed (Daniel)\
\-Commission board (Josef)\
\-Registration/Login (Steve)

Mittwoch nachmittag so ab 4 nochmal meeting für code zusammenmergen und so

## Meeting 28.5. 12:30

**Agenda:**\
\-wie schauts aus? was gibts? was is der plan bis montag/donnerstag

mehr Leute im testing! (miri + noch wer)

frontend hat schon login page, feed, artist page, artist edit, user edit, authentification

**bis mr2 in frontend:**\
\-commissionboard\
\-commissionexperience konzept/mockup

frontend braucht getArtistByUsername und getArtistByEmail (wichtiger)

Mario: farben im profile?\
\- colorpicker schaut nicht gut aus\
\- fixe farben?\
\- oder so 5-6 themes?

description fehlt in ArtistDto

sketches fehlt noch in ArtworkDto (mapping!)

Josef: username hat zahlen und buchstaben

**VOR MR2:**\
\-Stunden halbwegs ausgleichen (max. so 5h Unterschied zwischen max und min)\
\-cooles Feature pro Person als Spezialistenthema raussuchen und gut auskennen (vielleicht bei nächstem Meeting noch ausmachen, wer was macht)

Notiz an miri: recent Protokolle ins Wiki

Steve macht unique validation issue

**MONTAG NACH JFX** wieder kurzes checkup-meeting

## Meeting 23.5. 11:45

**Agenda:**\
\-Icebergdinge anschaun: Prioritäten festlegen\
\-Frontend-Backend connecten

Frontend braucht update user, update artist, update passwort

**Prioritäten:**\
\- frontend und backend verbinden\
\- testing!!\
\- commission in frontend und backend einbauen!

Exception handling Tutorial von Josef:\
Zusammenfassung im Wiki

Nächstes Meeting Donnerstag Abend 19h

## Meeting 19.5. 10:00

**Agenda:**\
\-Josef Sprintplanung (features aufteilen)\
\-IR Nachbesprechung

Mario braucht profilbild für artist

**Image-Obertyp für sketches, profile pic, reference pic?** ja

Daniel macht testdaten weiter

Swagger UI für endpoints einbinden (Josef)

check response statusses

**Coding guideline & commit best practice ins wiki geben:** bei commit reference auf issue angeben, dort angeben was getan wird (Miri)

Protokolle ins wiki (miri)

bei registration fehlt noch validation

Response entity bei endpoints zurückgeben

Error-handling

Liste von fertigen endpoints/endpoints, die das frontend braucht

## Meeting 13.5. 14:00

**Agenda:**\
\-Josefs Agenda

(an diesem Tag war die Protokollführende krank, darum nicht sehr anwesend, Meeting wurde von Josef geleitet)

## Meeting 9.5. 20:30

**Agenda:**\
\-Mario's Git Tutorial\
\-Josef: planen für Projekteinteilung -> Interfaces und Objekte festlegen\
\-Template verstehen

Frontendleute machen Frontend Basics, Backend lesen sich ORDENTLICH in JPA ein

**wenn man issue aufmacht:** assignee, milestone, frontend/backend angeben

WOOHOO, morgen erster Projekttag, get hyped!!

## Meeting 8.5. 20:00

**Agenda:**\
\-Namen finden\
\-Biffl-Input besprechen: Zahlungsaufteilung, Herzeigbarkeit\
\-accordingly project contract überarbeiten\
\-Anfang von Projekt planen? - Morgen 20:30

**MR1-Input:**\
\-ab bestimmtem Wert Commission cancelbar oder verlängerbar für Kunden und Arstists nach jedem abgelieferten Sketch, neuer Preis für nächste Runde\
\-sonst "normale" Commission mit festgelegten Feedbackrunden und Preis, Vorauszahlung\
\-Video von Entstehungsprozess\
\-"Timeline", die Prozess zeigt, sich nach abgeschlossener Commission selbst erstellt

**Marios Git Tutorial:**\
2 branches sollten immer funktionieren: master und dev\
Feature Branches

**neues feature:**\
neuer branch mit checkout\
auf branch wechseln\
auf branch committen

**JFX-Meeting:** morgen 11:00\
**Internal Meeting:** morgen 20:30

Miriam macht Konzept für Timeline\
Steve macht Testplan\
Josef macht Sprintplanung

## Meeting 4.5. 19:00

**Agenda:**\
\+ Fix a Project Name\
\+ Schichtendiagramm Frontend erweitern ?\
\+ Zeitplan halbwegs fixieren (Sprints und Milestones)\
\+ Non-functional requirements\
\+ Stundenliste etwas ausgleichen\
\+ Umfrage besprechen\
\+ Versionen festlegen\
\+ Genauer definieren wer morgen was macht\
\+ mögliche Fragen -> Antworten finden (wie viele Benutzer, wie viele Testdaten, was ist technisches Highlight, ...)

**Name:** Project Sketchbook

**Frontend:** Angular Material statt Bootstrap

**Zeitplan:** 3 Sprints a 2 Wochen, eine Woche Buffersprint für letzte 5-10%

**Non-functional neu:** regelmäßige backups, spezifische browserversionen von chrome und firefox, clean programming according to coding guidelines

**Zusammenfassung Umfrage:**

What features would you like to see in an art comission website? oft:\
reviews, sichere verwaltung bzgl. payment und unangemessene Inhalte, WIP and feedback during creation (!!!), feed, customizable profile (wie bei steam?), tags

honorable mentions:\
kein chat - nur inbox für feedback, willhaben paylivery (haben schon besprochen, da bräuchte man ein bankkonto), gif support

Which of these features do you find the least necessary in the context of an art comission website?

1. Review/Feedback system for customers
2. Chat
3. Browsing a content feed of artworks / A report system for inappropriate artworks mit größerem Abstand: Review/Feedback system for artists

Do you think it is a good idea to allow a client to give feedback before a comission is completed in order to improve the quality and customer satisfaction?\
77,8% yes, Rest No (16,7%) oder IDK (5,6%)

If you were to request a comission, would you be interested in the creation process of the artwork?\
100% yes :-)

As an artist would you want your comission payed upfront or upon completion?\
61,1% upfront (nur!)

**geeinigte Meinungen:**\
Highlight: customizable Artist Profile, siehe Mockup\
Benutzer: getestet auf mindestens 100 gleichzeitig, im System generell mehr möglich\
Payment: Google Pay\
Cancel Commission: for both parties before payment\
Artists can fulfill their own commissions\
Testdaten: Bildlibraries, werden ja außerdem nicht veröffentlicht\
Tags gehardcoded

**MR1:**\
\- Leon Schreiber + Mockup herzeigen\
\- Daniel Survey Introduction und Project Plan\
\- Miriam Survey Ergebnisse\
\- Steve 15 16 17\
\- Josef Anfang + 3 4\
\- Mario 5 6 7

wegen Stundenliste: einfach alles eintragen + law of large numbers

## Meeting 2.5. 12:00

**Agenda:**\
\- User bei Aktorenmodell\
\- Umfrage Stand der Dinge\
\- Fragen an Tutor?\
\- Powerpoint\
\- Design\
\- Mockup herzeigen :-)

Customer auf User umändern - erledigt\
IDs gruppieren nach use cases

Links auf proposal oder kopieren? Kopieren

**5/18 Zielgruppe bei Umfrage** - noch weiter weiterleiten!!! am besten jeder an 5 Freunde schicken und nerven\
Ziel: 18 Teilnehmer bis Dienstag Abend

Josef schreibt Fragen an Tutor nach unserem Meeting

**Powerpoint:**\
\- Domänenmodell einfügen\
\- wie viele User? ca. 100 Anfragen gleichzeitig - Daniel recherchiert\
\- einteilen, wer was sagt: Antwort von Tutor abwarten\
\- ist geteilt im Discord

**Mockup/Design:**\
\- Klick-experience vom schiefen Design is cool\
\- grundsätzlich aber eher übersichtliches Design weil so viele Bilder\
\- Social Media Integration? eher nicht so\
\- Commission Design/ Oberfläche recherchieren\
Neuer Lösungsansatz als Paper Mockup? Tutor fragen

**WBS:**\
\- Versionen eintragen\
\- Sprint-Daten anpassen (Tutor fragen wie viele? 3?)

**Zusammenfassung:**\
\- Umfrage weiterschicken!!!\
\- Tutor fragen und auf schlüssige Antwort hoffen (auch, wie generell Project Contract grad ausschaut, alle Unterpunkte in 15min?)\
\- recherchieren zu Useranzahl & Oberfläche\
\- Powerpoint ausbauen: alle\
\- Versionen in Iceberg List und WBS\
\- bis Dienstag Abend Umfrage herumschicken (und analysieren: Miriam)\
\- mögliche Fragen sammeln\
\- Google Docs machen für Protokolle

## Meeting 27.4. 18:00

**Agenda:**\
\-Termin für MR ausmachen\
\-Projektauftrag besprechen

**Iceberg:** Priority aus Umfrage, Aufwand, Version einteilen, Zuständige zuteilen

**TODO:** -Zielgruppenumfrage -Präsentation

**Josef schreibt Mail an Tutor** wegen Termin, Unterpunkte von Agenda (Mockup, kollaboratives Protokoll)

**Bis Samstag, 30.4.** contract finalisieren (eigene Rollen konkretisieren)

**Bis Montag, 2.5.:**\
Daniel: Umfrage\
Steve: Features\
Miriam: Umfrage analysieren\
Leon: Powerpoint\
Mario: Mockup\
Josef: Vorstellung Projektidee

## Meeting 15.4. 11:00

**Agenda:**\
\-Projektvorschlag überarbeiten anhand\
\-Name aussuchen\
\-Substitute roles bestimmen\
\-Bezeichnungen von Customers/Commissions vereinheitlichen\
\-Fehlende Features\
\-Domänenmodell besprechen/überarbeiten

**Name:** vorübergehend Project Sketchbook, Namen finden und abstimmen bis rechtzeitig vor Projektvorstellung am 21.4. 15h

**Substitute roles:** sind eingetragen

**Bezeichnungen:** Customers/Commissions

**Features fehlen:** eingefügt

**Domänenmodell:** überarbeitet

**Frage von Josef:** Dürfen nicht eingeloggte visitors auch browsen?\
Antwort: Nein

**Frage von Steve:** Können commissions direkt gestellt werden?\
Antwort: Nein (Schwarzarbeit über Chat natürlich trotzdem möglich)

**Josef fragt den Tutor zu**

- Brauchen wir einen Admin ? Also eine Person die den Content auf der Website verwalten kann
- Ist unser Diagramm zu umfangreich ?
- Technisches Highlight: Commissions System mit feedback und kommunikation genügt das als technisches Highlight ?
- Visitor Rolle: Es gibt grundsätzlich bei uns zwei rollen. Als zusätzliche Funktionalität soll man die seite auch ohne account navigieren können ? Oder ist das einfach zu viel
- Direkte Commissions

**alle anderen:**\
\-Projektvorschlag drüberlesen\
\-Domänenmodell vielleicht übersichtlicher machen\
\-mentale Notizen zu Projektauftrag, Angabe anschaun

## Meeting 8.4. 14:00

**Agenda:**\
\-Ideenfindung\
\-Projektvorschlag ausarbeiten anfangen

**Ideen:**\
\-Rezepte\
\-Art Commission

**Ausgangssituation:** gibt schon einige Seiten für Aufträge und Erfüllung wie etsy, fiver, auch für Künstler wie artfinder und myArtBrief gibt dort aber keine Möglichkeit, den Prozess zu verfolgen und Feedback einzubringe/einzuholen außerdem mehr artist-zentriert

**Projektbeschreibung:** ONLY DIGITAL ART public commission pool for artists to select commissions from interactive creation process (feedback for artist) artist profile showcases their work and style

customers can issue commissions artists can browse commissions customers can browse artists customers can give feedback during creation of their commissions (customers can browse (recent) artworks and like) customers can pay on-site (payment-infrastructure)

**Zielgruppe:**\
\-Künstler_innen, die Commissions anbieten wollen\
\-Auftraggeber_innen, die Commissions in Auftrag geben wollen

**Featureliste:** create new account (default customer) make account artist account customers can issue commissions artists can browse commissions customers can browse artists customers can give feedback during creation of their commissions (chat?) (customers can browse (recent) artworks and like) customers can pay on-site (payment-infrastructure) some search? default page? admin-account chat artist can reject direct commission customer can reject artist

**Aufteilung für Arbeit bis Mitte kommender Woche:**\
Projektbezeichnung und Entwicklerteam - jeder selbst\
Ausgangssituation - Leon\
Projektbeschreibung - Josef\
Zielgruppen - Mario\
Featureliste - Steve\
Domänenmodell - Daniel/Miri

# Internal reviews (IR)

## IR 1

- Mockups und Meeting protokolle in Wiki einfügen
- Timetracking soll nicht über 10h Unterschied sein
- Coding Guidelines
- Benutzerumfrage bezüglich Name
- Sprintplannung anpassen bezüglich neuer MR3 Termin
- Momentaner Projektstand: so ~7% ? 
- Live Demos für MR2 sind wichtig!
- Bidirectionalle Beziehungen (toString() und Mapping aufpassen das keine Endlosschleifen entstehen)
- Transactional für Service/Endpoint Methoden um Lazy Loading zu verwenden
- Tutor fragt bezüglich Bilder hosten auf dem TU Server

## IR 2

- MR und IR Protokolle ins Wiki einfügen
- Live Demo
- Farben!
- Footer pages
- ein präsentabler Testcase pro Person für MR3
- Designpattern-Sätze getestet
- Slider fixen (bei commission board besser untereinander, slider in commission create)
- alle sollen alle Designpattern kennen
- Liste von verwendeten Designpatterns
- Sinvolle Mockdaten
- Galerie benennen

# Management reviews (MR)

MR Meeting protocols can be be found in their own Google Doc.

## MR1
[Management Review 1 protocol](https://docs.google.com/document/d/1ZvtuBBdA9-hwzc980CEhy0Hu8ywJ5I9Tvwn5KfRBPwM/edit?usp=sharing)
## MR2
[Management Review 2 protocol](https://docs.google.com/document/d/1zS9CYr9MMjG0rtrT8tm8Q92c6OqLFPPEnwUiTsSyKuw/edit?usp=sharing)
