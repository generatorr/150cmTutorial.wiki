[[HowToContribute01]]

# Wie man zu 150cm.de beitragen kann

## Voraussetzungen

* Es geht darum, eine Webseite zu bearbeiten. Der technische Aufbau der Seite ist recht einfach, 
  wir verzichten auf ein Content Management System (CMS), 
  auf Serverseitige Skripten wie PHP, und auf eine Datenbank wie mysql.
* Die Seite besteht aus HTML-Text, 
  eingebundenen Bildern und Videos, sowie Skriptaufrufen ("bootstrap", siehe unten).
* Um eine HTML-Seite zu bearbeiten, wären ein paar Grundlagen nicht schlecht; die bekommt man [hier bei SelfHtml](http://selfhtml.org/)
* Für die gemeinsame Arbeit an einem solchen Projekt haben sich Versionsverwaltungsssysteme sehr bewährt (z.B. "git"). Das macht die Sache zwar erstmal komplizierter, als z.B. Bausteine per Mail auszutauschen, wenn man es aber einmal verstanden hat, ist es eine klare Sache.
* Das eine ist die gemeinsame Arbeit an den Quelltexten -- das andere ist die Veröffentlichung der Seite auf einem Webserver. 
  In dieser Anleitung geht es ausschließlich um die gemeinsame Arbeit an den Quelltexten.

## Was ist git?
* git ist eine Versionsverwaltung. 
* Erfahrene Programmierer benutzen Versionsverwaltungen, um den Überblick zu behalten, wenn es kompliziert wird. Kompliziert wird es wenn 
 * mehr als eine Person mitarbeitet
 * mehr als eine Datei zu bearbeiten ist
 * das Projekt länger als einen Tag läuft (eines dieser Kriterien genügt)
* Man kann es sich wie einen dicken "RÜCKGÄNGIG" Knopf im Projekt vorstellen: Mit einer Versionsverwaltung kann man jederzeit einen alten Stand der Quelltexte wiederherstellen, und man hat eine vollständige Historie, wer wann was geändert hat.
* git ist eine besonders tolle Versionsverwaltung für verteilte Teams, und bietet Vieles; wir nutzen nur einen kleinen Teil. Es gibt eine Menge Anleitungen im Internet ("git in 5 minutes"...), und man kann sich leicht verrennen. Ein guter Einstiegspunkt für Leute die mehr wissen wollen ist die [Wikipediaseite](https://de.wikipedia.org/wiki/Git).
* Wichtige Begriffe sind
 * Repository 
 * Fork
 * Checkout
 * Commit
 * Push
 * Pull-Request
 * Pull

##  Schritt für Schritt

###  1. Account bei [[https://github.com]] anlegen

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a01.png]]

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a02.png]]

Es ist notwendig, auf den Link in der Bestätigungs-Email zu klikcen

### 2. das originale "150cm" Repository bei github suchen und "fork" ausführen

Dieser Schritt legt eine Kopie des originalen Repository unter Deinen eigenen Usernamen an 

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a03.png]]

Die Adresse ist:
[https://github.com/calderacc/150cm]

Du musst mit Deinem github Useraccount angemeldet sein. Klicke auf die "Fork" Schaltfläche.

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a04.png]]

Nun siehst Du das "150cm" Repository unter Deinem Usernamen in github:

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a05.png]]

### 3. Das 150cm Repository auf Deinen eigenen Rechner bekommen

Man kann git und github über die Kommandozeile bedienen. Das ist aber ein bisschen kompliziert; daher: Verwende das Programm "GitHub Desktop", das von github kostenlos angeboten wird.

Download von "GitHub Desktop": Klicke auf den orange markierten speziellen Download Button in Deiner Kopie des 150cm Repository:

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a05.png]]

Du gelangst auf die Download-Seite von "GitHub Desktop". Folge den Anweisungen und installiere die Anwendung. Die Bildschirmfotos in diesem Tutorial wurden im Betriebssystem "Mac OS X" erstellt; Falls Du unter Windows arbeitest, wird das ein wenig anders aussehen, sollte aber gleich funktionieren.

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a06.png]]

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a07.png]]

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a08.png]]

Nachdem "GitHub Desktop" installiert ist und Du Dich mit Deinem github Useraccount angemeldet hast: Klicke auf die "+" Schaltfläche links oben:

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a09.png]]

[[https://github.com/generatorr/150cmTutorial/blob/master/tutorial/a10.png]]








 




