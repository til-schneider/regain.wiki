[English translation](features-analysis_files-en)

Analyse-Dateien
===============

**Analyse-Dateien** werden vom [Crawler](components-crawler-de) erstellt, wenn das `<writeAnalysisFiles>`-Tag in der [CrawlerConfiguration.xml](config-crawlerconfiguration_xml-en) auf `true` gesetzt wurde.

Sie zeigen die einzelnen Verarbeitungsschritte der [Präparatoren](components-preparator-de) und helfen dadurch, die Qualität des Index zu prüfen, indem sie zeigen, was genau in den Index gekommen ist.


Wie kann ich dieses Feature nutzen?
-----------------------------------

Setzen sie das `<writeAnalysisFiles>`-Tag in der [CrawlerConfiguration.xml](config-crawlerconfiguration_xml-en) auf `true`.

Nachdem der [Crawler](components-crawler-de) fertig durchgelaufen ist, befinden sich die Analyse-Dateien im [Index-Verzeichnis](components-search_index-de#das_indexverzeichnis) im Unterverzeichnis `new/analysis` oder `index/analysis`, je nachdem, ob die [Suchmaske](components-search_mask-de) den neuen Index bereits übernommen hat.
