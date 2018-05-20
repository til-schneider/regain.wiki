[English translation](features-en)

Features
========

Diese Seite fasst die wichtigsten **Features** von regain zusammen.


Steckbrief
----------

  * **regain** ist eine anfrageorientierte, effiziente, weitgehend vom Betriebssystem unabhängige Suchmaschine.
  * Mit regain können große Datenmengen indiziert und dann in Sekundenbruchteilen durchsucht werden.
  * Es können Dateien (Text, HTML, XML, Excel, Powerpoint, Word, PDF, RTF, usw.) lokal, auf Netzlaufwerken oder Intranet-Servern sowie ganze HTTP-Webauftritte/Webserver durchsucht werden.
  * regain ist Open Source, damit kostenlos und unterliegt der [Lesser General Public License](http://de.wikipedia.org/wiki/LGPL) (LGPL)
  * Es gibt eine **Desktop-Variante** als  stand alone-Programm für Arbeitsplatzrechner, sowie eine **Server-Variante**. Siehe: [variant_comparison](project_info-variant_comparison-de)
  * Das Aussehen der [Suchmaske](components-search_mask-en) ist beliebig anpassbar.
  * Für Anwender und Entwickler gibt es eine ausführliche [Dokumentation](http://regain.sourceforge.net/docs.php)
  * Das deutsch- bzw. englischsprachige [Forum](http://forum.murfman.de/de/viewforum.php?f=13) liefert Hilfe bei Problemen und Fragen.
  * regain ist flexibel, anpassbar und erweiterbar.
  * regain nutzt die mächtige [Suchsyntax von Lucene](http://lucene.apache.org/java/2_3_2/queryparsersyntax.html). Damit lassen sich sehr gezielte Suchanfragen formulieren.


Die Suche
---------

  * Regain nutzt die mächtige Suchsyntax von Lucene. Damit ist es möglich, sehr genaue Suchanfragen zu stellen. Details siehe [searching](usage-searching-de).
  * [advanced search](features-advanced_search-de): Definieren Sie Ihre Suchanfrage noch genauer, um bessere Treffer zu bekommen.
  * [multi_index_search](features-multi_index_search-de): Durchsuchen sie über mehrere Indizes gleichzeitig.
  * URL-Rewriting:  Damit können Dokumente z.B. von `file://c:/www-data/intranet/docs` indiziert und im Browser als `http://intranet.murfman.de/docs` angezeigt werden.
  * [file-to-http-bridge](features-file-to-http-bridge-de): Stellt die Dateien, die im Index sind, über das http-Protokoll zur Verfügung.


Festlegung des Suchraums
------------------------

Mit regain können Sie sehr genau festlegen, was wann in den [Suchindex](components-search_index-de) kommen soll und was nicht.

  * [white and black list](features-white_and_black_list-de): Durch eine White List und eine Black List läßt sich der aufzubereitende Suchraum genau eingrenzen.
  * Mehrere Datenquellen pro Index: Ein Suchindex kann Dokumente von verschiedenen Dateisystemen und / oder Webseiten enthalten.
  * Partielle Indexierung: Die Aktualisierung eines Suchindex kann für die verschiedenen Datenquellen zu unterschiedlichen Zeitpunkten erfolgen.


Indexierung
-----------

  * Hot-Deployment: Der Suchindex kann im laufenden Betrieb erweitert oder gewechselt werden - ohne Neustart des Servers.
  * [terminology](terminology-de#stopword-liste): Bestimmen Sie Worte, die nicht indexiert werden sollen.
  * [analysis files](features-analysis_files-de): Lassen Sie sich alle Zwischenschritte der Indexierung in Dateien ausgeben.
  * Content-Extraktion für HTML: Indexieren Sie bei Ihren HTML-Dokumenten nur den eigentlichen Inhalt, ohne Navigation und Fußleiste.
  * Pfad-Extraktion für HTML: Zeigen Sie den Navigationspfad Ihrer HTML-Seiten bei den Suchergebnissen.
  * Erkennung von Dead Links: Quasi als Abfallprodukt werden alle gefundenen Dead Links (also Links auf nicht mehr vorhandene Dokumente) ausgegeben.
  * [breakpoint](features-breakpoint-de): Der [Crawler](components-crawler-de) kopiert während der Indexierung regelmäßig den aktuellen Stand des [Suchindex](components-search_index-de) in ein gesondertes Verzeichnis. Bricht die Indexierung ab, kann der Crawler auf dem letzten Breakpoint aufsetzen.
  * [auxiliary fields](features-auxiliary_fields-de): Der Index kann um weitere Indexfelder erweitert werden.


Erweiterbarkeit und Anpassung
-----------------------------

  * [Präparatoren](components-preparator-de): Sie übernehmen die Aufbereitung und Extrahierung von Texten/Informationen aus den verschiedenen Dateiformaten.
  * TagLibrary für die Suche: Hiermit ist die Anpassung der [Suchmaske](components-search_mask-de) an Ihr Design besonders einfach.
  * [Konfigurierbarkeit](config-de): regain ist weitgehend anpassbar.
  * [access rights management](features-access_rights_management-de): Es sorgt dafür, dass ein Benutzer nur Treffer für Dokumente erhält, für die er auch Leserechte hat.
