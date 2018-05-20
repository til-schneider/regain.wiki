[English translation](config-en)

Konfiguration
=============

Es gibt mehrere Dateien, mit deren Hilfe man das Verhalten oder das Aussehen von regain steuern kann.

Konfiguration des [Crawler](components-crawler-de)s:

  * Die `log4j.properties` enthält alle Einstellungen zum Logging. Hier stellen Sie die Granularität, das Format und den Ort ihrer Log-Dateien ein. Details siehe [log4j-Documentation](http://jakarta.apache.org/log4j/docs/manual.html).
  * Die [CrawlerConfiguration.xml](config-crawlerconfiguration_xml-en) enthält alle Einstellungen des [Crawler](components-crawler-de)s.

Konfiguration der [Suchmaske](components-search_mask-de):

  * Die `web.xml` bestimmt, wo sich die Konfigurationsdatei `SearchConfiguration.xml` befindet. Standardmäßig wird die Konfigurationsdatei in `../conf/regain/SearchConfiguration.xml` gesucht. Wenn Ihr Tomcat-Verzeichnis `c:\Programme\jakarta-tomcat` ist, dann müssen Sie die `SearchConfiguration.xml` in dem Verzeichnis `c:\Programme\jakarta-tomcat\conf\regain` ablegen. Wenn Sie die Konfigurationsdatei an anderer Stelle ablegen möchten, öffnen Sie die `web.xml` und ändern Sie den Init-Parameter `searchConfigFile`.  

     Siehe [Wie man die Fehlerursache findet](config-howto_find_error_cause-de), wenn Sie unverständliche Fehlermeldungen erhalten.
  * Die [SearchConfiguration.xml](config-searchconfiguration_xml-en) enthält die eigentliche Konfiguration der [Suchmaske](components-search_mask-de).

Siehe auch: [Desktop-Installation](installation-desktop-de)
