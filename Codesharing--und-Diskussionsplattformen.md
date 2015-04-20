# Übersicht und Analyse von Onlinetools für den Entwicklungsprozess von web-basierten Anwendungen
In diesem Artikel geht es um die Analyse und den Vergleich von Communitys, Plattformen, Portalen und Tools, die im Entwicklungsprozess des Frontends von web-basierten Anwendungen eine Rolle spielen können.

##Code-Playgrounds
Eine Art von Tools, die relevant sind und bei Webentwicklern immer beliebter werden sind die sogenannten Code-Playgrounds. Ein Code-Playground ist ein Online-Dienst, der es ermöglicht Code direkt im Browser zu schreiben und auszuführen. Ein zusätzlicher Webserver, lokaler Editor oder eine Entwicklungsumgebung werden dabei nicht benötigt. Das heißt es fallen auch die Arbeitsschritte weg, die benötigt werden um Code lokal oder auf einem entfernten Server auszuführen. Wie z.B. die Konfiguration von Webserver und Entwicklungsumgebung, das Erstellen der Dateien in denen gecoded wird oder das Herunterladen und/oder die Einrichtung von Frameworks und Libraries.

Die meisten Playgrounds können kostenlos verwendet werden. Zum Teil bieten diese gegen Bezahlung Premiumdienste an. In der Regel kann der entwickelte Code über eine eindeutige URL geteilt, in andere Webseiten eingebettet werden oder von anderen Nutzern "geforkt" werden.  

Dadurch ergeben sich unterschiedliche Szenarien in denen die Code-Playgrounds Verwendung finden. In der Regel werden sie jedoch nicht dazu genutzt komplette web-basierte Projekte darin zu entwickeln sondern für kleinere Anwendungsfälle. Z.B. werden Proof of Conepts oder Prototypen damit erstellt, Codeschnipsel erzeugt und getest, die bestimmte Probleme lösen oder die zu Demonstrationszwecken in Tutorials oder in der Beschreibung von best practices eingebettet werden.

Es gibt unterschiedliche Kategorien in denen Code-Playgrounds eingeordnet werden können.

* Online Compiled Source Code Playgrounds  
Dies sind Playgrounds für Programmiersprachen deren Quellcode zunächst kompiliert werden muss, bevor das entwickelte Programm ausgeführt werden kann. Der Prozess von der Kompilierung bis zum Ausführen der Anwendung findet komplett online statt.
* Online Web Client-Side Source Code Playgrounds  
Playgrounds die speziell auf die clientseitige Webentwicklung ausgelegt sind werden dieser Kategorie zugeordnet. Hierunter zählen das Entwickeln mit HTML, CSS und JavaScript.
* Online Web Server-Side Source Code Playgrounds  
Dies sind die Gegenstücke zu den "Web Client-Side Source Code Playgrounds" und unterstützen serverseitige Technologien und Sprachen wie SQL, PHP und Node.js.

Eine Übersicht von Playgrounds mit Zuordnung zu den Kategorien befindet sich auf [http://en.wikipedia.org/wiki/Online_Source_Code_Playgrounds](http://en.wikipedia.org/wiki/Online_Source_Code_Playgrounds)(aufgerufen am 18.02.2015)


###Vergleich von Online Web Server-Side Source Code Playgrounds

Da das Projekt "Mockup2markup" sich an Frontend-Entwickler richtet, wird sich der folgende Abschnitt ausschließlich mit Online Web Server-Side Source Code Playgrounds beschäftigen.  
Recherchiert man über die Suchmaschine Google nach den Stichworten "code playgrounds" stößt man auf die Seite [http://techslides.com/30-code-playgrounds-and-sharing-tools](http://techslides.com/30-code-playgrounds-and-sharing-tools)(aufgerufen am 19.02.2015) welche eine Übersicht über 30 Code Playgrounds und Sharing Tools bietet. Betrachtet man davon nur die Tools die für die Frontentwicklung ausgelegt sind und HTML, CSS und JavaScript unterstützen, bleiben acht Stück über.

## Artikel die verschiedene Code-Playgrounds vergleichen	
* [http://mediaunmasked.com/reviews/software/codepen-jsfiddle-cssdeck-liveweave-jsbin-dabblet](http://mediaunmasked.com/reviews/software/codepen-jsfiddle-cssdeck-liveweave-jsbin-dabblet) - vom 13.01.2014
* [http://voidcanvas.com/jsbin-jsfiddle-or-codepen-which-one-to-use-and-why/](http://voidcanvas.com/jsbin-jsfiddle-or-codepen-which-one-to-use-and-why/) - vom 16.03.2014
	

***
##JS Fiddle
| Website        | [http://jsfiddle.net](http://jsfiddle.net)           |
| :------------- |:-------------| 
| Entwickler      | [Piotr Zalewa](http://webdev.zalewa.info) und [Oskar Krawczyk](https://twitter.com/oskar)|
| Unterstützte Präprozessoren | CoffeScript, SCSS |
| Unterstützte Frameworks | über 30 Stück unter anderem DOJO, Processing, jQuery, Mootools und AngularJS. Üder das Dropdown kann jedoch immer nur ein Framework ausgewählt und genutzt werden.
| Open Source | nein |
| Kostenlos | Ja |

### Sharingfunktionen, Kollaboration, Feedback- und Kommentarfunktionen
Die Sharingfunktionen von JS Fiddle sind breit gefächert. So kann der komplette Code über eine URL geshared werden oder nur das gerenderte Ergebnis. Zudem kann eine Instanz auf Facebook oder Twitter publiziert werden oder via iFrame eingebettet werden, welches mit unterschiedlichen Parametern noch konfiguriert werden kann. Hierzu gibt es auf [http://doc.jsfiddle.net/use/embedding.html](http://doc.jsfiddle.net/use/embedding.html) eine Dokumentation. Einzelne Instanzen können auch von anderen Nutzern geforkt werden.

Kollaboratives Arbeiten an einer instanz ist mit JS Fiddle möglich. Zudem kann dabei auch via Chat und Audio-Chat kommuniziert werden.  

Eine Kommentar oder Bewertungsfunktion von erstellten Instanzen ist nicht möglich

### Weitere Funktionen
JS Fiddle bietet eine intergrierte Versionierung. Nachdem der Update-Button gedrückt wurde, wird ein Snapshot der Instanz erstellt und die Zahl im Unterpfad der URL wird iteriert:  
http://jsfiddle.net/6q3y9bqz/4/  
http://jsfiddle.net/6q3y9bqz/5/  
http://jsfiddle.net/6q3y9bqz/6/  
Über diese URL kann auf die vorherigen Zustände der Instanz zugegriffen werden.
  
Des Weiteren kann exterens JavaScript unter Angabe einer URL eingebettet werden und AJAX-Requests simuliert werden. Weiteres zu AJAX-Requests auf auf [http://doc.jsfiddle.net/use/echo.html](http://doc.jsfiddle.net/use/echo.html).  
Über JSHint kann der eingegebenen JavaScript-Code validiert werden.

* Guter Blog-Beitrag zu JSFiddle: [http://blog.selfhtml.org/2013/10/11/jsfiddle-fuer-anfaenger-und-fortgeschrittene/](http://blog.selfhtml.org/2013/10/11/jsfiddle-fuer-anfaenger-und-fortgeschrittene/)
  
![image](images/screenshot_js_fiddle.jpg)

##JS Bin
| Website        | [http://jsbin.com](http://jsbin.com)  |
| :------------- |:-------------| 
| Entwickler      | [https://github.com/jsbin/jsbin/graphs/contributors](https://github.com/jsbin/jsbin/graphs/contributors)s|
| Unterstützte Präprozessoren | Less, Myth, SASS, SCSS, Stylus, Jade |
| Unterstützte Frameworks |über 30 Stück unter anderem DOJO, Processing, jQuery, Mootools und AngularJS. Üder das Dropdown kann jedoch immer nur ein Framework ausgewählt und genutzt werden.
| Open Source | ja [https://github.com/jsbin/jsbin/](https://github.com/jsbin/jsbin/) |
| Kostenlos | Grundfunktionen Ja, erweiterte Funktionen kosten 8€ pro Monat. Features siehe [https://jsbin.com/upgrade](https://jsbin.com/upgrade) |

### Sharingfunktionen, Kollaboration, Feedback- und Kommentarfunktionen
Wie bei JS Fiddle kann der komplette Code über eine URL geshared werden, oder nur das gerenderte Ergebnis. Eine Einbettung als iFrame ist auch möglich, jedoche kein Publikation via Twitter oder Facebook. Stattdessen kann der Code als GitHub Gist exportiert und damit anderen Nutzern zur Verfügung gestellt werden. Jedes Gist kann von anderen Nutzern kommentiert und über die "Star-Function" bewertet werden. Da jedes Gist ein eigenes Repository darstellt, stehen hier alle Funktionen die Git-Repositories bieten (forken, klonen, Versionierung etc.) zur Verfügung.  
Wie bei JS Fiddle können einzelnen Instanzen von anderen Nutzern geforkt werden.

Kollaboratives Arbeiten ist mit JS Bin nicht möglich, aber in der Enwicklung.

Eine Kommentar oder Bewertungsfunktion von erstellten Instanzen ist nicht vorhanden, aber wie zuvor beschrieben in Kombination über GitHub Gists möglich.

### Weitere Funktionen
JS Bin bietet eine integrierte Versionierung, die genauso funktionert wie bei JS Fiddle
  
Des Weiteren kann exterens JavaScript unter Angabe einer URL eingebettet werden und AJAX-Requests simuliert werden (siehe [http://jsbin.com/help/ajax-requests](http://jsbin.com/help/ajax-requests).

Zu den üblichen Fenstern in den HTML, CSS und JavaScript erzeugt wird und das Ergebnis gerendert wird, gibt es ein Fenster in denen Konsolenausgaben geschrieben werden.

Im Gegensatz zu JS Fiddle wird das Ergebnis der Instanzen in Echtzeit nach jeder Eingabe von Quellcode gerendert. Die automatische Ausführung von JavaScript kann optional aktiviert werden.

In der kostenpflichtigen Pro-Version werden noch weitere features angeboten. Weitere Informationen dazu unter [https://jsbin.com/upgrade](https://jsbin.com/upgrade)
![image](images/screenshot_js_bin.jpg)

##Codepen
| Website        | [http://codepen.io](http://codepen.io)  |
| :------------- |:-------------| 
| Entwickler      | [Piotr Zalewa](http://webdev.zalewa.info) und [Oskar Krawczyk](https://twitter.com/oskar)|
| Unterstützte Präprozessoren | SASS, SCSS, LESS, Stylus, Haml, Markdown, Slim, Jade, CoffeeScript, |
| Unterstützte Frameworks | jQuery, jQuery UI, AngularJS, Prototype, YUI, Ext JS, Dojo und AngularJS. Üder das Dropdown kann jedoch immer nur ein Framework ausgewählt und genutzt werden.
| Open Source | nein |
| Kostenlos | Grundfunktionen Ja, erweiterte Funktionen kosten 8,33€ pro Monat. Features siehe [https://jsbin.com/upgrade](https://jsbin.com/upgrade)|


### Sharingfunktionen, Kollaboration, Feedback- und Kommentarfunktionen

Ein Codepen kann über eine eindeutige URL geshared werden. Die Einbettung als iFrame ist nicht möglich, dafür kann der Code auf Twitter, Facebook oder Google+ publiziert werden. Ein Export als GitHub Gist ist möglich. Welche Vorteile das bringt wird in dem Kapitel zu JS Bin erläutert.
Einzelnen Instanzen könen nach dem ersten Speichern  von anderen Nutzern geforkt werden.

Kollaboratives Arbeiten ist mit Codepen erst in der kostenpflichtigen Version möglich. 

Eine Kommentar oder Bewertungsfunktion von erstellten Instanzen ist, zumindest in der kostenlosen Version nicht möglich. Allerdings können die exportieren GitHub Gists kommentiert und bewertet werden. Ob es entsprechende funktionen auch bei den kostenpflichtigen Version möglich ist, konnte nicht getestet werden.

### Weitere Funktionen
Codepen bietet bietet keine integrierte Versionierung.
  
Des Weiteren kann exterens JavaScript unter Angabe einer URL eingebettet werden und AJAX-Requests simuliert werden (siehe [http://blog.codepen.io/2013/09/23/ajax-codepen/](http://blog.codepen.io/2013/09/23/ajax-codepen/).

Bei der Anordnung der Fenster bietet Codepen viele Möglichkeiten. Einzelne Fenster können in der Größe verändert werden, ein und ausgeblendet werden und auf drei unterschiedliche Arten angeordnet werden.

Der Benutzer kann entscheiden ob das Ergebnis der Instanzen in Echtzeit nach jeder Eingabe von Quellcode automatisch gerendert wird oder erst nach dem Druck auf einen enstprechenden Button.

In der kostenpflichtigen Pro-Version werden noch weitere Features angeboten. Weitere Informationen dazu unter [[http://blog.codepen.io/2013/09/23/ajax-codepen/]([http://blog.codepen.io/2013/09/23/ajax-codepen/](http://blog.codepen.io/2013/09/23/ajax-codepen/)

![image](images/screenshot_codepen.jpg)

##CSS DECK
| Website        |http://cssdeck.com](http://cssdeck.com)  |
| :------------- |:-------------| 
| Entwickler      | Entwickler: [Rishabh](http://codetheory.in)|
| Unterstützte Präprozessoren | SASS, SCSS, LESS, Stylus, Haml, Markdown, Slim, Jade, CoffeeScript |
| Unterstützte Frameworks | jQuery, jQuery UI, AngularJS, Prototype, YUI, Ext JS, Dojo und AngularJS. Üder das Dropdown kann jedoch immer nur ein Framework ausgewählt und genutzt werden. |
| Open Source | nein |
| Kostenlos | Ja |


### Sharingfunktionen, Kollaboration, Feedback- und Kommentarfunktionen
In CSS Deck kann eine Instanz über eine eindeutige URL geshared werden oder nur das gerenderte Ergebnis freigegeben werden. Zudem ist eine Einbeddung als iFrame möglich und der Code kann auf Twitter, Facebook oder Google+ publiziert werden. 

In CSS Deck ist kollaboratives arbeiten ohne entstehende Kosten möglich. Zusätzlich exisitert eine Chat- und Kommentarfunktion.

### Weitere Funktionen
Versionierung und das Forken von Instanzen wird von CSS Deck nicht unterstützt.

Externes Javascript kann jedoch unter Angabe einer URL eingebettet werden und auch AJAX-Requests können realisiert werden.



![image](images/screenshot_cssdeck.jpg)

##Dabblet

| Website        | [http://dabblet.com](http://dabblet.com)  |
| :------------- |:-------------| 
| Entwickler      | siehe [https://github.com/LeaVerou/dabblet/graphs/contributors](https://github.com/LeaVerou/dabblet/graphs/contributors)|
| Unterstützte Präprozessoren | keine |
| Unterstützte Frameworks | keine |
| Open Source | ja [https://github.com/LeaVerou/dabblet](https://github.com/LeaVerou/dabblet)|
| Kostenloss | ja|



### Sharingfunktionen, Kollaboration, Feedback- und Kommentarfunktionen

Eine Dabblet-Instanz kann über eine eindeutige URL geshared werden. Bis auf den Export via Github Gist bietet Dabblet jedoch keine weiteren Export- und Einbettungsmöglichkeiten.

Kollaboratives Arbeiten ist mit Dabblet nicht möglich und Kommentar- und Bewertungsfunktionen sind nur über den Umweg via GitHub Gist möglich.

Eine Kommentar oder Bewertungsfunktion von erstellten Instanzen ist, zumindest in der kostenlosen Version nicht möglich. Allerdings können die exportieren GitHub Gists kommentiert und bewertet werden. Ob es entsprechende funktionen auch bei den kostenpflichtigen Version möglich ist, konnte nicht getestet werden.

### Weitere Funktionen
Der Funktionsumfang von Dabblet ist sehr eingeschränkt. Es existiert keine Versionierungsfunktion und es werden keine Präpozessoren und Frameworks unterstützt.

Eine Einbettung von externem Javascript ist nicht möglich und generell ist die Unterstützung von Javascript eingeschränkt und befindet sich zur Zeit im Alphastadium.

Das Interface wirkt nicht sehr durchdacht und unbersichtlich. Die Beschriftung der Buttons zum Ein- und Ausblenden der einezelnen Bereiche ist verwirrend.

![image](images/screenshot_dabblet.jpg)

##Liveweave


| Website        | [http://liveweave.com](http://liveweave.com)  |
| :------------- |:-------------| 
| Entwickler      | [Amit Sen](http://amitavasen.com|
| Unterstützte Präprozessoren | keine |
| Unterstützte Frameworks | jQuery, jQuery UI, AngularJS, Prototype, YUI, Ext JS, Dojo und AngularJS. |
| Open Source | Nein|
| Kostenloss | ja|


### Sharingfunktionen, Kollaboration, Feedback- und Kommentarfunktionen
Wie bei den anderen Codeplaygrounds auch, kann eine Instanz über eine eindeutige URL geshared werden.
Liveweave. Einbettungsmöglichkeiten der Instanzen werden nicht angeboten, dafür kann der Code als einzelne HTML-Datei heruntergeladen werden. In dieser ist auch das CSS und Javascript der Liveweave-Instanz eingebettet.
Zudem kann der Code auch als ZIP-Datei heruntergeladen werden in welcher separate Dateien für das HTML, CSS und Javascript enthalten sind.

Kollaboratives arbeiten ist mit Liveweave ohne größeren Aufwand möglich. Hierzu muss nur eine spezielle URL, die vom System generiert wird, an die Kollaboraten weitergegeben werden. Als weitere Funktionen stehen ein Chat und Audio-Chat zur Verfügung.

Kommentar- oder Bewertungsfunktionen stehen nicht zur Verfügung.

### Weitere Funktionen
Liveweave bietet keine integrierte Versionierung, die genauso funktionert wie bei JS Fiddle.

Dafür bietet Liveweave als einziges Tool einen Generator für Blindtexte und unterschiedliche Generatoren für CSS3 mit WYSIWYG-Funktionen. Beispielsweise für aberundete Ecken, Transformationen, Farbverläufe und Mehrspaltensatz. 
  
Für die Anordnung der Fenster existieren vier vorgegebene Layouts, zudem kann die Größe der Fenster angepasst werden.

Externes JavaScript kann unter Angabe einer URL eingebettet werden. 

Das gerenderte Ergebnis kann entwerder in Echtzeit angezeigt werden oder erst nach Betätigung eines Knopfes. Zwischen den beiden Modis kann beliebig umgeschaltet werden.


![image](images/screenshot_liveweave.jpg)

***













  	
